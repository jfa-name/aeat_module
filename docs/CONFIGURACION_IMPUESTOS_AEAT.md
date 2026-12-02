# Configuración de impuestos para AEAT (AEAT Tax Category)

Esta guía explica cómo configurar los impuestos de cada empresa o autónomo para que el módulo `aeat_module` genere correctamente el desglose fiscal (`Desglose`) en los registros VERI*FACTU. Los ejemplos son ficticios.

## 1. Concepto

Cada línea de impuesto de una factura necesita una **AEAT Tax Category**. Esta categoría indica a la AEAT cómo clasificar la operación: tipo de impuesto, clave de régimen y calificación o exención.

Una **AEAT Tax Category** se define una vez y se reutiliza en varios impuestos. Por ejemplo, "IVA 21 General" puede usarse en todas las plantillas que aplican el 21%.

## 2. Jurisdicciones y tipos de impuesto

| Jurisdicción | Código de impuesto (`Impuesto`) | Uso habitual |
|---|---|---|
| IVA (AEAT) | 01 - IVA | Territorio común |
| IPSI (Ceuta/Melilla) | 02 - IPSI | Empresas o autónomos que facturan en Ceuta o Melilla |
| IGIC (Canarias) | 03 - IGIC | Empresas o autónomos que facturan en Canarias |
| Otros | 05 - Otros | Otros tributos que no encajan en los anteriores |

La jurisdicción de la empresa se configura en **AEAT Company Settings**. El código de impuesto se configura en cada **AEAT Tax Category**.

## 3. Crear una AEAT Tax Category

1. En la barra de búsqueda de ERPNext, escriba **AEAT Tax Category** y pulse **Nuevo**.
2. Rellene los campos:

| Campo | Descripción | Ejemplo |
|---|---|---|
| Nombre | Nombre único que identifica la categoría | `IVA 21 General` |
| Descripción | Texto informativo (opcional) | `Venta de bienes con IVA general` |
| Impuesto | Código del tributo | `01 - IVA` |
| Clave Régimen | Clave de régimen de la operación. Por defecto `01` (régimen general) | `01` |
| Tipo impositivo (referencia) | Solo informativo. El tipo que se aplica es el de la línea de factura | `21` |
| Calificación Operación | Solo para operaciones **no exentas** | `S1 - Sujeta y no exenta - Sin inversión del sujeto pasivo` |
| Operación Exenta | Solo para operaciones **exentas** | `E1 - Exenta artículo 20` |

**Importante:** rellene **solo uno** de los dos campos de sujeción o exención. Son excluyentes:

- Si la operación está sujeta y no exenta, rellene **Calificación Operación** y deje **Operación Exenta** vacío.
- Si la operación está exenta, rellene **Operación Exenta** y deje **Calificación Operación** vacío.

### Ejemplos de categorías

| Nombre | Impuesto | Clave Régimen | Calificación / Exención |
|---|---|---|---|
| `IVA 21 General` | 01 - IVA | 01 | S1 |
| `IVA 10 Reducido` | 01 - IVA | 01 | S1 |
| `IVA Exento Exportación` | 01 - IVA | 01 | E2 - Exenta artículo 21 (exportación) |
| `IGIC 7 General` | 03 - IGIC | 01 | S1 |
| `IPSI Ceuta General` | 02 - IPSI | 01 | S1 |

Las categorías de los ejemplos son genéricas. Cree solo las que necesite la empresa o autónomo, según sus operaciones.

## 4. Enlazar la categoría con los impuestos

El módulo busca la categoría en este orden de prioridad:

1. **Item Tax Template:** campo **AEAT Tax Category**. Es la opción más específica.
2. **Account (cuenta contable):** campo **AEAT Tax Category** de la cuenta de impuesto de la **Sales Taxes and Charges Template**.
3. **Inferencia automática por tipo impositivo** (solo como último recurso, ver sección 5).

Recomendaciones:

- Configure la categoría **en todos los impuestos** que use. No confíe en la inferencia automática.
- Si usa **Item Tax Template**, asigne la categoría en cada plantilla de artículo.
- Si usa **Sales Taxes and Charges Template**, asigne la categoría en la cuenta de cada línea de impuesto de la plantilla.
- Si un artículo tiene un Item Tax Template con categoría, esa categoría prevalece sobre la de la plantilla de ventas.

### Caso A: Item Tax Template

1. Abra **Item Tax Template** y pulse **Nuevo**.
2. Asigne un nombre, por ejemplo `IVA 21 - Empresa Ejemplo A`.
3. Añada en la tabla de tasas el tipo correspondiente, por ejemplo `21`.
4. En **AEAT Tax Category**, seleccione `IVA 21 General`.
5. Guarde y asigne la plantilla al artículo correspondiente, en la tabla de impuestos del artículo.

### Caso B: Sales Taxes and Charges Template

1. Abra **Sales Taxes and Charges Template** y pulse **Nuevo**.
2. Asigne un nombre, por ejemplo `Plantilla IVA General - Empresa Ejemplo A`.
3. En la tabla de impuestos, añada una fila con la **Cuenta** de impuesto correspondiente, por ejemplo `IVA Repercutido 21%`.
4. Abra la cuenta contable de esa fila (en **Chart of Accounts**) y, en **AEAT Tax Category**, seleccione `IVA 21 General`.
5. Guarde la plantilla.

Si la misma cuenta se usa en varias plantillas con tipos distintos, cree una cuenta por tipo. Así cada tipo tiene su propia categoría.

## 5. Inferencia automática y casos que requieren configuración

El módulo puede inferir la categoría por el tipo impositivo solo en estos casos:

| Tipo impositivo | Clasificación inferida |
|---|---|
| 21% | IVA, régimen 01, sujeta no exenta (S1) |
| 10% | IVA, régimen 01, sujeta no exenta (S1) |
| 4% | IVA, régimen 01, sujeta no exenta (S1) |
| 7% | IGIC, régimen 01, sujeta no exenta (S1) |

Otros tipos **no se infieren**. Debe configurarlos de forma explícita:

- **0% (exento):** nunca se infiere. El 0% puede corresponder a varios motivos de exención. Asigne siempre una categoría con **Operación Exenta**.
- **IPSI:** no se infiere. Configure una categoría con **Impuesto** `02 - IPSI`.
- **Otros tipos:** si el tipo no está en la tabla, se produce un error y la factura no se envía.

Recomendación: aunque el tipo esté en la tabla, configure siempre la categoría. Así la clasificación no depende de la inferencia y es fácil de revisar.

## 6. Ejemplo completo por tipo de empresa o autónomo

Los datos son ficticios.

### Empresa Ejemplo A, S.L. (jurisdicción IVA)

- Categorías: `IVA 21 General`, `IVA 10 Reducido`, `IVA Exento Exportación`.
- Plantilla de ventas: `Plantilla IVA General - Empresa Ejemplo A`, con cuenta `IVA Repercutido 21%` vinculada a `IVA 21 General`.

### Autónomo Ejemplo B (jurisdicción IGIC)

- Categorías: `IGIC 7 General`.
- Item Tax Template: `IGIC 7 - Autónomo Ejemplo B`, con categoría `IGIC 7 General`.

### Empresa Ejemplo C, S.L. (jurisdicción IPSI)

- Categorías: `IPSI Ceuta General`.
- Sales Taxes and Charges Template: `Plantilla IPSI - Empresa Ejemplo C`, con cuenta `IPSI Repercutido` vinculada a `IPSI Ceuta General`.

## 7. Verificar la configuración

1. Cree una factura de venta de prueba en `preprod` con un artículo que use cada impuesto configurado.
2. Compruebe que el envío no devuelve errores de categoría fiscal.
3. Revise el registro **AEAT Transmission Log**. El desglose enviado debe agrupar cada tipo de impuesto por separado.
4. Compare los importes de base imponible y cuota con los de la factura en ERPNext.

Si la factura no se envía por una categoría fiscal, el mensaje indica el tipo impositivo o el artículo afectado. Revise en ese caso la plantilla correspondiente.

## 8. Errores frecuentes

| Mensaje o situación | Causa probable | Qué hacer |
|---|---|---|
| No hay AEAT Tax Category configurada para el tipo X% | El tipo no está en la inferencia y no tiene categoría | Asigne una AEAT Tax Category al impuesto |
| El tipo 0% no se envía | El 0% nunca se infiere | Asigne una categoría exenta |
| Categoría asignada pero no se aplica | El artículo tiene otro Item Tax Template con prioridad | Revise el Item Tax Template del artículo |
| El desglose no coincide con la factura | Cuenta compartida entre tipos distintos | Cree una cuenta por tipo impositivo |

## 9. Buenas prácticas

- Use nombres de categoría que indiquen tipo y régimen, por ejemplo `IVA 21 General`.
- Cree las categorías una sola vez y reutilícelas en todas las empresas o autónomos que las necesiten.
- Antes de pasar a producción, revise cada categoría y cada plantilla con la persona responsable de la contabilidad.
- Si cambia un tipo impositivo, cree una categoría nueva y no modifique la existente, para no alterar registros ya enviados.
