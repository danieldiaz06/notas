<p align="center"><img src="apps/notas/assets/icono_windows.png" width="112" alt="Icono de Notas"></p>

<h1 align="center">Notas</h1>

<p align="center">Notas con carpetas, formato e imágenes, en Windows, Linux, Android y iPhone.</p>

<p align="center">Forma parte de mis apps de productividad: <a href="https://github.com/danieldiaz06/calendario">Calendario</a> · <a href="https://github.com/danieldiaz06/recordatorios">Recordatorios</a> · <a href="https://github.com/danieldiaz06/notas">Notas</a>, que comparten cuenta y datos a través de su <a href="https://github.com/danieldiaz06/servidor">servidor</a>.</p>

<p align="center"><a href="README.en.md">Read in English</a></p>

![Notas en Windows](docs/screenshots/notas.png)

Comparte cuenta y datos con Calendario y Recordatorios: funciona sin conexión
y se sincroniza con el servidor ([servidor](https://github.com/danieldiaz06/servidor), Supabase)
cuando hay red.

## Descargar

| Sistema | Archivo | Se actualiza sola |
|---|---|---|
| Windows 10/11 | [Notas-Setup.exe](https://github.com/danieldiaz06/notas/releases/latest/download/Notas-Setup.exe) | sí |
| Linux (x86_64) | [Notas-x86_64.AppImage](https://github.com/danieldiaz06/notas/releases/latest/download/Notas-x86_64.AppImage) | sí |
| Android 7 o posterior (arm64) | [Notas.apk](https://github.com/danieldiaz06/notas/releases/latest/download/Notas.apk) | sí |
| iPhone | [Notas.ipa](https://github.com/danieldiaz06/notas/releases/latest/download/Notas.ipa) | no |

Cada push a `main` compila la app en GitHub Actions y publica una versión nueva en *Releases*.

### Actualización automática

Al abrirse y cada 6 horas, la app mira en las *Releases* de este repositorio si hay una versión nueva. Si la hay, la
descarga en segundo plano, comprueba su SHA-256 y la pone al volver a abrir la app, o al momento con *Reiniciar y
actualizar*, abajo en la barra lateral. Para eso se conecta a GitHub; no envía ningún dato tuyo.
En Android, la primera actualización pide permiso; desde Android 12 las siguientes se instalan solas al salir de la app.

## Instalar en Windows

1. Descarga `Notas-Setup.exe` y ábrelo. Si aparece SmartScreen, pulsa "Más información" → "Ejecutar de todas formas" (el instalador no está firmado).
2. Se instala solo para tu usuario (no pide administrador) y crea la app en el menú Inicio; el icono del escritorio es opcional.
3. Se actualiza sola y conserva tus datos.
4. Para desinstalar: Configuración → Aplicaciones → Aplicaciones instaladas.

## Instalar en Linux

1. Descarga `Notas-x86_64.AppImage` y dale permiso para ejecutarse: `chmod +x Notas-x86_64.AppImage`.
2. Ábrelo. No se instala nada: la app es ese archivo. Déjalo en una carpeta tuya (por ejemplo `~/Aplicaciones`) para que pueda actualizarse.

Necesita GTK 3 y glibc 2.35 o posterior (Ubuntu 22.04, Debian 12, Fedora 36, Arch…).

## Instalar en Android

1. Descarga `Notas.apk` en el móvil y ábrelo. Android pide permitir la instalación desde el navegador.
2. Si Play Protect avisa, es porque la app no está en Google Play.

## Instalar en iPhone (con Sideloadly y un Apple ID gratuito)

1. Instala Sideloadly (sideloadly.io) e iTunes de Apple (no la versión de la Microsoft Store) en el PC.
2. Conecta el iPhone por cable y acepta "Confiar en este ordenador".
3. Arrastra el `.ipa` a Sideloadly, escribe tu Apple ID y pulsa *Start*.
4. En el iPhone: Ajustes → General → VPN y gestión de dispositivos → tu Apple ID → *Confiar*.
5. En iOS 16 o posterior, activa Ajustes → Privacidad y seguridad → *Modo de desarrollador* y reinicia.

Con un Apple ID gratuito la app caduca a los **7 días**: vuelve a pasarla con Sideloadly (los datos se conservan).

## Primer uso

Abre la app, pulsa "Crear una cuenta" y escribe tu email y una contraseña (mínimo 6 caracteres). Confirma el email con el enlace que te llega y entra con "Entrar". Usa la misma cuenta en todos tus dispositivos; una vez dentro, funciona también sin conexión.

## Atajos (Windows y Linux)

Ctrl+N nuevo · Ctrl+F buscar · Esc cerrar.

## Usar tus datos desde Claude (u otra IA)

Desde la app (icono del robot, junto a sincronizar) puedes crear un enlace de conector MCP para que tu
asistente vea y cambie tus datos. Cómo funciona y cómo añadirlo: [servidor](https://github.com/danieldiaz06/servidor).

## Desarrollo

- Flutter estable, Riverpod, go_router, Drift, Supabase, flutter_local_notifications.
- `apps/notas`: el `main.dart`, el icono, el widget y las carpetas de cada sistema.
- `packages/`: datos (base de datos local y sincronización), diseño (tema y componentes) y pantallas.
- `flutter analyze` y `flutter test` desde cada paquete; capturas con `CAPTURAS=1 flutter test --update-goldens` en `packages/pantallas`.
- Los iconos salen del repo de diseño común (`diseno`).

## Licencia

[MIT](LICENSE)
