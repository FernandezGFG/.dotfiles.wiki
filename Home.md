[![Open Source Love png2](https://badges.frapsoft.com/os/v2/open-source.png?v=103)](https://github.com/ellerbrock/open-source-badges/)
[![Ask Me Anything !](https://img.shields.io/badge/Ask%20me-anything-1abc9c.svg)](https://GitHub.com/Naereen/ama)

# [Setup básico del sistema](https://github.com/FernandezGFG/.dotfiles/wiki/Setup-b%C3%A1sico-del-sistema)
Para iniciar (leer más):
`xorg-server` y `xorg-xinit`
Como gestor de ventanas: `i3-gaps`

Para poder lanzar el gestor de ventanas con comando `startx`, en archivo `.xinitrc`:

```sh
# ~/.xinitrc

exec i3
```

Redes (leer más): `network-manager`, `network-manager-applet`

- [Backlight del monitor: Control de brillo](https://github.com/FernandezGFG/.dotfiles/wiki/Setup-b%C3%A1sico-del-sistema#backlight-del-monitor-control-de-brillo)
- [Audio](https://github.com/FernandezGFG/.dotfiles/wiki/Setup-b%C3%A1sico-del-sistema#audio)
- [Batería](https://github.com/FernandezGFG/.dotfiles/wiki/Setup-b%C3%A1sico-del-sistema#bater%C3%ADa)
- Multihead

Para el manejo de multiples monitores, se utiliza `xrandr` instalando el paquete `xorg-xrandr`. **TO DO: Configuración del multihead**.

- File manager: `ranger`
- Editor: `vim`
- Browser: `firefox`
- PDF viewer: `mupdf`
- Reproductor de video: `vlc`
- Mensajería: `telegram-desktop`

### Utilities
- `unzip`
- `p7zip`

- `ktorrent`
- `gwnviewer`

# Automatización de tareas
## Scripts: `~/.local/bin/`
- `cldir`: Organizar automáticamente todos los archivos de una carpeta determinada (la utilizo principalmente en la carpeta `~/Downloads`), moviendolos a sus respectivas carpetas según extensión. Cada vez que se realiza alguna acción, se crea un *log* que queda registrado en el archivo `~/.local/log/cldir_history.log`.

## Cron
La automatización de tareas se realiza con **cron**, un planificador de tareas basado en tiempo. La implementación de cron utilizada es `cronie`. Para su funcionamiento es necesatio habilitar el servicio asociado:

```sh
sudo systemctl enable cronie
sudo systemctl start cronie
```

Para añadir una crontab, se edita ejecutando el comando:

```sh
crontab -e
```

Para listar todas las crontabs añadidas y guardarlas en el archivo `crontab_list.txt`:

```sh
crontab -l >> crontab_list.txt
```

El archivo sirve como un backup de los crontab utilizados.

Leer más sobre cron en el artículo de la ArchWiki [Cron](https://wiki.archlinux.org/index.php/Cron).

# Interfaz de usuario
Utilizo tanto DE (*Desktop Environment*) como WM (*Window Manager*). 

## DE: KDE Plasma
La instalación es a través del paquete `plasma`. Para poder lanzar el entorno de escritorio con comando `startx`, en archivo `.xinitrc`:

```sh
# ~/.xinitrc

exec startplasma-x11
```

### Workflow
- Tareas en terminal con Konsole y Yakuake: `konsole` `yakuake`
- Gestor de archivos con Dolphin: `dolphin`
- Visualización de archivos con Okular: `okular`
- Edición de videos con Kdenlive: `kdenlive`

# Workflow
## MATLAB R2018a
Explicar instalación y troubleshooting de MATLAB: `libselinux` y `libsepol`. Para el correcto funcionamiento de las ventanas del programa (errores en Simulink), se siguieron los pasos explicados en [esta respuesta del foro](https://www.mathworks.com/matlabcentral/answers/364551-why-is-matlab-unable-to-run-the-matlabwindow-application-on-linux#answer_288902).

## LaTeX
La distribución de LaTeX que utilizo es **TeX Live**, y para asegurarme de tener todos los paquetes, instalo `texlive-most`, es algo que me gustaría corregir, ya que este paquete contiene muchas cosas que no utilizo. Para la bibliograbía **BibLaTeX**, con `biber`.

Cuando creo documentos en LaTeX, incorporo usualmente imagénes. Para acondicionar las imágenes o realizar capturas de pantalla, utilizo `gimp`. Me gustaría cambiar este software por otro más minimalista.

Leer más sobre la distribución en el artículo de la ArchWiki [TeX Live](https://wiki.archlinux.org/index.php/TeX_Live).

## KiCad

## Captura  grabación de pantalla
Resolución del "flickering" al grabar la pantalla utilizando el entorno de escritorio KDE, en la respuesta al siguiente [issue](https://github.com/vkohaupt/vokoscreen/issues/171#issuecomment-278997329).

# Mantenimiento del sistema
Toda la información con la que se elaboró esta sección proviene del artículo de la ArchWiki [System maintenance](https://wiki.archlinux.org/index.php/System_maintenance). El principal objetivo es llevar a la práctica todas las recomendaciones y exponerlo con la mejor documentación posible y en español e ingles a través de este repositorio.

- [Comprobar errores](https://github.com/FernandezGFG/.dotfiles/wiki/Comprobar-errores)
- [Backup](https://github.com/FernandezGFG/.dotfiles/wiki/Backup)
- Actualizar del sistema
- Limpiar el sistema de archivos