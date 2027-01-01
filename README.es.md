# Tiziane

[English](README.md)

Programa gratuito para Windows y Mac que convierte lo que grabas en LOG en vídeo terminado, en tu propio ordenador. Está pensado para trabajos sencillos, como vídeo inmobiliario a 25 fps: cámara lenta fluida, planos estables, paredes rectas y el mismo color en todas las habitaciones. No hace falta saber etalonar. No sube nada a internet y no modifica los originales.

[**Descargar para Windows**](https://github.com/AdrianGarnacho/Tiziane-installer/releases/latest/download/Tiziane-Setup.exe) · [**Descargar para Mac**](https://github.com/AdrianGarnacho/Tiziane-installer/releases/latest/download/Tiziane-Mac.dmg) · [Instalación y novedades](https://github.com/AdrianGarnacho/Tiziane-installer/releases/latest) · [Cómo se usa](#cómo-se-usa) · [Preguntas](#preguntas) · [Licencia](#licencia)

**¿Tienes una versión del antiguo repositorio Tiziane?** Esas versiones, incluida la 1.1.0, buscan actualizaciones en el repositorio anterior. Termina los trabajos en curso, cierra Tiziane e instala la nueva descarga a mano una vez. En Windows elige la carpeta de instalación actual. En Mac sustituye Tiziane en Aplicaciones. Conserva tus originales y las copias de seguridad de tus proyectos.

![Ventana de Tiziane con el original a la izquierda y el resultado a la derecha](docs/screenshot.es.webp)

## Antes y después

**Cámara lenta.** 25 fps a mitad de velocidad. A la izquierda se repite cada fotograma. A la derecha el programa crea los que faltan.

![Una persona camina a mitad de velocidad: a saltos a la izquierda, fluida a la derecha](docs/samples/es/slow-motion.webp)

**De LOG a Rec.709.** El mismo clip en S-Log3, tal como se grabó y ya convertido, sin tocar ningún ajuste.

![El mismo clip en LOG, apagado, y con color y contraste naturales](docs/samples/es/color.webp)

**Estabilizar y enderezar.** El plano original es estable. Le añadimos temblor y dos grados de inclinación para probarlo.

![Una escalera movida e inclinada a la izquierda. Estable y nivelada a la derecha](docs/samples/es/steady.webp)

<sub>Clips hechos a partir de <a href="https://opencontent.netflix.com">Sparks</a>, © Netflix, con licencia <a href="https://creativecommons.org/licenses/by/4.0/deed.es">CC BY 4.0</a>. Pasamos el máster sin etalonar a S-Log3 a 25 fps y lo procesamos. Netflix no respalda este programa.</sub>

## Qué puede hacer

| | |
| --- | --- |
| **Cámara lenta** | 2, 4 u 8 veces más lento, o más fps. RIFE 4.25 crea los fotogramas que faltan. No mezcla planos distintos y el sonido se alarga sin cambiar de tono. |
| **Inmobiliaria, en un clic** | Una receta que convierte el LOG, iguala el color de todas las habitaciones, estabiliza, endereza las paredes, corrige las luces que parpadean y ralentiza a la mitad. |
| **Estabilizar** | Sigue la imagen para saber cómo se movió la cámara. Si la imagen no basta, como a oscuras, usa el giroscopio de la cámara con Gyroflow. Hay cuatro fuerzas, desde suave hasta trípode. |
| **Paredes rectas** | Nivela el vídeo y pone verticales paredes, puertas y ventanas. |
| **Color** | Reconoce el perfil con el que grabó la cámara y lo pasa a Rec.709, listo para ver. La curva se adapta a cada clip, así que las ventanas y las lámparas conservan su detalle en vez de quedarse en manchas blancas. |
| **Color para DaVinci Resolve** | Entrega cualquier cámara en DaVinci Intermediate. Todos tus clips entran en Resolve en el mismo espacio, sin un CST para cada uno. En log solo se aplican cambios que un CST interpreta bien: blancos, exposición, parpadeo y ruido. |
| **Blancos** | Iguales en todos los vídeos, los de la cámara, automáticos, a mano o con cuentagotas. Puedes elegir un vídeo de referencia y los demás lo siguen. |
| **Look desde una imagen** | Arrastra una foto o un fotograma de película y tus vídeos toman su aire: contraste, tinte de las sombras, verdes y cielo. La piel sigue natural. Eliges la intensidad, guardas el look y lo compartes. |
| **LUTs en cualquier cámara** | Abre un LUT `.cube` hecho para una cámara y úsalo en clips de cualquier otra cuyo perfil LOG conozca Tiziane. Antes convierte cada clip, así que salen parecidos. Tú eliges la intensidad. |
| **Luz** | Exposición automática, contraste, luces, sombras, blancos, negros, saturación, intensidad y claridad. También quita el parpadeo de las luces LED. |
| **Ruido y nitidez** | Mide el grano del clip y lo limpia comparando cinco fotogramas seguidos. |
| **Limpiar voz** | Quita el viento, el tráfico, el aire acondicionado y el siseo de detrás de una voz, con DeepFilterNet 3. Tú eliges cuánto. Está apagado hasta que lo enciendes, porque también quita la música y el sonido del lugar. **Igualar volumen** es otro interruptor, que deja la voz de todos los vídeos a un volumen parecido sin que sature. |
| **De 1080p a 4K** | Cuatro formas de ampliar. **IA fiel**, la predeterminada, respeta caras y letras. **IA nitidez** e **IA nitidez máxima** dan una imagen más nítida, pero parte del detalle no se grabó y las letras pequeñas pueden cambiar; tardan cerca de media hora por cada minuto de vídeo con una RTX 4070, y una hora en un Mac con M4. **Rápido** no usa IA. |
| **Tarjetas y carpetas** | Copia tus tarjetas a un trabajo y comprueba cada archivo. Los resultados quedan en una carpeta por trabajo, con otra dentro para cada cámara. |
| **Exportar** | H.265 de 10 bits, H.264, AV1, ProRes 422 HQ y DNxHR HQX, con tres calidades y cambio de tamaño. |

**Perfiles de cámara.** El programa lee el perfil en las notas que cada cámara deja en el archivo y lo convierte solo. Si el archivo no lo dice, te avisa y lo eliges en una lista. Nunca convierte a ciegas.

| Marca | Perfiles |
| --- | --- |
| Sony | S-Log3, S-Log2, S-Log |
| DJI | D-Log2, D-Log. D-Log M con su LUT |
| Canon | C-Log3, C-Log2, C-Log |
| Panasonic, Leica | V-Log, L-Log |
| Fujifilm | F-Log2 C, F-Log2, F-Log |
| Nikon, RED | N-Log, Log3G10 |
| ARRI, Blackmagic, Kinefinity | LogC4, LogC3, Film Gen 5, DaVinci Intermediate, KineLOG3 |
| Apple | Apple Log 2, Apple Log |
| GoPro | GP-Log2, Protune. GP-Log con su LUT |
| Otros móviles | Xiaomi Mi-Log, OPPO O-Log y O-Log2, vivo Log, Huawei H-Log. Samsung Log con su LUT |
| HDR | HLG, PQ |

**Probados con clips reales:** S-Log3 con S-Gamut3.Cine (Sony a7 V, Sony a7 IV, Sony a7C II, Sony FX3), D-Log2 (DJI Osmo Pocket 4P), Apple Log 2 (iPhone 17 Pro) y HLG (iPhone 17 Pro, Sony a7 III). Los demás siguen la fórmula que publica su fabricante, pero aquí todavía no se han probado con material real. El programa marca los probados y te dice de qué tipo es el tuyo. Si el tuyo no está en la lista, [cuéntanos](https://github.com/AdrianGarnacho/Tiziane-installer/issues) si el color sale bien o mal.

**Cualquier otro perfil** funciona con el LUT que ofrece su fabricante. Elige **Cargar un LUT (.cube)** en **Perfil del clip**. Si la cámara nombra el perfil en sus archivos, el programa usará ese LUT solo a partir de entonces. Los vídeos normales, de móvil o de cámara, no necesitan nada.

**Idiomas:** inglés y español.

## Qué necesitas

- Windows 10 u 11 de 64 bits, o un Mac con chip de Apple (M1 o posterior) y macOS 14 o posterior.
- Unos 10 GB libres en Windows, o 3 GB en Mac, y conexión a internet para instalarlo. Después funciona sin conexión.
- En Windows, una tarjeta NVIDIA si quieres que vaya rápido. Sin ella todo funciona, pero la cámara lenta es muy lenta.

Segundos con un clip de 8 segundos a 25 fps, con una sola tarea en cada uno:

| Tarea | RTX 4070 de 12 GB | MacBook Pro M4 de 24 GB |
| --- | --- | --- |
| De LOG a Rec.709 | 8,6 | 8,5 |
| Cámara lenta 2×, rápida | 20,3 | 46,1 |
| Estabilizar | 7,6 | 10,0 |
| Quitar ruido, automático | 12,8 | 18,8 |
| De 1080p a 4K | 16,2 | 31,6 |
| Los cinco vídeos en la cola | 55,9 | 108,8 |

Medido con la versión 1.8.0 y los mismos clips 4K en los dos equipos; el de ampliar es 1080p. Los tuyos pueden tardar más o menos. La cámara lenta de mejor calidad tarda más. En Mac, la primera cámara lenta de cada tamaño tarda hasta 20 segundos más, porque prepara el modelo.

Cierra otros programas que usen la gráfica. En la versión 1.1.0, con DaVinci Resolve abierto en la RTX 4070, todo a la vez tardó el triple.

La receta «Inmobiliaria», con todo activado, tarda 30 segundos con un clip 4K de 8 segundos en la RTX 4070. Ese clip no es LOG; uno que lo sea puede tardar algo más.

## Instalar

### Windows

1. Descarga `Tiziane-Setup.exe` de la [última versión](https://github.com/AdrianGarnacho/Tiziane-installer/releases/latest).
2. Ábrelo y elige el idioma. El programa no está firmado, así que Windows puede avisar: pulsa **Más información** y **Ejecutar de todas formas**.
3. Espera a que termine. Puede tardar varios minutos.

El instalador lo trae todo: Python, FFmpeg, PyTorch, Gyroflow, ExifTool, los modelos y los perfiles de lentes. No hace falta instalar nada antes ni ser administrador. Todo se queda dentro de la carpeta del programa y se va con él al desinstalar. Lo único que no puede instalar es el controlador de NVIDIA, y te avisa si falta o es demasiado antiguo.

Si algo falla, el motivo está al final de `installer\setup.log`, dentro de la carpeta del programa. Vuelve a abrir el instalador y seguirá donde se quedó.

### Mac

1. Descarga `Tiziane-Mac.dmg` de la [última versión](https://github.com/AdrianGarnacho/Tiziane-installer/releases/latest), ábrelo y arrastra Tiziane a **Aplicaciones**.
2. Abre Tiziane. macOS dice que no puede comprobarlo, porque firmar un programa para Mac cuesta dinero cada año y este es gratuito. Cierra el aviso con **OK**.
3. Abre **Ajustes del Sistema › Privacidad y seguridad**, baja hasta **Seguridad** y pulsa **Abrir igualmente** junto a Tiziane. El botón aparece durante una hora, más o menos, después del paso 2. macOS te pide la contraseña y no vuelve a preguntar.
4. Espera a que se prepare. Solo descarga lo que necesita la primera vez, y puede tardar varios minutos.

No hace falta tener Homebrew, Python ni nada más. Todo lo que descarga va a `~/Library/Application Support/Tiziane`, y si algo falla el motivo está ahí, en `installer/setup.log`. Para desinstalarlo, borra esa carpeta y el programa. Tus vídeos están en `Películas/Tiziane` y no se borran.

## Cómo se usa

1. Arrastra vídeos o carpetas a la ventana.
2. Elige una receta en **Vídeos**, como «Inmobiliaria» o «Vídeo de móvil» (al dejar el cursor encima, un cartel dice para qué sirve y qué hace), o abre una herramienta a la izquierda y mueve sus ajustes. La imagen cambia al momento. En **Aplicar a** eliges si es para este vídeo o para todos.
3. Si quieres exportar solo una parte, arrastra los tiradores azules de la línea de tiempo, o pulsa **I** y **O** en el primer y el último fotograma. Con **Espacio** se reproduce el vídeo con su color nuevo.
4. Pulsa **Procesar**. Los resultados se guardan en `Vídeos\Tiziane` (`Películas/Tiziane` en un Mac), ordenados por fecha y receta. En **Ajustes** puedes elegir otra carpeta.

Los ajustes valen para un vídeo, para varios o para toda la cola, y puedes guardar tus propias recetas. Si un vídeo falla, los demás siguen.

**Para no perder tiempo con planos malos,** Tiziane mira unos momentos de cada vídeo mientras la cola está parada. Marca los que tiemblan, están desenfocados, muy oscuros, con sombras negras o con mucha luz quemada, y te lleva al momento. Es un aviso, no una nota: no cambia el resultado, puede equivocarse y lo quitas con un clic. Se apaga en **Ajustes**.

**Para arreglarlos,** mira la recomendación: estabilizar, subir la luz o quitar ruido. La herramienta que ayuda cambia de color. **Arreglar** la enciende en ese vídeo, o en todos los marcados desde **Vídeos**. No procesa nada, y puedes cambiarlo después. Lo que no se puede recuperar, como un desenfoque, se dice en el aviso.

**Para quedarte con lo mejor de cada vídeo,** Tiziane sigue la cámara de principio a fin, en los que duran hasta 5 minutos, y propone quitar lo que se graba mientras la colocas o la bajas. También dice qué planos irían bien a cámara lenta. Lo ves encima de la línea de tiempo y lo aceptas con **Recortar** o **Cámara lenta**, vídeo a vídeo. Desde **Vídeos**, el botón **Ver** te lleva al siguiente que tiene una propuesta. No se recorta nada hasta que tú lo dices, y con la **✕** junto a la duración vuelve el vídeo entero. Se apaga en **Ajustes**.

**Para dar el mismo color a todo un rodaje,** deja un vídeo a tu gusto y pulsa **Usar como referencia de color**. Los demás siguen su balance de blancos, su brillo y sus ajustes de imagen. Los clips que muestran la misma habitación se igualan a la vez, con las superficies que comparten, y por eso el primero tarda más en salir. Los demás copian la referencia, tinte incluido. **Buscar vídeos de la misma habitación** los agrupa y propone una referencia para cada una. Para igualar solo una habitación, selecciona antes sus vídeos.

**Para dar a tus vídeos el look de una imagen,** arrastra una foto o un fotograma de película a la ventana, o elígelo en **Color**. El programa encuentra solo las sombras, la piel, los verdes y el cielo. Si un punto no está en su sitio, arrástralo. El resultado tiene el aire de la imagen, no es una copia: la luz y los colores de tu plano siguen siendo los tuyos. El mismo look cambia igual todos los clips, así que los cortes encajan. **Compartir este look** guarda un archivo `.tizlook` pequeño, con el color y sin la imagen. Los looks son para el resultado Natural (Rec.709); el LOG sigue siendo LOG.

**Para usar un LUT que has comprado o descargado,** arrastra el archivo `.cube` a la ventana, o ábrelo en **Color**, y di para qué vídeo se hizo, por ejemplo Sony S-Log3. Lo dice la página de donde lo bajaste. Tiziane convierte cada clip en LOG a ese perfil y después aplica el LUT, así que el mismo vale para una Sony, un DJI y un iPhone. Un LUT hecho para LOG no se aplica a los clips que ya tienen su color final, y el programa te avisa. Si el tuyo se hizo para vídeo terminado, elige **Vídeo terminado, Rec.709** y va encima del resultado Natural.

**Para vaciar tus tarjetas,** pulsa **Importar de tarjetas**. Las tarjetas y cámaras conectadas aparecen solas. Si alguna no aparece, o si ya la tienes copiada en una carpeta o un disco externo, usa **Elegir carpeta o disco…**. Ponle nombre al trabajo e impórtalas una detrás de otra, o añade más otro día eligiendo el mismo trabajo. Todo lo que tiene la tarjeta se copia en la carpeta `Originales` del trabajo, ordenado por cámara y tarjeta, y cada archivo se vuelve a leer del disco y se compara antes de decirte que la tarjeta está a salvo. Una tarjeta ya importada solo trae lo nuevo, y una copia interrumpida sigue donde se quedó. Los vídeos esperan en la cola hasta que los proceses, y Tiziane trabaja siempre con las copias, nunca con la tarjeta. Si arrastras vídeos directamente desde una tarjeta, te propone importarla antes. Tiziane solo lee las tarjetas: nunca las borra ni las formatea.

<img src="docs/cards.es.webp" width="560" alt="Tres tarjetas importadas a un trabajo: una comprobada, otra copiándose y otra en espera">

**Para tener ordenado un rodaje,** arrastra la carpeta con todas sus tarjetas y abre **Organizar**. Elige **Por trabajo** y escribe su nombre. Los resultados van a una carpeta con el nombre y la fecha del trabajo, con otra dentro para cada cámara, y el árbol te enseña cómo va a quedar todo antes de procesar. Todas las tarjetas de una cámara van juntas. Dos cámaras del mismo modelo se distinguen por lo que cada una escribe en sus archivos (Sony, DJI y otras) y, si no hay nada, Tiziane te pregunta cuando dos de sus clips se grabaron a la vez. Puedes ponerle a cada cámara un nombre como «Dron». Si una tarjeta está copiada dos veces, sus vídeos se procesan una sola vez. Tus originales no se mueven ni cambian de nombre.

Los resultados que conviene mirar van a una carpeta **Review** dentro del trabajo, por ejemplo cuando la cámara lenta puede tener un error o se ha recortado mucho la imagen. Pulsa **Está bien** y el vídeo pasa a la carpeta de su cámara. Puedes apagar esta carpeta en **Organizar**.

**Para saber qué ha pasado,** pulsa **Informe** en la hoja de contactos. Deja en la carpeta del trabajo una página con cada vídeo, lo que se le ha hecho, lo que ha fallado y lo que queda por revisar. La abre cualquier navegador, que también la imprime o la guarda como PDF. No necesita internet.

**Para dejarlo trabajando,** enciende **Procesar al terminar de copiar** en la ventana de importar. Los vídeos de las tarjetas se procesan con los ajustes de la cola en cuanto se copian todas. Tiziane comprueba antes que los originales y los resultados caben en el disco. Si además enciendes el apagado automático, el ordenador se apaga al final, salvo que una tarjeta no se haya copiado entera.

**Para ver todo el rodaje de un vistazo,** abre **Resultados** y elige el trabajo. La hoja de contactos enseña cada clip antes y después, y al pasar el ratón por una imagen se mueve la línea. Los clips por revisar van primero, con el motivo y el momento. Abre uno para ir directo a ese punto, cambiar sus ajustes o descartarlo. **Guardar como imagen** pone toda la hoja en una sola imagen. **Limpiar lista** vacía Resultados cuando se llena demasiado, y la tecla **Supr** (**⌫** en un Mac) quita solo el elegido. Tus vídeos siguen en sus carpetas y puedes volver a mostrarlos en la lista.

![Las carpetas de un trabajo con tres cámaras, antes de procesar](docs/organize.es.webp)

Para cambiar el idioma, abre **Ajustes** (**Settings**) y elígelo en **Idioma** (**Language**).

### Desde la línea de comandos

Abre una terminal en la carpeta del programa:

```bat
.venv\Scripts\python -m start_tiziane process clip.mp4 --slowmo 50 --interpolate fast --stabilize
.venv\Scripts\python -m start_tiziane process clip.mp4 --rec709 --white-balance --exposure auto
.venv\Scripts\python -m start_tiziane process cocina.mp4 dormitorio.mp4 --rec709 --white-balance --wb-mode match --reference salon.mp4 --exposure auto
.venv\Scripts\python -m start_tiziane process clip.mp4 --from 4 --to 12 --stabilize
.venv\Scripts\python -m start_tiziane process clip.mp4 --davinci --format prores_hq
.venv\Scripts\python -m start_tiziane process --help
```

En un Mac, la carpeta del programa es `~/Library/Application Support/Tiziane` y el comando es `.venv/bin/python -m start_tiziane`.

`probe` muestra lo que el programa sabe de un clip: cámara, perfil de color, fps, giroscopio y más.

## Preguntas

**¿Cambia mis vídeos?** No. Solo los lee. Cada resultado es un archivo nuevo.

**¿Qué modo de cámara lenta elijo?** Empieza con el rápido. El de mejor calidad calcula el movimiento en los dos sentidos, comete menos errores y tarda más.

**Mi clip es D-Log M, Samsung Log u otro perfil sin fórmula pública.** Descarga el LUT a Rec.709 del fabricante, como los que DJI ofrece en la página de cada dron o cámara, y cárgalo en **Perfil del clip**. El programa no se inventa fórmulas que nadie ha publicado.

**Un vídeo termina «Con avisos» y me pide revisar un momento.** El programa compara su cámara lenta con fotogramas reales de tu clip. Los espejos, las barandillas y los giros rápidos son difíciles, así que te dice dónde mirar. Si se ve mal, prueba el modo de mejor calidad o deja ese vídeo a velocidad normal.

**¿Por qué recorta un poco al estabilizar o enderezar?** Mueve o inclina la imagen y tapa los bordes ampliándola. El programa dice cuánto ha recortado.

**¿Cómo abro en Resolve los archivos en DaVinci Intermediate?** Con la línea de tiempo en DaVinci WG / Intermediate no hace falta convertir nada. Si el proyecto usa gestión de color, pon DaVinci WG / Intermediate como espacio de entrada de los clips, porque los archivos de vídeo no tienen una etiqueta estándar para él.

**¿Falta algo en el Mac?** No. La corrección de lente también funciona, con objetivos de focal fija compatibles. Importar desde tarjeta funciona igual, pero en Mac solo se ha probado con tarjetas simuladas.

**¿Funciona con AMD o Intel?** En Windows sí, y puede codificar con esas tarjetas, pero el resto del cálculo lo hace el procesador.

## Cómo funciona

Cada fotograma se decodifica y se codifica una sola vez. Entre medias todo se calcula en coma flotante, en este orden:

> decodificar → quitar ruido → parpadeo → estabilizar y enderezar → color y luz → tamaño → fotogramas nuevos → nitidez → codificar

La excepción es Gyroflow y la corrección de lente, que escriben antes un archivo intermedio de alta calidad.

## Colaborar

Los errores y las ideas van en [Issues](https://github.com/AdrianGarnacho/Tiziane-installer/issues). Si un clip da problemas, adjunta el texto que da `.venv\Scripts\python -m start_tiziane probe clip.mp4`. Revísalo antes, porque puede incluir datos de tu cámara.

**Para añadir un idioma,** copia `src\tiziane\locales\es.json` con el código de tu idioma, como `fr.json`, y traduce el texto de la derecha de cada línea. Aparece solo en Ajustes.

## Licencia

Tiziane es gratis, también para trabajos cobrados, y lo que haces con él es tuyo. Su código es privado. No puedes vender el programa, modificarlo ni repartirlo con otro nombre. La [licencia](LICENSE.es.md) lo cuenta completo.

Tiziane se apoya en [RIFE](https://github.com/hzwer/Practical-RIFE), [Gyroflow](https://github.com/gyroflow/gyroflow), [FFmpeg](https://ffmpeg.org), [Qt](https://www.qt.io) y otros proyectos abiertos. La lista completa, con sus licencias, está en [THIRD_PARTY.md](THIRD_PARTY.md).
