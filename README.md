# Reapply 1.1 para iPhone

SwiftUI · iOS 17 o posterior · Xcode 16 o posterior. Un solo destino. El código de la app usa únicamente frameworks de Apple.

[Descargar el proyecto SwiftUI](Reapply-iOS.zip)

## Abrir y exportar

1. Abre **Reapply.xcodeproj** en la Mac. Selecciona el esquema Reapply y un iPhone en el simulador. Ejecuta con ⌘R.
2. Para instalar en tu iPhone, selecciona tu equipo en Signing & Capabilities. Cambia el identificador app.reapply.mobile si tu cuenta requiere uno propio.
3. El flujo **Reapply iOS** valida los cálculos, compila y genera el IPA sin firmar. Encuéntralo como artefacto **Reapply-iPhone** en [Actions](../../actions). Los avisos en un iPhone se comprueban por separado.

## Primer uso

Al abrir Reapply por primera vez, toca **Permitir** en el aviso de iOS. Los recordatorios vienen activados. Si rechazas el permiso, toca la campana para abrir Ajustes y autoriza las notificaciones. Al volver, Reapply comprueba el permiso y programa las revisiones futuras.

La rutina comienza vacía. Toca **Agregar**, elige el tipo de producto, indica el intervalo y guarda. Toca **Ya me apliqué** o ✓ al usarlo. El primer aviso se cuenta desde la aplicación, no desde la creación del producto. Para editarlo o pausarlo, toca el nombre. Para deshacer la última aplicación, abre Historial.

Al actualizar desde 1.0 con el mismo identificador y firma, se descartan los datos que estaban marcados como demostración. Se mantienen los productos y el historial de una rutina personal. No desinstales la versión anterior si deseas conservar tus datos.

Los aros muestran tiempo restante. Al tocar ✓, el próximo aviso se calcula desde el momento del registro. Se programa un único aviso local por producto. Modificar el intervalo recalcula la hora desde el último registro. Con cero minutos solo se registra la aplicación. El modo privado oculta los nombres en los avisos. iOS puede silenciarlos o retrasarlos según los ajustes de concentración y notificaciones.

La rutina se guarda en un archivo JSON del contenedor de la app. Se conservan 60 productos y hasta 1000 registros. Eliminar un producto conserva su historial. La app no requiere cuenta y no transmite datos a un servidor.

## Criterios para los avisos

- Protector solar. Se sugieren dos horas al aire libre con independencia del FPS. Reaplica también después de nadar o sudar. [American Academy of Dermatology](https://www.aad.org/public/everyday-care/sun-protection/shade-clothing-sunscreen/how-to-apply-sunscreen).
- Repelente. Registra DEET o icaridina y la concentración. Se usa el intervalo indicado en el envase. La concentración por sí sola no determina la duración. [CDC Yellow Book](https://www.cdc.gov/yellow-book/hcp/environmental-hazards-risks/mosquitoes-ticks-and-other-arthropods.html).
- Antifúngicos y antibacterianos. Empiezan en solo registro. Si la pauta indica intervalos uniformes, el selector convierte la frecuencia diaria en horas. No se calculan dosis, máximos diarios ni fechas de fin del tratamiento.
- Hidratante y otros. Admite intervalos manuales de hasta siete días.

## Diseño nativo

Cada referencia se adaptó con SwiftUI. Los enlaces apuntan a los catálogos originales. Ninguna biblioteca web se ejecuta en el teléfono.

| Referencia | Adaptación | Ubicación |
| --- | --- | --- |
| [React Bits](https://reactbits.dev) · CountUp | Transición numérica al cambiar los minutos | Design.swift · Hero |
| [Aceternity UI](https://ui.aceternity.com) · Stateful Button | Confirmación temporal con marca verde, vibración y opción de deshacer | ReapplyApp.swift · row y dock |
| [Motion Primitives](https://motion-primitives.com) · Text Loop | Cambio de contenido al pasar al siguiente producto, con transición breve | ReapplyApp.swift · products |
| [Cult UI](https://cult-ui.com) · Texture Button | Botón con degradado, borde de luz y sombra | Design.swift · TextureLabel |
| [Animate UI](https://animate-ui.com) · Bell | Respuesta de la campana con SF Symbols | ReapplyApp.swift · header |
| [Libraries.dev](https://libraries.dev/orbs) · Orbs | Luz radial que aparece detrás del envase | Design.swift · Orb |
| [Emil Kowalski](https://github.com/emilkowalski/skills) | Pulsación a escala 0,97, animaciones cortas y respeto a Reducir movimiento | Design.swift · Press y Hero |

## Verificación

Ejecuta desde la raíz con Swift instalado.

```sh
swiftc Reapply/Models.swift Checks/main.swift -o /tmp/reapply-checks
/tmp/reapply-checks
```

Antes de distribuir, prueba un intervalo de un minuto en el teléfono con la pantalla bloqueada. Comprueba que se reciba un solo aviso. Repite pausando, eliminando y deshaciendo el registro. Prueba asimismo con permisos denegados y con el modo privado activado.
