# CantaPE

**[Descargar CantaPE.apk](https://github.com/alxgr08/CantaPE/releases/latest/download/CantaPE.apk)** · Android 8.0 o superior

Si tienes una bodega, un puesto o cualquier negocio que cobra por Yape, sabes lo que es estar atendiendo y tener que mirar el celular a cada rato para confirmar si el pago llegó. **CantaPE lo dice en voz alta por ti**: cuando entra un Yape, el teléfono anuncia algo como *"Recibiste 25 soles de María"*.

## Qué hace

- **Anuncia por voz cada Yape recibido**: solo el aviso, con el monto, o completo con el nombre de quien pagó.
- **Te saluda por tu nombre** y te deja elegir el tipo de voz y el volumen.
- **Guarda un historial** con un calendario semanal (o mensual) donde ves cada pago y el total del día.
- **Sigue funcionando con la pantalla apagada** y se reactiva solo si reinicias el teléfono.

## Cómo empezar

1. Instala el APK desde el enlace de arriba.
2. Abre CantaPE y toca **Vincular avisos de Yape**.
3. Activa el acceso a notificaciones cuando Android te lo pida.
4. Elige qué quieres escuchar y prueba la voz con **Probar voz**.

## Tu privacidad

- CantaPE **solo lee los avisos de Yape** e ignora los de cualquier otra app.
- **No usa internet**, no pide contactos, SMS ni acceso a tu cuenta bancaria.
- El historial se queda **solo en tu teléfono** y se borra si desinstalas la app.
- Nunca guarda números de teléfono, solo el nombre que aparece en el aviso.

> CantaPE es una app independiente: no pertenece a Yape ni al BCP. Anuncia lo que llega en la notificación, pero no reemplaza revisar tus movimientos en Yape.

## Hecho con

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
