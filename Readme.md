==========Agregado para tu lista de comandos de "Emergencia":

git remote remove origin: Elimina la conexión con el servidor actual para poder reconfigurarla.

git branch -M main: Renombra la rama actual a "main" de forma forzada (útil para estandarizar con GitHub).

git remote -v: (Repaso) Úsalo siempre antes de un push para ver si la URL que aparece es la correcta.


=============== Comandos Básicos de Git Bash ================

git init: Inicializa un nuevo repositorio de Git en la carpeta actual.

git clone <url>: Crea una copia local de un repositorio remoto existente. git remote origin <url>

git add <archivo>: Añade cambios en archivos específicos al área de preparación (staging).

git add . : Añade todos los cambios actuales al área de preparación.

git commit -m "<mensaje>": Guarda los cambios del staging en el historial con un mensaje descriptivo.

git status: Muestra el estado actual de la rama, archivos modificados y qué está en el staging.

git log: Muestra el historial de commits realizados en la rama actual.

git branch: Lista las ramas locales; permite crear o eliminar ramas.

git checkout <rama>: Cambia de una rama a otra o restaura archivos.

git switch <rama>: Una forma más moderna y clara de cambiar entre ramas.

git merge <rama>: Une los cambios de la rama especificada a la rama actual.

git pull: Descarga los cambios del repositorio remoto y los integra inmediatamente.

git push: Sube tus commits locales al repositorio remoto.

git remote -v: Muestra las conexiones con repositorios remotos configurados.

git diff: Muestra las diferencias exactas línea por línea entre archivos.

======= comando medio-basicos de Git Bash ===============

                    🌐 Gestión de Remotos y Sincronización
git remote add origin <url>: Establece una conexión entre tu repositorio local y un servidor remoto. origin es el nombre por defecto de esa conexión.

git remote -v: Muestra una lista de los repositorios remotos configurados y sus URLs (útil para verificar a dónde estás enviando código).

git remote set-url origin <url>: Cambia la dirección URL de un remoto ya existente (por si moviste el proyecto de carpeta en GitHub).

git fetch: Descarga todo el historial y cambios del servidor, pero no toca tu trabajo actual. Solo actualiza la información para que sepas qué hay de nuevo.

git pull: Descarga los cambios del servidor y los intenta mezclar inmediatamente con tu rama actual. Es la suma de fetch + merge.

git push origin <rama>: Sube tus commits locales al servidor remoto para que otros los vean.

                        🔀 Gestión Moderna de Ramas
git switch <nombre-rama>: Cambia de la rama actual a otra. Es más seguro y específico que el antiguo checkout.

git switch -c <nombre-rama>: Crea una rama nueva y te mueve a ella automáticamente en un solo paso.

git switch -: Un comando "saltamontes"; te regresa a la última rama en la que estuviste antes de la actual.

                        🔍 Inspección y Comparación
git diff: Muestra las diferencias exactas (líneas añadidas y eliminadas) entre los archivos modificados y su última versión guardada.

git log --oneline: Muestra el historial de commits resumido en una sola línea por cada commit, ideal para una vista rápida.

git remote show origin: Da un reporte detallado del estado del servidor remoto, qué ramas están desactualizadas y cuáles han sido borradas.

                        🧹 Limpieza y Mantenimiento
git clean -n: Hace un "simulacro" de limpieza; te dice qué archivos que no están en Git se borrarían si ejecutaras la limpieza real.

git clean -fd: Borra archivos y carpetas que no están siendo rastreados por Git (muy útil para limpiar basura después de una compilación).

git remote prune origin: Elimina de tu lista local las ramas "fantasma" que ya fueron borradas en el servidor remoto