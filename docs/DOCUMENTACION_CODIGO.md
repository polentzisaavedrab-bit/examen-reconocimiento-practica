# Documentación del código — Chatbot de ventas Banco TAIN

Taller de Integración · Universidad Mayor

## 1. Descripción general

El proyecto es un chatbot web que conversa con clientes de un banco, responde preguntas frecuentes,
muestra productos, simula créditos y permite contratar un producto de principio a fin: el cliente
inicia sesión, entrega sus datos personales, revisa el contrato en PDF y lo firma en pantalla.

El sistema tiene dos partes:

| Parte    | Tecnología                                   | Carpeta     |
|----------|----------------------------------------------|-------------|
| Backend  | Java 21, Spring Boot 4, Maven                | `backend/`  |
| Frontend | React con Vite                               | `frontend/` |

Base de datos: H2 en memoria durante el desarrollo y PostgreSQL en producción.

## 2. Arquitectura

```
Navegador (React)  ──HTTP/JSON──▶  API REST (Spring Boot)  ──JPA──▶  Base de datos
                                        │
                                        ├─ Procesamiento de lenguaje (intenciones y entidades)
                                        ├─ Máquina de estados de la venta
                                        ├─ Cifrado AES-256 de datos personales
                                        └─ Generación y firma de contratos PDF
```

En producción el frontend se compila y se sirve desde el mismo JAR del backend, así que todo
funciona en una sola dirección web.

## 3. Backend

El código está en `backend/src/main/java/cl/tain/chatbot/`, separado en paquetes por tema.

### 3.1 Paquetes

| Paquete     | Responsabilidad |
|-------------|-----------------|
| `auth`      | Registro, inicio de sesión y tokens JWT. Contraseñas guardadas con BCrypt. |
| `chat`      | Recibe los mensajes y decide la respuesta. Contiene la máquina de estados de la venta. |
| `nlp`       | Normaliza el texto, detecta la intención del mensaje y extrae datos (monto, plazo, producto, RUT). |
| `faq`       | Preguntas frecuentes y búsqueda por palabras clave. |
| `producto`  | Catálogo de productos y simulación de cuotas. |
| `cliente`   | Datos personales del cliente, guardados cifrados. |
| `contrato`  | Creación del contrato PDF, firma del cliente, sello digital del banco y verificación. |
| `common`    | Utilidades: validación de RUT, formato de montos, manejo de errores, estado del servicio. |
| `config`    | Seguridad (rutas públicas y protegidas, CORS) y redirección del frontend. |

### 3.2 Clases principales

- **`ChatService`**: punto de entrada de cada mensaje. Analiza el texto con `NlpService` y,
  según el estado de la conversación, responde con información (`RespuestaInformativa`) o avanza
  la venta (`FlujoVenta`).
- **`NlpService` / `ReglasIntentClassifier` / `EntityExtractor`**: detectan qué quiere el cliente
  (saludar, ver productos, simular, contratar, confirmar, cancelar, etc.) y extraen montos
  ("300 lucas", "2 millones"), plazos y nombres de productos.
- **`FlujoVenta`**: máquina de estados de la venta (ver sección 3.3).
- **`ProductoService`**: entrega el catálogo y calcula la cuota mensual con la fórmula de
  amortización francesa.
- **`CifradoService`** y los *converters* (`TextoCifradoConverter`, `NumeroCifradoConverter`,
  `FechaCifradaConverter`, `BytesCifradosConverter`): cifran con AES-256-GCM cada dato personal
  antes de guardarlo en la base de datos y lo descifran al leerlo.
- **`ContratoPdfGenerator`**: arma el PDF del contrato con Apache PDFBox. Mientras no está firmado
  lleva la marca de agua "BORRADOR".
- **`FirmaDigitalService`**: firma el PDF final con la clave privada RSA-2048 del banco y verifica
  firmas con la clave pública.
- **`ContratoService`**: crea el borrador, recibe la firma dibujada del cliente, genera el PDF final,
  guarda su huella SHA-256 y permite verificar un PDF subido.

### 3.3 Flujo de la venta (máquina de estados)

```
INICIO → SELECCION_PRODUCTO → SIMULACION → CONFIRMACION → AUTENTICACION
       → DATOS_PERSONALES → RESUMEN_CONTRATO → FIRMA → FINALIZADO
```

| Estado             | Qué ocurre |
|--------------------|------------|
| INICIO             | Conversación libre: saludos, preguntas frecuentes, productos. |
| SELECCION_PRODUCTO | El cliente quiere contratar pero no ha dicho qué producto. |
| SIMULACION         | Se piden monto y plazo y se calcula la cuota. |
| CONFIRMACION       | Se muestra el resumen y se pide confirmar. |
| AUTENTICACION      | Si el cliente no ha iniciado sesión, se le pide hacerlo. |
| DATOS_PERSONALES   | Se muestra el formulario de datos. En créditos se rechaza si la cuota supera el 50% del ingreso. |
| RESUMEN_CONTRATO   | Se genera el contrato en borrador para revisarlo. |
| FIRMA              | El cliente dibuja su firma; se genera el PDF firmado y sellado. |
| FINALIZADO         | Venta terminada. El cliente puede empezar otra. |

En cualquier paso el cliente puede escribir "cancelar" (vuelve a INICIO y anula un contrato
pendiente) o "cambiar" (vuelve a la simulación).

### 3.4 API REST

| Método | Ruta                                | Acceso    | Descripción |
|--------|-------------------------------------|-----------|-------------|
| GET    | `/api/health`                       | Público   | Estado del servicio. |
| POST   | `/api/auth/registro`                | Público   | Crear cuenta. |
| POST   | `/api/auth/login`                   | Público   | Iniciar sesión; devuelve un token JWT. |
| GET    | `/api/auth/me`                      | Con token | Datos del usuario conectado. |
| POST   | `/api/chat`                         | Público   | Enviar un mensaje al chatbot. |
| GET    | `/api/faqs`                         | Público   | Lista de preguntas frecuentes. |
| GET    | `/api/productos`                    | Público   | Catálogo de productos. |
| GET    | `/api/productos/{codigo}`           | Público   | Detalle de un producto. |
| GET    | `/api/productos/{codigo}/simulacion`| Público   | Simular cuota (monto y plazo). |
| GET    | `/api/clientes/me/datos`            | Con token | Leer datos personales. |
| PUT    | `/api/clientes/me/datos`            | Con token | Guardar datos personales. |
| GET    | `/api/contratos/{folio}`            | Con token | Datos de un contrato. |
| GET    | `/api/contratos/{folio}/pdf`        | Con token | Descargar el PDF. |
| POST   | `/api/contratos/{folio}/firma`      | Con token | Firmar el contrato (imagen PNG de la firma). |
| POST   | `/api/contratos/verificar`          | Público   | Subir un PDF y verificar si es auténtico. |
| GET    | `/api/contratos/clave-publica`      | Público   | Clave pública del banco. |

Las rutas "con token" requieren el encabezado `Authorization: Bearer <token>`.
Los errores se devuelven en formato `ProblemDetail` (JSON con título y detalle).

### 3.5 Modelo de datos

| Tabla         | Contenido |
|---------------|-----------|
| `usuario`     | RUT, nombre, correo y contraseña (hash BCrypt). |
| `cliente`     | Datos personales cifrados: fecha de nacimiento, teléfono, dirección, comuna, región, ocupación, ingreso. |
| `producto`    | Catálogo: crédito de consumo, tarjeta de crédito, cuenta vista y depósito a plazo. |
| `faq`         | Preguntas frecuentes con palabras clave. |
| `contrato`    | Folio, producto, condiciones, estado (PENDIENTE_FIRMA, FIRMADO, ANULADO), PDF cifrado, huella SHA-256 y firma del banco. |

Los productos y preguntas frecuentes iniciales se cargan desde `data.sql` solo si la base está vacía.

### 3.6 Seguridad

- Autenticación sin sesión con tokens JWT (HS256).
- Contraseñas con BCrypt.
- Datos personales y PDF cifrados con AES-256-GCM.
- Contratos sellados con firma RSA-2048 (SHA256withRSA).
- Las claves se leen desde variables de entorno en producción; si falta alguna, la aplicación no arranca.

## 4. Frontend

El código está en `frontend/src/`.

| Carpeta / archivo          | Contenido |
|----------------------------|-----------|
| `App.jsx`                  | Encabezado, menú y rutas (`/` chat, `/verificar` verificación). |
| `pages/ChatPage.jsx`       | Página del asistente. |
| `pages/VerificarPage.jsx`  | Página para verificar un contrato PDF. |
| `components/ChatWindow.jsx`| Ventana del chat: envía mensajes, muestra respuestas y guarda la conversación en la sesión del navegador. |
| `components/LoginForm.jsx` | Inicio de sesión y creación de cuenta. |
| `components/FormularioDatos.jsx` | Formulario de datos personales. |
| `components/FirmaContrato.jsx` / `PadFirma.jsx` | Revisión del contrato y pad para dibujar la firma. |
| `components/ContratoFirmado.jsx` | Confirmación final con descarga del PDF. |
| `components/ProductCard.jsx`, `ResumenCard.jsx`, `ProgresoVenta.jsx`, `QuickReplies.jsx` | Tarjetas de productos, resumen de simulación, barra de progreso y botones de respuesta rápida. |
| `context/AuthContext.jsx`  | Guarda el usuario conectado y su token. |
| `services/api.js`          | Todas las llamadas a la API. |
| `utils/`                   | Formato de montos, validación de RUT, regiones de Chile y descarga de archivos. |

## 5. Cómo ejecutar el proyecto

Requisitos: Java 21, Maven y Node.js 22.

Backend (puerto 8080):

```
cd backend
mvn spring-boot:run
```

Frontend (puerto 5173):

```
cd frontend
npm install
npm run dev
```

Abrir `http://localhost:5173` en el navegador.

## 6. Pruebas

- Backend: `cd backend && mvn test` — 136 pruebas; cobertura de 96% de líneas (reporte JaCoCo en
  `backend/target/site/jacoco/index.html`).
- Frontend: `cd frontend && npm test` — 40 pruebas; `npm run coverage` para la cobertura (84%).

Más detalle en `docs/PRUEBAS.md`.

## 7. Despliegue

El proyecto incluye `Dockerfile`, `docker-compose.yml` (aplicación + PostgreSQL) y `render.yaml`
para publicarlo en Render. Las claves de producción se generan con `scripts/generar-secretos.sh`.
Más detalle en `docs/DESPLIEGUE.md`.
