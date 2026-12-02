# Instalación de certificados por empresa o autónomo (AEAT Company Settings)

Esta guía describe cómo instalar el certificado digital de cada empresa o autónomo en el módulo `aeat_module` para el envío de registros VERI*FACTU a la AEAT. Está pensada para el personal administrativo contable de una oficina que gestiona varias empresas o autónomos.

## 1. Conceptos previos

- **Una configuración por empresa.** Cada `Company` de ERPNext tiene su propio registro de **AEAT Company Settings**. No puede haber dos registros para la misma empresa. Si una oficina gestiona cinco empresas, habrá cinco registros, cada uno con su certificado y su NIF.
- **Tipo de certificado.** Según la forma jurídica del titular, se usa uno de estos certificados:
  - **Autónomo (persona física):** certificado de persona física del propio autónomo.
  - **Sociedad (persona jurídica):** certificado de representante de la sociedad (persona física que actúa en nombre de la empresa) o un **sello electrónico de entidad** emitido a nombre de la sociedad.
  - Confirme con la AEAT qué certificado admite el servicio VERI*FACTU para cada caso. El módulo no distingue entre ambos: solo necesita un certificado (con su clave privada) válido para autenticación mTLS.
- **Formato.** El módulo acepta un fichero `.p12` o `.pfx` (con clave privada y certificado), que es el formato habitual que se descarga de la sede electrónica de la AEAT o de la FNMT.
- **Entornos.** Cada empresa elige un entorno:
  - **Preproducción (`preprod`):** entorno de pruebas de la AEAT. Úselo para validar la configuración antes de operar. Los registros enviados aquí no tienen validez fiscal.
  - **Producción (`prod`):** entorno real. Los registros enviados aquí son declaraciones fiscales válidas.

## 2. Requisitos previos

Antes de empezar, compruebe que tiene:

1. El fichero del certificado (`.p12` o `.pfx`) de cada empresa o autónomo.
2. La contraseña de cada fichero.
3. El NIF de cada empresa o autónomo, tal como figura en la AEAT.
4. La `Company` creada en ERPNext para cada empresa o autónomo.
5. Permiso de **System Manager** o **Accounts Manager** en ERPNext (ambos roles pueden crear y editar AEAT Company Settings).
6. El módulo `aeat_module` instalado y migrado en el sitio (`bench --site NOMBRE_DEL_SITIO migrate`).

## 3. Crear la configuración de una empresa

1. En la barra de búsqueda de ERPNext, escriba **AEAT Company Settings** y pulse **Nuevo**.
2. En **Company**, seleccione la empresa o autónomo. Este campo es obligatorio y no admite duplicados.
3. En **Jurisdicción Fiscal**, seleccione la jurisdicción que corresponda:
   - **IVA (AEAT):** territorio común y régimen general de IVA.
   - **IGIC (Canarias):** empresas que facturan en Canarias.
   - **IPSI (Ceuta/Melilla):** empresas que facturan en Ceuta o Melilla.
   - **Foral (TicketBAI):** territorios forales. Este módulo no envía a la AEAT en este caso.
   - **Otra/No aplica:** desactiva el envío a la AEAT. Solo aplica la integridad SIF interna.
4. Marque **Activar VERI*FACTU** para enviar registros a la AEAT. Si no lo marca, la configuración no envía nada.
5. Marque **Activar SIF** si quiere el sellado interno de integridad de las facturas. Está activo por defecto.

Cuando **Activar VERI*FACTU** está marcado, aparecen los siguientes campos:

- **Entorno:** `preprod` o `prod`. Empiece siempre por `preprod`.
- **NIF Emisor:** NIF de la empresa o autónomo, sin espacios.
- **Base URL Preprod** y **Base URL Prod**, junto con **Path Envío (alta)**, **Path Anulación** y **Path Estado**. Deje los valores por defecto salvo que la AEAT le indique otra cosa.
- **Series (encadenamiento):** se rellena automáticamente. No la modifique manualmente.

## 4. Instalar el certificado (sección Autenticación VERI*FACTU)

1. En la sección **Autenticación VERI*FACTU**, deje **Modo Auth** en `mTLS`.
2. Suba el certificado en el campo **mTLS: PFX (Attach)**. Es la opción recomendada.
   - Al adjuntar el fichero, marque el archivo como **privado** en el diálogo de subida, para que no tenga una URL pública.
   - Al guardar, el módulo restringe los permisos del fichero a solo propietario (0600).
3. En **mTLS: Password Key**, escriba la contraseña del fichero `.p12` o `.pfx`. Este campo se almacena cifrado.
4. Deje **mTLS: PFX Path (opcional)** vacío.
5. Guarde el documento.

### Prioridad de los campos de certificado

El módulo usa el primer origen disponible, en este orden:

1. **mTLS: PFX Path (opcional):** ruta del fichero en el servidor.
2. **mTLS: PFX (Attach):** fichero adjunto en ERPNext.
3. **mTLS: Cert Path (PEM)** y **mTLS: Key Path (PEM):** certificado y clave separados en formato PEM.

Use solo una de estas opciones por empresa. Si rellena varias, se aplica la de mayor prioridad y el resto se ignora. Por eso se recomienda la opción 2 y dejar vacía la opción 1.

Use las opciones 1 o 3 solo si su administrador de sistemas le indica que el certificado debe estar en el servidor. En ese caso, la ruta debe ser legible por el usuario del proceso de Frappe, y no se aplicará la restricción automática de permisos.

## 5. Verificar la instalación

1. Guarde el registro de **AEAT Company Settings** sin errores.
2. Cree una factura de venta de prueba para la empresa, en `preprod`, y envíela.
3. Compruebe el estado de la factura:
   - Si aparece el estado de envío correcto, el certificado es válido.
   - Si el estado es `no_certificate`, revise que el adjunto existe y que la contraseña es la correcta.
4. Revise el registro **AEAT Transmission Log** de la factura. Muestra el código de respuesta y el mensaje de error, si lo hay.
5. Si hay un error, consulte **Error Log** en ERPNext y el documento `ERROR_CODES.md` de la carpeta `docs/`.

Cuando la prueba en `preprod` sea correcta, cambie **Entorno** a `prod` y repita la prueba con una factura real, siguiendo el procedimiento de su despacho.

## 6. Varias empresas o autónomos

Para cada empresa o autónomo:

- Cree un registro de **AEAT Company Settings** independiente.
- Use el certificado y el NIF de esa empresa o autónomo.
- Configure la jurisdicción y el entorno de forma individual.
- Verifique con una factura de prueba antes de pasar a producción.

No reutilice un certificado de una empresa en otra. Cada registro debe tener el certificado del titular correspondiente.

## 7. Errores frecuentes

| Situación | Causa probable | Qué hacer |
|---|---|---|
| `no_certificate` en la factura | No hay certificado configurado o el fichero no existe | Revise el adjunto y guarde de nuevo |
| Error al leer el certificado | Contraseña incorrecta o fichero dañado | Revise la contraseña y vuelva a exportar el certificado |
| La factura no se envía | VERI*FACTU desactivado o jurisdicción "Otra/No aplica" | Revise las casillas y la jurisdicción |
| Error de NIF | El NIF no coincide con el del certificado | Corrija el NIF Emisor |
| Error de categoría fiscal | Falta la categoría AEAT en un impuesto | Vea la guía de configuración de impuestos |

## 8. Seguridad

- No suba el fichero del certificado al repositorio ni lo envíe por correo.
- No deje rutas de certificados en el servidor salvo que sea necesario.
- Si cambia el certificado, sustituya el adjunto y actualice la contraseña. No deje certificados antiguos adjuntos.
- Los ficheros temporales en formato PEM que se generan durante el envío contienen la clave privada. El módulo los borra tras cada uso.

## Capturas de pantalla

Las capturas se incluirán en `docs/images/`:

- `images/aeat-company-settings-general.png`: sección general del registro.
- `images/aeat-company-settings-certificado.png`: sección Autenticación VERI*FACTU.
- `images/aeat-transmission-log.png`: registro de transmisión tras el envío.
