# Conexión del formulario con Google Sheets y despliegue en Vercel (Avantia.Partner)

El formulario de contacto envía las solicitudes en formato JSON a una Web App de Google Apps Script mediante la variable de entorno `PUBLIC_GOOGLE_SHEETS_WEBHOOK_URL`.

---

## Paso 1: Crear la hoja de cálculo en Google Sheets

1. Entra en [Google Sheets](https://sheets.google.com) con la cuenta de Google donde quieras recibir los contactos.
2. Crea una hoja de cálculo en blanco y ponle de nombre **`Leads — Avantia.Partner`**.
3. En el menú superior, haz clic en **Extensiones → Apps Script**.

---

## Paso 2: Pegar el código de Apps Script

1. Borra todo el código que aparece por defecto (`function myFunction() { ... }`).
2. Copia y pega exactamente este código:

```javascript
function doPost(e) {
  try {
    var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    var data = JSON.parse(e.postData.contents);

    if (sheet.getLastRow() === 0) {
      sheet.appendRow([
        "Fecha (España)",
        "Nombre",
        "Negocio",
        "Teléfono",
        "Email",
        "Web actual",
        "Intereses",
        "Sector",
        "Provincia",
        "Origen"
      ]);
    }

    var fechaES = new Date().toLocaleString("es-ES", { timeZone: "Europe/Madrid" });

    sheet.appendRow([
      fechaES,
      data.nombre || "",
      data.negocio || "",
      data.telefono || "",
      data.email || "",
      data.web || "",
      data.intereses || "",
      data.sector || "",
      data.provincia || "",
      data.origen || ""
    ]);

    // OPCIONAL: Descomenta estas líneas si también quieres recibir un aviso por email con cada solicitud
    /*
    MailApp.sendEmail({
      to: "administracion@avantiapartner.es",
      subject: "Nueva propuesta Avantia.Partner — " + (data.negocio || data.nombre),
      body:
        "Fecha: " + fechaES + "\n" +
        "Nombre: " + (data.nombre || "") + "\n" +
        "Negocio: " + (data.negocio || "") + "\n" +
        "Teléfono: " + (data.telefono || "") + "\n" +
        "Email: " + (data.email || "-") + "\n" +
        "Web actual: " + (data.web || "-") + "\n" +
        "Intereses: " + (data.intereses || "-") + "\n" +
        "Sector: " + (data.sector || "-") + "\n" +
        "Provincia: " + (data.provincia || "-") + "\n" +
        "Origen: " + (data.origen || "/")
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

3. Pulsa el icono del **disquete (Guardar)** o `Ctrl + S`.

---

## Paso 3: Publicar como Aplicación web (obtener la URL)

1. Arriba a la derecha, haz clic en **Implementar → Nueva implementación**.
2. En el icono del engranaje junto a *Seleccionar tipo*, elige **Aplicación web**.
3. Configura los campos así:
   - **Descripción:** `Formulario Avantia.Partner`
   - **Ejecutar como:** **Yo** *(tu correo)*
   - **Quién tiene acceso:** **Cualquier persona** *(muy importante para que la web pueda enviar los datos)*
4. Pulsa **Implementar**.
5. Si Google pide autorización:
   - Pulsa **Autorizar acceso** y elige tu cuenta de Google.
   - Si aparece *"Google no ha verificado esta aplicación"*, haz clic abajo en **Configuración avanzada → Ir a Proyecto sin título (no seguro) → Permitir**.
6. Copia la **URL de la aplicación web** que aparece al final (empieza por `https://script.google.com/macros/s/...` y termina en `/exec`).

---

## Paso 4: Configurar las variables de entorno en Vercel

1. Entra en [Vercel](https://vercel.com) → importa el repositorio `avantia-partner` desde GitHub (Vercel detecta Astro automáticamente: `npm run build`, carpeta `dist`).
2. Antes de pulsar *Deploy* (o después en **Settings → Environment Variables**), añade:
   - **Key:** `PUBLIC_GOOGLE_SHEETS_WEBHOOK_URL`
   - **Value:** la URL `/exec` que copiaste en el Paso 3.
   - *(Opcional, cuando quieras activar el Píxel de Meta)*:
     - **Key:** `PUBLIC_META_PIXEL_ID`
     - **Value:** tu ID numérico del Píxel de Meta.
3. Si las añadiste después del primer despliegue, ve a **Deployments**, abre el menú `•••` del último deploy y pulsa **Redeploy** para que Astro incluya las variables en el build estático.
4. Haz un envío de prueba en tu web y comprueba que aparece la nueva fila en tu Google Sheet.
