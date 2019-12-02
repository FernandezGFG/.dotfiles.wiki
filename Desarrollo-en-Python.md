# Setup de Anaconda
Comencé utilizando *pip para la instalación de paquetes y a gestión de entornos virtuales, pero por problemas a la hora de trabajar en proyectos con herramientas como *OpenCV*, *Jupyter notebooks* o el proyecto *robopy*, hice la transición a la distribución *Anaconda* (ver más en la [página principal de Anaconda](https://www.anaconda.com/distribution/)).

Para el setup de *Anaconda*, me guié con el video de Corey Schafer (que por cierto genera una gran cantidad de contenido sobre este lenguaje de programación y de una calidad increíble) en el siguiente [link](https://www.youtube.com/watch?v=YJC6ldI3hWk).

## Dependencias
En la documentación de Anaconda, para la [instalación en Linux](https://docs.anaconda.com/anaconda/install/linux/), se menciona una serie de dependencias a instalar. Para Arch Linux son las siguientes:

```bash
$ pacman -S libxau libxi libxss libxtst libxcursor libxcomposite libxdamage libxfixes libxrandr libxrender mesa-libgl  alsa-lib libglvnd
```

## Descarga de la distribución
La descarga se realiza desde la página principal, en la sección [Download](https://www.anaconda.com/distribution/#download-section), seleccionando la opción (en mi caso) de Linux 64-Bit y versión de Python 3.7 a la fecha en que se publica esto (Diciembre 2019).

Luego se ejecuta el script *.sh* en una terminal y se siguen los pasos aceptando la licencia y demás. Al finalizar, si se eligió la instalación en el directorio por defecto, todos los archivos de Anaconda se encontrarán en el directorio `~/anaconda3`.

Luego de la instalación, si se abre el archivo de configuración de bash, se puede observar que al final se agregó el siguiente bloque:

```bash
# ~/.bashrc

# >>> conda initialize >>> 
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/home/ggf/anaconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else    
    if [ -f "/home/ggf/anaconda3/etc/profile.d/conda.sh" ]; then
        . "/home/ggf/anaconda3/etc/profile.d/conda.sh"
    else    
        export PATH="/home/ggf/anaconda3/bin:$PATH"
    fi      
fi
unset __conda_setup
# <<< conda initialize <<<
```

Donde puede observarse que se agrega al *PATH* el directorio de binarios de *Anaconda*. Para cargar esta configuración se puede abrir una nueva terminal o hacer source del archico de configuración mediante `source ~/.bashrc`, y luego ejecutar en la terminal `conda init`. Si la instalación fue exitosa, al acceder al prompt de python se debería observar algo como lo que sigue:

```bash
(base) [user@hostname ~]$ python
Python 3.7.4 (default, Aug 13 2019, 20:35:49) 
[GCC 7.3.0] :: Anaconda, Inc. on linux
Type "help", "copyright", "credits" or "license" for more information.
```

## Activación del entorno *base* en startup
Se puede observar que siempre que se ejecuta una terminal automáticamente se activa el entorno *base*. Personalmente no deseo estar permanentemente en dicho entorno, por lo tanto cambió su activación por defecto ejecutando lo siguiente:

```bash
$ conda config --set auto_activate_base False
```
Y puede observarse (para ir llevando un registro de los archivos de configuración), que se generó en el `home` el [archivo de configuración de conda](https://github.com/FernandezGFG/.dotfiles/blob/master/python/.condarc) con lo siguiente:

```bash
# ~/.condarc

auto_activate_base: false
```

De ahora en más, la activación del entorno base será mediante la ejecución del siguiente comando:

```bash
$ conda activate
```

Y para salir de dicho entorno:

```bash
$ conda deactivate
```