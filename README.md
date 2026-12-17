# CantaPE

**[Descargar CantaPE.apk](https://github.com/alxgr08/CantaPE/releases/latest/download/CantaPE.apk)** · Android 8.0 o superior

Quien atiende una bodega, un puesto o cualquier negocio que cobra con Yape conoce la rutina: revisar el celular una y otra vez para comprobar si el pago entró. **CantaPE te avisa en voz alta**: cada vez que llega un Yape, el teléfono dice algo como *"Recibiste 25 soles de María"*.

## Funciones

- **Lee en voz alta los Yapes que recibes**: puedes elegir solo el aviso, el aviso con el monto o la versión completa con el nombre de quien pagó.
- **Se personaliza**: te saluda por tu nombre y puedes ajustar la voz y el volumen.
- **Lleva un registro** en un calendario semanal o mensual con cada pago y lo recaudado en el día.
- **Trabaja aunque la pantalla esté apagada** y vuelve a activarse por sí sola cuando reinicias el celular.

## Primeros pasos

1. Descarga e instala el APK con el enlace de arriba.
2. Entra a CantaPE y pulsa **Vincular avisos de Yape**.
3. Concede el acceso a notificaciones cuando Android lo solicite.
4. Define qué quieres oír y compruébalo con **Probar voz**.

## Privacidad

- **Únicamente revisa las notificaciones de Yape**; las de otras aplicaciones se descartan.
- **Funciona sin internet** y no solicita contactos, SMS ni datos de tu banco.
- El historial **permanece en tu celular** y desaparece al desinstalar la aplicación.
- No almacena números telefónicos, solo el nombre que muestra la notificación.

> CantaPE es un proyecto independiente, sin relación con Yape ni con el BCP. Repite lo que indica la notificación, así que conviene confirmar tus movimientos dentro de Yape.

## Tecnologías

Java · Android nativo · Text-to-Speech de Android.

<details>
<summary><b>Para desarrolladores: compilar y detalles técnicos</b></summary>

### Compilar

Abre la carpeta en Android Studio y ejecuta `assembleDebug`, o `gradlew.bat assembleDebug` con Android SDK y JDK 17 o 21.

El APK de release se firma con `cantape-release.jks`, configurado en `keystore.properties` (ambos fuera de Git). Compila con `gradlew.bat assembleRelease`. Opciones de distribución sin Google Play en `release/DISTRIBUCION_SIN_GOOGLE_PLAY.md`.

### Detalles

- Descarta cualquier notificación cuyo paquete no sea `com.bcp.innovacxion.yapeapp`; solo examina el título y el texto visible.
- Exige una expresión de recepción y un importe inequívoco con `S/`, `PEN` o `soles`. Si aparecen importes distintos, ignora el aviso. Si Yape cambia el formato, habrá que adaptar el analizador.
- Los duplicados se evitan con un hash del identificador de la notificación.
- `KeepAliveService` mantiene el proceso en primer plano; `BootReceiver` lo reinicia tras reiniciar o actualizar.
- Las voces Hombre y Mujer usan tonos grave y agudo de la voz española instalada; Android no garantiza ambas voces.
- Play Protect puede bloquear la instalación directa de un APK con acceso a notificaciones. Para pruebas personales, se puede instalar una vez por USB con Android Studio o ADB.

</details>
