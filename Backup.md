## Archivos de configuración
Una vez que uno es usuario regular de los distintos programas en linux, es normal que se lleve a cabo una personalización de ellos, que pasa a ser fundamental para su uso. Un ejemplo de ésto es **vim** y su archivo de configuración `.vimrc`. Esta personalización se guarda en los archivos de configuración, también denominados **dotfiles**, y en la carpeta `/etc`. Una práctica interesante es hacer control de versiones de estos archivos, a forma de backup o como oportunidad de volver atrás ante modificaciones con errores. 

### `\home`
Para realizar el control de versiones de los archivos de configuración en `\home` (como `.bashrc`, `.bash_profile`, `.vimrc`, `.gitconfig`) utilizo **GNU Stow**. GNU Stow es un *symlink farm manager*, que toma distintos paquetes de software y/o datos ubicados en directorios separados en el sistema de archivos, y los hace parecer que están instalados en el mismo lugar.

El repositorio con estos archivos de configuración se encuentra en [.dotfiles](https://github.com/FernandezGFG/.dotfiles).

### `\etc`
Para realizar el control de versiones de los archivos de configuración en `/etc` utilizo **etckeeper**. Etckeeper es una colección de herramientas para permitir que / etc sea almacenado en un repositorio git, mercurial, bazaar o darcs.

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

## Base de datos de pacman
El siguiente comando se puede utilizar para obtener un backup de la base de datos local de pacman:

`$ tar -cjf pacman_database.tar.bz2 /var/lib/pacman/local`

Donde *tar* es un programa para almacenar múltiples archivos en un único archivo, en este caso de backup, las opciones indican lo siguiente:
- *c*: crear el archivo (en este caso `pacman_database.tar.bz2`)
- *j*: filtra el archivo a través de **bzip2**.
- *f*: previo a dar el nombre del archivo a crear/utilizar *[chequear]*

Fuente y más información en `$ man tar`.

El archivo de backup será `pacman_database.tar.bz2` que podrá guardarse en una memoria USB por ejemplo. Luego para hacer la recuperación solo hay que colocar este archivo en el directorio *root*, es decir `/`, y ejecutar el siguiente comando:

`# tar -xjvf pacman_database.tar.bz2`

Para más información leer el artículo de la ArchWiki [pacman/Tips and Tricks: Backup the pacman database](https://wiki.archlinux.org/index.php/Pacman/Tips_and_tricks#Backup_the_pacman_database)


***
Qué es **bzip2**? Es un programa libre desarrollado bajo licencia BSD que comprime y descomprime ficheros usando los algoritmos de compresión de Burrows-Wheeler y de codificación de Huffman. 