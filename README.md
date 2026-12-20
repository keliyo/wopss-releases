<p align="center">
  <img src="media/wopss.png" width="100%" alt="Wopss · Tu PC a punto para trabajar, estudiar y jugar. Vista de Limpieza con el espacio que se puede recuperar por categoría.">
</p>

<p align="center">
  <strong>Cuida tu PC sin perderte entre los menús de Windows.</strong><br>
  Elige qué se abre al encenderlo, recupera espacio y revisa tu conexión.<br>
  Cuando toque jugar, mide el rendimiento y guarda tus partidas.
</p>

<p align="center">
  <a href="https://github.com/keliyo/wopss-releases/releases/latest/download/Wopss-Installer.exe"><img src="media/descargar.svg" width="244" alt="Descargar Wopss para Windows"></a>
  &nbsp;
  <a href="https://github.com/keliyo/wopss-releases/releases"><img src="media/versiones.svg" width="180" alt="Novedades de cada versión"></a>
  &nbsp;
  <a href="https://discord.gg/PkPPwh6JWH"><img src="media/discord.svg" width="152" alt="Comunidad de Wopss en Discord"></a>
</p>

<p align="center">
  Windows 10 y 11 · 64 bits · Español e inglés · Actualizaciones automáticas
</p>

## ¿Qué te gustaría mejorar hoy?

| Windows tarda en arrancar | El disco está casi lleno |
| :--- | :--- |
| [![Inicio de Windows con interruptores para elegir las aplicaciones que se abren al iniciar sesión](media/arranque.png)](media/arranque.png) | [![Limpieza con el espacio que ocupan los temporales, los registros y las cachés](media/limpieza.png)](media/limpieza.png) |
| ¿Se abren cinco programas cuando solo necesitas el navegador? En **Limpieza → Arranque**, elige cuáles pueden iniciarse solos. Los demás seguirán instalados. | En **Limpieza → Archivos**, comprueba cuánto espacio puedes recuperar antes de borrar nada. También puedes limpiar por separado la caché de Chrome y la de Edge. |
| **El PC va lento y no sabes por qué** | **Se corta la videollamada** |
| [![Médico del PC con avisos de poco espacio en el disco y un reinicio pendiente](media/diagnostico.png)](media/diagnostico.png) | [![Prueba de conexión al router y a Internet en reposo y durante una descarga](media/red.png)](media/red.png) |
| Abre **Diagnóstico → Médico**. Wopss te avisa si queda poco espacio o hay un reinicio pendiente. La revisión solo lee el estado del equipo. Tú decides qué cambiar. | ¿Ocurre cuando alguien descarga algo? En **Red → Lag**, compara la respuesta del router y de Internet antes y durante una descarga. Así sabrás dónde empezar a investigar. |

**¿Estudias o trabajas con muchas ventanas?** En **Optimizar → Windows** puedes hacer que Alt + Tab muestre solo ventanas, ver más archivos en el Explorador con la vista compacta o evitar que Windows vuelva a abrir las aplicaciones de la sesión anterior. [Ver las novedades de Wopss 4.2](https://github.com/keliyo/wopss-releases/releases/tag/v4.2).

## Cuando toca jugar

**¿144 FPS y aun así notas tirones?** Una media alta puede esconder el instante en que se congela la imagen. En este ejemplo, un fotograma tardó 41 ms. En Wopss, al seleccionar el pico del segundo 29, puedes ver cómo iban el procesador y la gráfica en ese momento.

![Medición de ejemplo en Wopss con ocho tirones y el pico del segundo 29 seleccionado junto a los datos del procesador y de la gráfica.](media/rendimiento.png)

En **Diagnóstico → Rendimiento**, mide una partida, cambia un ajuste y repite el mismo recorrido. Compara los FPS medios, el 1 % low y los tirones para saber si el cambio te ha ayudado.

| Ajustes para jugar | Copias de partidas |
| :--- | :--- |
| [![Modo juego con las opciones de captura, prioridad de procesos y ratón](media/juego.png)](media/juego.png) | [![Juegos seleccionados para guardar copias de las partidas y su configuración](media/partidas.png)](media/partidas.png) |
| Ajusta la prioridad del juego, el ratón y la grabación en segundo plano desde **Optimizar → Modo juego**. | Guarda varias versiones de tus partidas y ajustes en los juegos compatibles. Puedes hacer una copia automática al cerrar el juego. |

¿Te falta sitio para instalar otro juego? [Mira cuánto ocupan tus juegos, mods y capturas en cada disco](media/espacio.png) desde **Limpieza → Espacio**.

*Capturas de Wopss 4.2 con datos de demostración. Pulsa una imagen para ampliarla. El espacio recuperable y el rendimiento varían según el equipo y su configuración.*

## Tu primera revisión

1. **[Descarga Wopss-Installer.exe](https://github.com/keliyo/wopss-releases/releases/latest/download/Wopss-Installer.exe)**, abre el instalador y pulsa **Instalar**. Wopss necesita permisos de administrador para aplicar ajustes de Windows.
2. En **Diagnóstico → Médico**, consulta los avisos y las sugerencias para tu equipo. Puedes cerrar la revisión sin cambiar nada.
3. Antes de aplicar ajustes, crea un **punto de restauración** desde **Inicio → Acciones rápidas**. Si vas a liberar espacio, revisa la selección y el contenido de la papelera antes de confirmar el borrado.

> El instalador no lleva certificado de firma de código y Windows puede mostrar un aviso de SmartScreen. Comprueba que la descarga procede de este repositorio oficial. Si tienes dudas, cancela la instalación y consulta a la [comunidad](https://discord.gg/PkPPwh6JWH).

<details>
<summary><strong>¿Qué archivo necesito de la página de versiones?</strong></summary>

Elige **Wopss-Installer.exe**. El resto de los archivos se usan para las actualizaciones o los genera GitHub. Este repositorio distribuye las versiones compiladas de Wopss. Los enlaces «Source code» de GitHub contienen los archivos de esta página.

</details>

<details>
<summary><strong>¿Cómo se actualiza Wopss?</strong></summary>

Al abrirse, Wopss busca actualizaciones y descarga los componentes que han cambiado. Comprueba la firma del manifiesto de actualización y la huella de cada archivo antes de instalarlo. Puedes dejar que termine al cerrar la aplicación o elegir **Reiniciar y actualizar** en **Acerca de → Actualizaciones**.

</details>

<details>
<summary><strong>¿Puedo deshacer los cambios?</strong></summary>

En **Copias de seguridad → Restauración** puedes revisar los cambios guardados y deshacerlos por tandas. La eliminación de archivos durante una limpieza es irreversible. Revisa la selección antes de confirmar.

</details>

---

<p align="center">
  <strong>Empieza con una revisión de tu PC.</strong><br><br>
  <a href="https://github.com/keliyo/wopss-releases/releases/latest/download/Wopss-Installer.exe"><img src="media/descargar.svg" width="244" alt="Descargar la última versión de Wopss"></a><br><br>
  <a href="https://github.com/keliyo/wopss-releases/releases">Todas las versiones</a> · <a href="https://discord.gg/PkPPwh6JWH">Ayuda y comunidad en Discord</a>
</p>
