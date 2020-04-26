# Instalación
Los paquetes utilizados son:
- `transmission-cli` - daemon de transmission
- `transmission-remote-cli-git` - interfaz para el daemon (AUR)

# Daemon de Transmission
El daemon se puede iniciar ejecutando:

```sh
$ transmission-daemon
```

Y se puede detener ejecutando:

```sh
$ transmission-remote --exit
```
Para reducir la cantidad de entradas de journal, se utiliza como wrapper el siguiente script:

```sh
#!/bin/sh
killall transmission-daemon 2> /dev/null
transmission-daemon --foreground --log-info 2>&1 | while read line; do
	echo $line |
		grep -v "announcer.c:\|platform.c:\|announce done (tr-dht.c:" |
		grep -v "Saved.*variant.c:" |
		while read line; do
			echo $line | grep -q "Queued for verification (verify.c:" &&
				notify-send --app-name="Transmission Started" "${line#* * }"
			echo $line | grep -q "changed from .Incomplete. to .Complete." &&
				notify-send --app-name="Transmission Complete" "${line#* * }"
			echo $line | systemd-cat --identifier="TransWrap" --priority=5
		done 2>&1 > /dev/null
	done&disown
```

Y por lo tanto, en `.bashrc` se crea el siguiente alias:

```sh
#~/.bashrc
alias transmission-daemon=transwrap.sh
```

*Fuente: Artículo de la ArchWiki: [Transmission](https://wiki.archlinux.org/index.php/transmission)*