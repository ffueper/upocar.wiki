# COMANDOS GIT:

INICIAR GIT:
git init

CLONAR: 
git clone --branch develop https://gitlab.fujiemergya.es/fomento/i-eit-web.git

ELIMINAR REPOSITORIO creado con git init: 
rm -rf .git

VER LISTADO DE COMMIT:
git log

ACTUALIZAR REPOSITORIO LOCAL:
git pull

VER RAMAS:
git branch -a

CAMBIAR DE RAMA:
git checkout <branch-name>

AGREGAR CAMBIOS (Dentro de la carpeta donde está el archivo modificado): 
git add nombreArchivo.xml

GUARDAR CAMBIOS EN LOCAL:
git commit -m "mensaje"

SUBIR CAMBIOS AL REPOSITORIO: 
git push origin develop