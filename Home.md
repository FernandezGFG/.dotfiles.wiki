[![Open Source Love png2](https://badges.frapsoft.com/os/v2/open-source.png?v=103)](https://github.com/FernandezGFG)
[![Ask Me Anything !](https://img.shields.io/badge/Ask%20me-anything-1abc9c.svg)](mailto:fernandez.gfg@gmail.com)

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
Utilizo tanto DE (*Desktop Environment*) como WM (*Window Manager*). Por lo tanto realizo relativamente seguido cambios de sesión en el sistema. Para hacer ésto de forma cómoda hago uso de un display manager o login manager.

## Display manager
Para leer más sobre el uso de *display manager*, leer el [artículo de la ArchWiki](https://wiki.archlinux.org/index.php/Display_manager#Loading_the_display_manager).

En específico utilizo el display manager recomendado e instalado por default en el entorno de escritorio KDE, **SDDM** (Simple Desktop Display Manager). Viene instalado por defecto al realizar la instalación del entorno de escritorio KDE, por las dudas para su instalación se necesitan los poquetes `sddm` (principal) y `sddm-kcm` para el *KDE config module*. Para leer más sobre su instlación y configuración, leer el [artículo de la ArchWiki](https://wiki.archlinux.org/index.php/SDDM).

Para empezar a utilizar el display manager solo es necesario habilitar su servicio systemd mediante el siguiente comando de terminal:

```sh
systemctl enable sddm.service
```

Recordar que se habilitará en el próximo booteo. Si se desea comenzar a utilizarlo en el momento utilizar `systemctl enable --now`.

*NOTA: Este método funciona teniendo instalado el entorno de escritorio de KDE. No tengo conocimiento de que hayan problemas para un caso diferente.*

### Sesiones: `xsessions`
Las diferentes sesiones con las que es posible loguearse se encuentran en el directorio `/usr/share/xsessions/`, como archivos `.desktop`. Personalmente al utilizar i3 y KDE Plasma, dentro de éste se encuentran los archivos:

- `i3.desktop`
- `plasma.desktop`
- `i3-with-shmlog.desktop` **TO DO: Es una sesión de i3 con Debug, buscar cómo se utiliza** 

Estos archivos se crean aitomáticamente al instalar el entorno de escritorio o gestor de ventanas correspondiente.

### Configuración de SDDM
El archivo con la configuración por defecto de SDDM se encuentra en `/usr/lib/sddm/sddm.conf.d/default.conf`. Para personalizar el programa, se puede crear un archivo de configuración en `/etc/sddm.conf` o un directorio en `/etc/sddm.conf.d/`.

Personalmente, comencé por copiar el archivo con la configuración por defecto a `/etc/sddm.conf`.

La lista de temas disponibles (se puede agregar otros), se encuentran en el directorio `/usr/share/sddm/themes/`:

```sh
ls /usr/share/sddm/themes/
``` 

Personalmente me gusta el tema *maldives*. Se puede ver una vista previa ejecutando el comando:

```sh
sddm-greeter --test-mode --theme /usr/share/sddm/themes/maldives
```

Para cambiar el tema, se modifica la sección `[Theme]` en `/etc/sddm.conf`:

```sh
# /etc/sddm.conf

[Theme]
# Current theme name
Current=/usr/share/sddm/themes/maldives
```

Para leer más sobre cómo configurar el display manager, el [artículo de la ArchWiki](https://wiki.archlinux.org/index.php/SDDM) en conjunto con la [entrada de sddm.conf de las Arch Manual Pages](https://jlk.fjfi.cvut.cz/arch/manpages/man/sddm.conf.5).

## Desktop Environment: KDE Plasma
La instalación es a través del paquete `plasma`. Para poder lanzar el entorno de escritorio con comando `startx`, en archivo `.xinitrc`:

```sh
# ~/.xinitrc

exec startplasma-x11
```

### Lanzar aplicaciones en startup
Por defecto KDE habilita la opción de reestablecer la sesión previa en el login. Esto causa que se lancen aplicaciones como *Telegram Desktop* y *KToorent* cada vez que el usuario se loguea. Para cambiar esta opción, en **System Settings* ir a la opción *Startup and Shutdown*, luego *Desktop Session* y en la sección *On Login* tildar el casillero "*Start with an empty session*".

**TO DO: Verificar el archivo de configuración del DE**.

### Workflow
- Tareas en terminal con Konsole y Yakuake: `konsole` `yakuake`
- Gestor de archivos con Dolphin: `dolphin`
- Visualización de archivos con Okular: `okular`
- Edición de videos con Kdenlive: `kdenlive`

# Reproductor de video: VLC
Para la reproducción de videos utilizo VLC, paquete `vlc`. Su archivo de configuración se encuentra en [`.config/vlc/vlcrc`](https://github.com/FernandezGFG/.dotfiles/blob/master/vlc/.config/vlc/vlcrc).

Uno de los problemas que tuve fue el *freezing* en la reproducción de videos HD. La solución la encontré en el siguiente [artículo](https://www.vlchelp.com/stop-hd-video-from-freezing-vlc/).

# [Desarrollo en Python](https://github.com/FernandezGFG/.dotfiles/wiki/Desarrollo-en-Python)
- [Setup de Anaconda](https://github.com/FernandezGFG/.dotfiles/wiki/Desarrollo-en-Python#setup-de-anaconda)

# Workflow
## MATLAB R2018a
La carpeta de instalación (esto es decisión personal, de hecho hay mejores directorios donde ubicarlo), es `/usr/local/MATLAB/`. El binario a ejecutar para levantar la aplicación es `/usr/local/MARLAB/R2018a/bin/matlab`. Para hacer más sencillo su ejecución, se agrega al PATH el directorio `/usr/local/MARLAB/R2018a/bin/`, por lo tanto en el archivo `.bashrc`:

```sh
# ~/.bashrc

export PATH=$PATH:/usr/local/MATLAB/R2018a/bin/
```

Para poder ejecutar como usuario MATLAB desde el `home`, es necesario dar permisos de usuario a la carpeta de instalación, donde se encuentra el binario. **TO DO: Ver si solo es necesario dar permisos al binario `bin/matlab`**. Esto se realizó ejecutando:

```sh
sudo chmod +rwx -Rv /usr/local/MATLAB/
```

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

# Seguridad
Mi key expira el 4 de Octubre del 2020