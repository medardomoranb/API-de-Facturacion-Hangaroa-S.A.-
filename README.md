# Documentación de la API — Sistema de Facturación Electrónica (Hangaroa S.A.)

Esta carpeta contiene la especificación **OpenAPI 3.1** (`openapi.yaml`) para el sistema de facturación electrónica multiempresa de **Hangaroa S.A.**, Ecuador, integrado con los servicios del **Servicio de Rentas Internas (SRI)**[cite: 17].

> **Estado:** Documentación contractual preliminar para revisión y pruebas de contrato. Este repositorio/carpeta no contiene la implementación del backend ni garantiza validez tributaria por sí solo; los esquemas, catálogos y cálculos deben ajustarse a la ficha técnica y esquemas XSD vigentes del SRI[cite: 17].

## 1. Convenciones generales

- **Formato de intercambio:** JSON (`application/json`) en cuerpos de solicitud y respuesta, salvo descargas binarias/XML (`application/pdf`, `application/xml`) y carga de certificado `.p12` (`multipart/form-data`).
- **Aislamiento multiempresa:** Cada operación sobre recursos de empresa o comprobantes se evalúa respecto a la empresa vinculada a la credencial del llamador[cite: 17]. No se confía en identificadores de empresa enviados arbitrariamente para acceder a datos de terceros[cite: 9].
- **Recepción vs. Autorización:** Que el SRI reciba un comprobante no significa que esté autorizado[cite: 17]. El envío del correo al receptor se ejecuta únicamente tras la autorización, y un fallo de correo no cambia el estado tributario del comprobante[cite: 17].
- **Reintentos seguros:** Ante fallos de red o indisponibilidad temporal del SRI, el comprobante se conserva pendiente para reintentar/consultar sin duplicar secuenciales ni clave de acceso[cite: 17].
- **Manejo de errores:** Todas las respuestas de error JSON siguen el esquema `ErrorResponse` con `code`, `message` y, cuando aplica, `details` por campo.

## 2. Autenticación

La API contempla dos mecanismos según el origen de la llamada[cite: 9]:

1. **Portal web / Administración (`BearerAuth`):**
   - Se obtiene un token mediante `POST /auth/login`[cite: 9].
   - Se envía en el encabezado:
     ```http
     Authorization: Bearer <TOKEN_JWT>
     ```
2. **Sistemas externos — ERP, POS, e-commerce (`ApiKeyAuth`):**
   - Se envía una clave asociada a la empresa emisora en el encabezado[cite: 9]:
     ```http
     X-API-Key: <API_KEY_DE_LA_EMPRESA>
     ```

**Seguridad de credenciales:** Nunca expongas JWT, API Keys, contraseñas ni certificados `.p12` en código frontend público, repositorios ni logs de aplicación[cite: 9, 17].

## 3. Visualizar la documentación con Scalar

### Opción A: Página HTML estática con Scalar (ideal para publicar en GitHub Pages)

Crea un archivo `index.html` junto a `openapi.yaml` (o apuntando a la URL raw de GitHub):

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>API Facturación Electrónica — Hangaroa S.A.</title>
  </head>
  <body>
    <script
      id="api-reference"
      data-url="./openapi.yaml"></script>
    <script src="[https://cdn.jsdelivr.net/npm/@scalar/api-reference](https://cdn.jsdelivr.net/npm/@scalar/api-reference)"></script>
  </body>
</html>