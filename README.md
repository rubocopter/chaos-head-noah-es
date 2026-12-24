<p align="center">
  <img src="assets/banner/noah-castellano.png" alt="CHAOS;HEAD NOAH — Traducción al español" width="760">
</p>

# CHAOS;HEAD NOAH — Traducción al español

<p align="center">
  <img alt="Plataforma: Windows" src="https://img.shields.io/badge/plataforma-Windows-0078D6?style=flat-square">
  <img alt="Edición: Steam" src="https://img.shields.io/badge/edición-Steam-1b2838?style=flat-square">
  <img alt="Committee of Zero: 1.1.3" src="https://img.shields.io/badge/CoZ-1.1.3-6f42c1?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/rubocopter/chaos-head-noah-es/releases/latest"><strong>Descargar última versión</strong></a>
  ·
  <a href="https://github.com/rubocopter/chaos-head-noah-es/issues/new/choose">Informar de un problema</a>
  ·
  <a href="CHANGELOG.md">Historial de cambios</a>
</p>

<p align="center">
  <a href="https://ko-fi.com/onitaku"><img alt="Support me on Ko-fi" src="https://ko-fi.com/img/githubbutton_sm.svg"></a>
</p>

Traducción completa al castellano de **CHAOS;HEAD NOAH** para Steam, revisada editorialmente y preparada para jugar sobre **CHAOS;HEAD NOAH Overhaul Patch 1.1.3** de Committee of Zero.

## Instalación y actualización

Necesitas Windows x64, una copia legítima de CHAOS;HEAD NOAH para Steam y [Committee of Zero Overhaul Patch 1.1.3 para Steam](https://sonome.dareno.me/projects/chn-patch.html).

### Paquete ZIP de v1.2.1

Si has descargado `CHAOS-HEAD-NOAH-ES-v1.2.1.zip`, comprueba su SHA-256 con `SHA256SUMS.txt` e instala Python 3.12 o posterior. Cierra el juego y el lanzador de CoZ. Extrae todo el ZIP a una carpeta aparte y abre PowerShell allí. Usa una carpeta de respaldo nueva y situada fuera de `languagebarrier`.

```powershell
py -3 .\install.py apply --target "C:\ruta\CHAOS;HEAD NOAH\languagebarrier" --backup "C:\ruta\respaldo-noah-v121"
```

El mismo comando sirve para instalar sobre CoZ limpio o actualizar directamente desde v1.0.0 y v1.1.0. Si ya tienes v1.2.0, ya tienes los mismos archivos traducidos.

### Instalador CLI de v1.2.0

Si has descargado `CHAOS-HEAD-NOAH-ES-v1.2.0-CLI.exe`, aplícalo sobre CoZ recién instalado, antes de abrir el juego por primera vez. Las instrucciones de ese ejecutable están en [las notas de v1.2.0](docs/releases/v1.2.0.md).

## Novedades

- **v1.2.1** corrige el rechazo de `fonts/fontData.bin` tras el primer arranque de CoZ Steam 1.1.3. El instalador respalda la caché y CoZ la vuelve a generar al arrancar. Se verificaron la instalación, la actualización y la restauración en copias del juego.
- **v1.2.0** amplía la revisión narrativa, corrige la correspondencia de glifos españoles e incorpora traducciones de portada, menú, aviso de inicio y otras pantallas. Los textos pendientes de composición están en [las notas de v1.2.0](docs/releases/v1.2.0.md).

## Capturas de la interfaz

<p align="center"><img src="assets/screenshots/tips-v1.1.0.jpg" alt="Lista de TIPS con rótulos de interfaz en español" width="700"></p>

<p align="center"><img src="assets/screenshots/biblioteca-v1.1.0.jpg" alt="Biblioteca de CG, sonido, vídeo y lista de TIPS en español" width="700"></p>

<p align="center"><img src="assets/screenshots/configuracion-v1.1.0.jpg" alt="Configuración de teclas con rótulos en español" width="700"></p>

## Capturas de la traducción

<p align="center"><img src="assets/screenshots/grimm-neidhardt.jpg" alt="Conversación de Grimm y Neidhardt en español" width="700"></p>

<p align="center"><img src="assets/screenshots/a-duras-penas.jpg" alt="Escena narrativa: A duras penas logré encontrar algo a lo que agarrarme" width="700"></p>

<p align="center"><img src="assets/screenshots/mystery-girl.jpg" alt="Escena de la fotografía de mystery girl" width="700"></p>

## Volver a la instalación anterior

Con el juego y el lanzador de CoZ cerrados, usa el respaldo creado al instalar o actualizar con v1.2.1.

```powershell
py -3 .\install.py restore --backup "C:\ruta\respaldo-noah-v121"
```

Si el respaldo lo creó el CLI de v1.2.0, usa el comando de restauración de [esa versión](docs/releases/v1.2.0.md).

## Compatibilidad y problemas

La traducción es compatible con **CHAOS;HEAD NOAH de Steam + Committee of Zero Overhaul Patch 1.1.3**. El instalador comprueba que los archivos correspondan a una base o una versión de origen admitida antes de aplicar cambios.

Si encuentras un problema, abre un [issue en GitHub](https://github.com/rubocopter/chaos-head-noah-es/issues/new/choose) e incluye estos datos según el caso.

- **Instalación:** indica el mensaje mostrado por el instalador y adjunta una captura.
- **Traducción:** adjunta una captura e indica la escena o el contexto.
- **Compatibilidad:** especifica tu edición del juego y la versión de Committee of Zero.

No compartas archivos del juego ni del parche y evita publicar rutas que contengan datos personales.

<details>
<summary><strong>Detalles técnicos</strong></summary>

El instalador v1.2.1 comprueba los hashes de los archivos y reconstruye los CPK a partir de deltas VCDIFF. El ZIP incluye el código fuente del instalador, la receta de compilación y el binario de xdelta3 3.2.0. El `README.md` del ZIP contiene las instrucciones para reproducir la compilación.

</details>

## Créditos y aviso

- **CHAOS;HEAD NOAH:** MAGES. / Spike Chunsoft y sus titulares correspondientes.
- **CHAOS;HEAD NOAH Overhaul Patch:** Committee of Zero.
- **Traducción al español:** onitaku — proyecto `chaos-head-noah-es`.

Proyecto fan no oficial. No está afiliado ni respaldado por MAGES., Spike Chunsoft ni Committee of Zero. Se requiere una copia legítima del juego. Los nombres, marcas, imágenes y contenidos de CHAOS;HEAD NOAH y del parche pertenecen a sus respectivos titulares; su inclusión aquí sirve únicamente para identificar y mostrar el proyecto. Este repositorio no concede derechos sobre esos materiales.

## Derechos de autor y reutilización

Las aportaciones editoriales originales de esta traducción, en la medida en que sus derechos correspondan al responsable del proyecto, se publican **con todos los derechos reservados** y sin una licencia general de reutilización. La traducción es derivada de una obra comercial y de una base de traducción de terceros: esta declaración **no concede ni pretende asumir derechos** sobre el juego o el parche Committee of Zero.

Consulta [derechos, procedencia y permisos](DERECHOS_Y_REUTILIZACION.md) antes de copiar, modificar, integrar o redistribuir archivos. Puedes compartir el enlace a la versión oficial del proyecto.

## Descargas

Los paquetes de cada versión, `SHA256SUMS.txt` y los avisos de licencias de terceros se distribuyen en [GitHub Releases](https://github.com/rubocopter/chaos-head-noah-es/releases).
