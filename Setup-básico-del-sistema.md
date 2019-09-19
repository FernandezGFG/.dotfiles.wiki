# Backlight del monitor: Control de brillo
La solución del problema se encuentra en el artículo de la ArchWiki, [Backlight](https://wiki.archlinux.org/index.php/Backlight). Recordar instalar el driver correspondiente, en este caso con el paquete `xf86-video-intel`. Una vez instalado, se puede controlar el brillo de la pantalla con `xorg-xbacklight`. 

En el [archivo de configuración de i3](https://github.com/FernandezGFG/.dotfiles/blob/master/i3/.config/i3/config#L212), se configuran las teclas de brillo para funcionar correctamente con las siguientes líneas:

```sh
# ~/.config/i3/config

# Backlight
bindsym XF86MonBrightnessUp exec xbacklight -inc 10 # increase screen brightness
bindsym XF86MonBrightnessDown exec xbacklight -dec 10 # decrease screen brightness
```

## Problemas que pueden surgir
El correcto funcionamiento de *xbacklight* puede comprobarse ejecutando el comando en terminal, por ejemplo, para incrementar el brillo de la pantalla:

```sh
xbacklight -inc 10
```

Si se obtiene el mensaje de error:

```
No outputs have backlight property
```

Puede que el problema sea:
- No tener instalado el driver `xf86-video-intel`,
- El *fast boot* o arranque rápido o inicio rápido de Windows, que suele generar problemas con el control de brillo. Por lo tanto puede llegar a corregirse si se desactiva esta característica desde Windows.

*Tener en cuenta que xbacklight solo funciona con Intel.* 

Ver más en el [artículo de la ArchWiki](https://wiki.archlinux.org/index.php/Backlight).

# Audio
El control del audio se realiza con ALSA (Advanced Linux Sound Architecture) que proporciona los drivers de la tarjeta de sonido. Leer más en el artículo de la ArchWiki, [Advanced Linux Sound Architecture](https://wiki.archlinux.org/index.php/Advanced_Linux_Sound_Architecture). Por defecto, ALSA tiene los canales muteados. Se puede habilitarlos instalando el paquete `alsa-utils` y ejecutando el comando:

```sh
alsamixer
```

En el [archivo de configuración de i3](https://github.com/FernandezGFG/.dotfiles/blob/master/i3/.config/i3/config#L212), se configuran las teclas de volumen para funcionar correctamente con las siguientes líneas:

```sh
# ~/.config/i3/config

# Volume
bindsym XF86AudioMute exec amixer set Master toggle;  exec pkill  -RTMIN+10 i3blocks
bindsym XF86AudioRaiseVolume exec amixer set Master 5%+; exec pkill  -RTMIN+10 i3blocks
bindsym XF86AudioLowerVolume exec amixer set Master 5%-; exec pkill  -RTMIN+10 i3blocks
```
# Batería
Para el manejo de la batería, se utilizan los módulos de **ACPI** (Advanced Configuration and Power Interface), para lo que se instala el paquete `acpi`.