# Conexión del formulario con Google Sheets (Avantia.Partner)

El formulario de contacto envía las solicitudes en formato JSON a una Web App de Google Apps Script mediante la variable de entorno `PUBLIC_GOOGLE_SHEETS_WEBHOOK_URL`. Mientras la variable esté vacía, la web muestra automáticamente un aviso honesto de modo vista previa con un botón para enviar los datos rellenados por WhatsApp.

## Paso 1: Crear la hoja de cálculo
1. Entra en [Google Sheets](https://sheets.google.com) y crea una hoja en blanco llamada **`Leads — Avantia.Partner`**.
2. Abre el menú **Extensiones > Apps Script**.

## Paso 2: Pegar el script
Borra el contenido por defecto y pega este código:

```javascript
function doPost(e) {
  try {
    var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    var data = JSON.parse(e.postData.contents);

    if (sheet.getLastRow() === 0) {
      sheet.appendRow([
        "Fecha",
        "Nombre",
        "Negocio",
        "Teléfono",
        "Email",
        "Web actual",
        "Intereses",
        "Modalidad",
        "Sector / Zona",
        "Mensaje",
        "Página"
      ]);
    }

    sheet.appendRow([
      data.fecha || new Date().toLocaleString("es-ES", { timeZone: "Europe/Madrid" }),
      data.nombre || "",
      data.negocio || "",
      data.telefono || "",
      data.email || "",
      data.web || "",
      data.intereses || "",
      data.modalidad || "",
      data.sector_zona || "",
      data.mensaje || "",
      data.pagina || ""
    ]);

    // OPCIONAL: Descomenta estas líneas si también quieres recibir un email por cada lead
    /*
    MailApp.sendEmail({
      to: "administracion@avantiapartner.es",
      subject: "Nueva propuesta Avantia.Partner — " + (data.negocio || data.nombre),
      body:
        "Nombre: " + (data.nombre || "") + "\n" +
        "Negocio: " + (data.negocio || "") + "\n" +
        "Teléfono: " + (data.telefono || "") + "\n" +
        "Email: " + (data.email || "-") + "\n" +
        "Web actual: " + (data.web || "-") + "\n" +
        "Intereses: " + (data.intereses || "-") + "\n" +
        "Modalidad: " + (data.modalidad || "-") + "\n" +
        "Sector / Zona: " + (data.sector_zona || "-") + "\n" +
        "Mensaje: " + (data.mensaje || "-") + "\n" +
        "Página: " + (data.pagina || "/")
    });
    */

    return ContentService
      .createTextOutput(JSON.stringify({ result: "success" }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (error) {
    return ContentService
      .createTextOutput(JSON.stringify({ result: "error", error: error.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}
```

## Paso 3: Publicar como Web App y conectar en Vercel
1. Pulsa **Implementar > Nueva implementación**.
2. Tipo: **Aplicación web**.
3. Ejecutar como: **Yo**.
4. Quién tiene acceso: **Cualquier persona**.
5. Autoriza los permisos de Google y copia la **URL de la aplicación web** (termina en `/exec`).
6. Añádela en `.env` (local) y en **Vercel > Settings > Environment Variables**:
   - **Name**: `PUBLIC_GOOGLE_SHEETS_WEBHOOK_URL`
   - **Value**: `https://script.google.com/macros/s/.../exec`
7. Vuelve a desplegar en Vercel para que Astro incorpore la variable pública en el build.
