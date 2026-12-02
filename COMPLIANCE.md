# Cumplimiento normativo (RD 1007/2023 / VERI*FACTU)

Este documento aclara las responsabilidades de cumplimiento normativo al
usar `aeat_module` en producción. **No es asesoramiento legal.**

## Quién es el "productor" a efectos del RD 1007/2023

`aeat_module` se distribuye como software libre (código abierto). El RD
1007/2023 (que desarrolla el art. 29.2.j de la Ley General Tributaria) y la
Orden HAC/1177/2024 obligan a los **productores y comercializadores de
sistemas informáticos de facturación (SIF)** a emitir una **declaración
responsable** de cumplimiento, accesible desde el propio software.

**Cada empresa o persona que instale y ponga en producción este módulo
para facturar es responsable de su propia declaración responsable** para
su instalación concreta. Mantener/desarrollar el código en este
repositorio no sustituye esa obligación individual — el mantenedor del
repositorio no emite una declaración válida para todas las instalaciones
derivadas.

En la práctica, esto significa:
- Si instalas `aeat_module` para facturar en tu empresa (o para un
  cliente), **tú** (o tu empresa/asesoría) debéis firmar vuestra propia
  declaración responsable, referida a la versión exacta del módulo y al
  entorno (versión de Frappe/ERPNext) que tenéis realmente en producción.
- El módulo incluye en **AEAT Settings → sección "Declaración Responsable"**
  campos para guardar la *referencia* a esa declaración (nombre, versión,
  fecha, fichero firmado, notas) — es solo almacenamiento/visibilidad
  dentro de la interfaz, no sustituye la firma real por parte del
  responsable legal de cada instalación.
- El fichero PDF firmado en sí **no se publica** en este repositorio
  (es un documento identificativo de cada empresa/producto); solo el
  mecanismo para guardarlo/mostrarlo localmente en cada instalación.

## Sobre el versionado de la declaración (duda frecuente)

No existe aún un criterio único y 100% cerrado sobre cuándo hace falta
volver a firmar. Como referencia orientativa (confirmar siempre con tu
propia asesoría fiscal):

- Cualquier cambio que afecte al **núcleo de cumplimiento** (cálculo de
  huella, firma, encadenamiento de registros, envío/anulación VERI*FACTU)
  debería llevar una declaración nueva o actualizada, referida a la nueva
  versión.
- Cambios que NO tocan ese núcleo (documentación, UI, refactors
  internos sin impacto en el registro de facturación) son más discutibles;
  muchos productores optan igualmente por versionar la declaración junto
  con cada release para mantener una traza auditable clara.
- Un cambio de versión mayor de Frappe/ERPNext (p.ej. v16 → v17) cambia el
  entorno técnico subyacente y es razonable tratarlo como motivo para
  revalidar y volver a declarar, aunque el código de `aeat_module` no
  cambie.
- Recomendación práctica: conservar un histórico versionado (un fichero o
  entrada por versión declarada, con fecha), no sobrescribir siempre el
  mismo documento — facilita demostrar en una inspección qué versión
  estaba cubierta en cada momento.

## Exención de responsabilidad

Este software se distribuye "tal cual" (ver `license.txt`, MIT), sin
garantía de ningún tipo, incluyendo sin limitación el cumplimiento de
cualquier normativa fiscal. El uso de este módulo en producción para
facturar no exime a quien lo instala de verificar, con su propia
asesoría, el cumplimiento de sus obligaciones legales (incluida la
declaración responsable, el consentimiento de facturación electrónica
cuando aplique, y cualquier otra obligación del RD 1007/2023 y normativa
conexa).
