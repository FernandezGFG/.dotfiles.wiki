## Servicios systemd fallidos
Comprobar si algún servicio de systemd ha fallado:

`$ systemctl --failed`

De no haber errores el output debería ser el siguiente:

`
0 loaded units listed. Pass --all to see loaded but inactive units, too.
To show all installed unit files use 'systemctl list-unit-files'.
`

Leer más sobre [systemd](https://wiki.archlinux.org/index.php/Systemd#Analyzing_the_system_state).

## Logfiles
Buscar errores en los archivos de registro ubicados en `/var/log`, así como errores de alta prioridad en el systemd journal:

`# journalctl -p 3 -xb`

**En el output obtengo errores con icestick (herramienta para desarrollo en FPGA), corregir y luego editar wiki**.

Leer más sobre [systemd journal](https://wiki.archlinux.org/index.php/Systemd/Journal) y sobre el [Xorg troubleshooting](https://wiki.archlinux.org/index.php/Xorg#Troubleshooting).