[Русский](README.md) · [English](README.en.md) · **Español** · [简体中文](README.zh-CN.md)

<div align="center">

<img src="cover.png" alt="Словоплёт, juego de palabras">

# Словоплёт

**Adivina la palabra de cinco letras.** Diccionario ruso, clasificación, ocho temas —
y un juego que sigue funcionando en el metro.

[**▶ Jugar en el navegador**](https://slovoplet.iluh.in/) ·
[**⬇ Descargar para Android**](https://slovoplet.iluh.in/update.php?a=download) ·
[**📖 Wiki**](../../wiki)

</div>

---

## Reglas

Introduce una palabra de cinco letras y el juego coloreará cada letra:

| | |
|---|---|
| 🟨 | la letra está en el lugar correcto |
| 🟦 | la letra aparece en la palabra, pero en otro lugar |
| ⬜ | la letra no aparece en la palabra |

Tienes cinco intentos. Modos:

- **Palabra aleatoria** — una palabra nueva en cada partida. Las victorias,
  las rachas y los tiempos cuentan para la clasificación si has creado un
  perfil; también puedes jugar como invitado.
- **Duelo** — dos jugadores adivinan la misma palabra a la vez. Sobre el
  tablero ves la barra del rival: sus intentos solo en colores, sin letras.
  Gana quien acierta en menos intentos; en caso de empate, el más rápido.
  Partida rápida con un rival al azar o una mesa para un amigo por enlace,
  revancha y una clasificación propia de duelos.
- **Blitz** — tres minutos para formar todas las palabras que puedas: dos o
  tres letras ya están abiertas y vale cualquier palabra del diccionario.
  Tiene su propia clasificación.
- **Amigos** — elige tu propia palabra y envía el enlace: la tabla mostrará
  cuál de tus amigos es el más culto, y al primer puesto se le puede dar un
  premio: una dedicatoria o una medalla en el perfil.

El diccionario es apto para toda la familia: no hay palabras sobre alcohol,
drogas o violencia, ni palabrotas ni insultos, y los nombres de los
jugadores se revisan para evitar groserías.

## Temas

Ocho temas: seis esquemas de color tranquilos y dos con carácter.

- **Cuaderno** — una hoja cuadriculada con margen, hojas rayadas en las
  ventanas, letras escritas a mano y casillas que no se rellenan, sino que
  se colorean: con rotulador fluorescente, bolígrafo azul o lápiz.
- **Tiempo** — el tablero vive el tiempo que hace ahora en tu ventana: un
  rayo de sol que broncea las letras, estrellas de noche, hojas al viento,
  gotas en el cristal y filas que se mojan, gorros de nieve y hielo cuando
  hiela. Para quien tiene perfil. La ciudad la determina nuestro propio
  servidor con su propia base de datos, sin pedir la ubicación y sin
  enviar tu dirección a nadie ([detalles](https://slovoplet.iluh.in/privacy.html)).

Ambos temas están en el sitio web y en la aplicación.

## Aplicación para Android

- **Funciona sin conexión.** El tablero, el teclado y el diccionario están
  incluidos en la aplicación: la partida empieza al instante, incluso sin
  conexión. La palabra del día y la clasificación siguen dependiendo del
  servidor — [por qué](../../wiki/Offline).
- **Tiene personalidad.** De vez en cuando, el juego comenta lo que ocurre:
  detecta si abusas de una misma letra, fallas tres palabras o ganas al primer
  intento. Como máximo una vez por partida, y nunca a costa del jugador.
- **Mide el tiempo con justicia.** El cronómetro solo avanza mientras el juego
  está abierto en pantalla: al minimizarlo, se detiene. Una partida alargada
  por pausas prolongadas no cuenta para tu récord personal de tiempo, por lo
  que los récords son comparables.
- **Se actualiza solo.** Las nuevas versiones se descargan dentro del juego,
  sin navegador. Android pide permiso una sola vez; después, en Android 12 o
  posterior, se instalan sin ventanas mientras el juego está minimizado. Si lo
  instalaste desde una tienda, esa tienda se encarga de actualizarlo.
- **Se abre en una pantalla de inicio que invita a jugar.** Una sola pantalla:
  una pregunta, un botón y tres enlaces de navegación. Las partidas sin terminar
  se abren directamente, sin pasos adicionales.
- **Nada de más.** Menos de 1,5 MB, sin publicidad ni rastreadores. El juego no
  pide acceso a la cámara, los contactos ni la ubicación; el único permiso que
  solicita es instalar sus propias actualizaciones.
- **Los enlaces se abren en el juego.** El enlace a un duelo o a la palabra
  de un amigo abre directamente la aplicación, y «Enviar» abre el menú del
  sistema para compartir.
- **Requiere** Android 7.0 o posterior.

Descarga el archivo de la [página de versiones](../../releases) o directamente
[del sitio web](https://slovoplet.iluh.in/update.php?a=download): está firmado con
la misma clave, por lo que la actualización se instala sobre el juego existente.

## Ordenador e iPhone

El sitio web es una PWA, así que se instala como una aplicación normal: su
propia ventana sin barra de direcciones, un icono en el menú Inicio o en la
pantalla de inicio, y arranca sin conexión.

- **Windows.** Se está preparando la publicación en Microsoft Store; los
  paquetes ya compilados están en [`msstore/`](msstore/). Mientras tanto,
  abre [el juego](https://slovoplet.iluh.in) en Edge y pulsa el icono de
  instalación de la barra de direcciones: es exactamente la misma aplicación.
- **iPhone y iPad.** No hay una aplicación independiente: «Поделиться»
  (Compartir) → «На экран „Домой“» (Añadir a la pantalla de inicio).
- **Chrome** en cualquier sistema: menú «⋮» → «Установить приложение»
  (Instalar aplicación).

La versión para Windows tiene algo que el APK no tiene: el paquete no
contiene una copia del juego, sino la dirección del sitio web, así que las
nuevas versiones llegan solas, sin actualizar la aplicación.

## Si tu versión es anterior a la 2.9.1

Desde la 2.9.1 el nombre del paquete es `com.iluhin.slovoplet`; antes, en el
sitio web, era `com.iluhin.fiveletters`. Para el teléfono es otra aplicación:
instala la nueva, entra con tu nombre y borra la anterior. El perfil y las
estadísticas se conservan: están en el servidor.

## Historial de versiones

Todas las versiones y sus descripciones están en la [página de versiones](../../releases):
desde la primera aplicación contenedora, la 1.4, hasta la actual. El archivo más
reciente siempre está en la [última versión](../../releases/latest), y el sitio
web ofrece ese mismo archivo.

## Qué contiene este repositorio

Solo versiones e información sobre el juego: notas de las versiones, paquetes
de compilaciones anteriores, los paquetes para Microsoft Store y la wiki. El código fuente del sitio web y de
la aplicación sigue siendo cerrado por ahora.

Esta rama es el **canal estable**: toda la historia del juego desde la 1.4
hasta la versión actual. También existe la rama [beta](../../tree/beta), un
canal independiente donde se prueban las actualizaciones parciales de la
aplicación sin reinstalarla. Sus compilaciones se marcan como versiones
preliminares y no aparecen en «Latest».

## Preguntas y sugerencias

[Issues](../../issues): si el juego rechaza una palabra válida, algo falla
o tienes una idea.

---

© Илья Анисимов · [iluh.in](https://iluh.in)
