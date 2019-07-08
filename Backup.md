## Lista de paquetes instalados
Para llevar un seguimiento de los paquetes que he instalado, no solo como una forma de backup, sino también como una forma de observar paquetes que ya no utilizo y así poder desinstalarlos, uso el siguiente comando:

`$ pacman -Qqetn > pkglist.txt`

Donde la opción *Q*, lista  los paquetes instalados y se filtra con las siguientes opciones:
- *q*: solo mostrar el nombre de los paquetes y no su versión y demás información.
- *e*: mostrar paquetes explícitamente instalados.
- *t*: no mostrar paquetes solamente requeridos por otros, ya que luego al instalar la lista restante, éstos se instalarán como dependencias.
- *n*: mostrar paquetes instalados solo de forma nativa (se filtran por ejemplo los paquetes instalados desde la AUR).
La lista de archivos restante, que básicamente son todos aquellos archivos que instalé con `sudo pacman -S [nombre del paquete]`, se guarda en el archivo `pkglist.txt`.
Luego para obtener la lista de paquetes instalados desde la AUR o otras fuentes, utilizo el siguiente comando:

`$ pacman -Qqem > foreignpkglist.txt`

Donde la opción *m*, restringe la salida solo a paquetes instalados manualmente desde fuentes externas. Esta lista de paquetes se guarda en el archivo `foreignpkglist.txt`.

Esta división es dado que si en el futuro quiero automatizar el proceso de instalación de paquetes, cada lista se instala de forma diferente.

Esto se obtuvo del artículo de la ArchWiki [pacman/Tips and Tricks: List of installed packages](https://wiki.archlinux.org/index.php/Pacman/Tips_and_tricks#List_of_installed_packages) y de `$ man pacman`.