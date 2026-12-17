# Manual de usuario — Chatbot de ventas Banco TAIN

## 1. ¿Qué es?

Es un asistente virtual de Banco TAIN que funciona en el navegador. Con él puedes:

- Hacer preguntas sobre el banco (horarios, requisitos, contacto).
- Conocer los productos: Crédito de Consumo, Tarjeta de Crédito Clásica, Cuenta Vista Digital y
  Depósito a Plazo.
- Simular la cuota de un crédito.
- Contratar un producto y firmar el contrato en línea.
- Verificar que un contrato firmado es auténtico.

## 2. Cómo entrar

1. Abre la dirección de la aplicación en tu navegador (por ejemplo `http://localhost:5173`).
2. Arriba verás el nombre del banco, el menú **Asistente** / **Verificar contrato** y un indicador
   que dice **Backend conectado** cuando el sistema está funcionando.

## 3. Conversar con el asistente

- Escribe tu pregunta en el cuadro **"Escribe tu pregunta…"** y presiona **Enviar** (o Enter).
- También puedes usar los botones de respuesta rápida: **Ver productos**, **Simular un crédito**,
  **Requisitos del crédito** y **Hablar con un ejecutivo**.
- El asistente entiende lenguaje natural. Ejemplos:
  - "¿Qué productos tienen?"
  - "¿Cuál es la tasa del crédito?"
  - "Quiero un crédito de 2 millones a 24 meses"
  - "Necesito 300 lucas"

La conversación se mantiene aunque recargues la página, mientras no cierres la pestaña.

## 4. Simular un crédito

1. Escribe "quiero simular un crédito" o presiona **Simular un crédito**.
2. Indica el monto y el plazo en meses (por ejemplo "3 millones a 36 meses").
3. El asistente muestra una tarjeta con la cuota mensual, la tasa y el costo total.
4. Si quieres otros valores, escribe "cambiar".

No necesitas cuenta para simular.

## 5. Contratar un producto

Una barra de progreso te muestra en qué paso vas.

### Paso 1 — Elegir y confirmar
Pide el producto (por ejemplo "quiero contratar la tarjeta de crédito"), completa lo que el asistente
pregunte y responde **sí** cuando muestre el resumen.

### Paso 2 — Iniciar sesión o crear cuenta
Si no has iniciado sesión, aparece un formulario dentro del chat:

- **Iniciar sesión**: ingresa tu RUT y contraseña.
- **Crear cuenta**: ingresa RUT, nombre completo, correo electrónico y contraseña.

### Paso 3 — Datos personales
Completa el formulario con: fecha de nacimiento, celular, dirección, comuna, región, ocupación e
ingreso mensual líquido. Marca la casilla de autorización para el tratamiento de datos y envía.

- Debes ser mayor de 18 años.
- El celular debe ser chileno (por ejemplo +56 9 1234 5678).
- En créditos, la cuota no puede superar el 50% de tu ingreso; si lo supera, la solicitud se rechaza.

Tus datos se guardan cifrados.

### Paso 4 — Revisar el contrato
Presiona **📄 Ver contrato (PDF)** para leerlo. El borrador lleva la marca "BORRADOR".

### Paso 5 — Firmar
1. Dibuja tu firma con el mouse o el dedo en el recuadro **"Dibuja tu firma aquí"**.
   Si te equivocas, presiona **Limpiar**.
2. Marca la casilla **"Leí el contrato y acepto sus condiciones…"**.
3. Presiona **Firmar contrato**.

### Paso 6 — Listo
El asistente confirma la contratación y muestra el folio del contrato. Presiona
**Descargar PDF firmado** para guardarlo.

Para empezar de nuevo o abandonar el proceso en cualquier momento, escribe **"cancelar"**.

## 6. Verificar un contrato

1. En el menú superior, entra a **Verificar contrato**.
2. Arrastra el PDF firmado al recuadro o haz clic para elegirlo.
3. El sistema indica si el contrato es **válido** (emitido por el banco y sin modificaciones) y muestra
   el folio, el producto, el titular y la fecha de firma. Si el archivo fue alterado o no es del
   banco, aparece como no válido.

No necesitas cuenta para verificar.

## 7. Cerrar sesión

Usa el botón **Cerrar sesión** en la parte superior.

## 8. Problemas frecuentes

| Problema | Solución |
|----------|----------|
| No aparece "Backend conectado" | El servidor no está funcionando; espera unos segundos y recarga la página. |
| El PDF no se abre | El navegador bloqueó la ventana emergente; el archivo se descargará automáticamente. |
| "RUT inválido" | Revisa el número y el dígito verificador (por ejemplo 12.345.678-5). |
| No puedo presionar "Firmar contrato" | Dibuja la firma y marca la casilla de aceptación. |
| El asistente no entiende | Usa frases cortas o los botones de respuesta rápida, o escribe "ayuda". |
