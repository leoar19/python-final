# Clase 9 Más actividad en Python
Hoy vamos a hacer actividad en Python en un día como programadores:
En este caso vamos a hacer lo que hace PyCharm por nosotros, ahora podemos hacer esto, si quieres saber más, investiga utilizando el tutor de IA, para que crezcas en tus conocimientos del entorno virtual de Python.

1. Abrir la terminal de Git Bash o terminal en Linux, debe ser como administrador en Window

2. Creamos una carpeta o directorio: 
```sh
mkdir python-final
```

3. Entramos en ella: 
```sh
cd python-final
```
4. Iniciamos el repositorio:
```sh
git init
```
5. Creamos un archivo:
```sh
touch finales.py
```
6. Abrimos VSC:
```sh
code .
```
7. En terminal ingresamos el comando para saber la versión de Python que tenemos instalada:
```sh
python -V

python3 -V
```
8. Creamos el entorno virtual en Python:
```sh
python -m venv venv # En Windows

python3 -m venv venv #Creamos el entorno virtual
```
9. Activamos el entorno virtual:
```sh
source venv/bin/activate #Activamos el entorno virtual en Linux

venv/scripts/activate #En windows
```
10. Hacemos actualización del pip de Python
```sh
python3 -m pip install --upgrade pip #Actualizamos el pip

python -m pip install --upgrade pip #En windows
```
11. Investigar ¿Qué es el pip y porque lo actualizamos?
> Respuesta: <br>
El nombre pip significa Pip Installs Packages (o Preferred Installer Program). Su función principal es conectar tu entorno local de desarrollo con el Python Package Index (PyPI), que es el repositorio central público donde miles de desarrolladores comparten sus librerías de código abierto (como Django, Pandas o Requests).¿Por qué lo actualizamos?Mantener pip actualizado a su última versión es una práctica fundamental en el desarrollo de software por las siguientes razones:Seguridad mejorada: Las versiones antiguas pueden contener vulnerabilidades que expongan tu sistema al descargar paquetes maliciosos. Las actualizaciones corrigen estos fallos de seguridad.Compatibilidad de paquetes: Las librerías modernas exigen con frecuencia formatos de empaquetado recientes. Si tu pip es obsoleto, fallará al intentar instalar paquetes nuevos.Corrección de errores (Bugs): Resuelve problemas internos del propio programa que causan fallas inesperadas, congelamientos o interrupciones durante las descargas.Mayor velocidad: Cada versión optimiza los algoritmos de resolución de dependencias, reduciendo drásticamente el tiempo de descarga e instalación.Nuevas funciones: Agrega comandos avanzados y un mejor manejo de entornos virtuales.Cómo actualizar pipPara actualizar la herramienta a su última versión, debes ejecutar uno de los siguientes comandos en la terminal o símbolo del sistema de tu computadora:En Windows:bashpython -m pip install --upgrade pip

12. Hacer al primer commit de este trabajo y unirlo al repositorio remoto.

13. Enviar el enlace del repositorio remoto donde tiene que tener un README.md con todos los detalles de lo que les fui mostrando en comandos, y las respuesta del punto 11 de más arriba.

Necesito el enlace de un repositorio de un integrante de cada grupo, esto antes de las 23 horas. Me envian el enlace a mi correo, los espero.

Esta es la última clase de este semestre, recuerden que ya no hay prórroga, entregen todo lo solicitado el 30 de junio, les deseo felices vacaciones.

Profesor Ariel Betancud