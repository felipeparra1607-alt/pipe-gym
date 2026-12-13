# Pipe Gym

Web de entrenamiento basada en [openGym 1.4.6](https://github.com/DuarteSantos8/openGym)
(commit 97f0c91925106f505838e22e7cdc9ce49a323deb), creado por Duarte Santos y sus colaboradores.

La edición de Pipe Gym cambia el nombre mostrado, abre en español y deja fuera los
temas estacionales y las imágenes y vídeos de catálogo con licencia independiente.
Conserva el catálogo de ejercicios de texto, los mapas musculares y la opción de añadir
archivos propios. Consulta LICENSE, NOTICE.md y LICENSES-DEPENDENCIAS.md.

## Uso

La versión alojada funciona en el navegador, en modo invitado. Cada navegador conserva
sus propios datos. Ajustes → Datos y copias permite exportar JSON o ZIP con archivos
adjuntos, e importar la copia en otro dispositivo. GitHub aloja los archivos públicos
de la web y el código, mientras que los entrenamientos se guardan en el navegador.
La edición incluye datos ficticios de ejemplo, que se pueden borrar con Restablecer
todo en Datos y copias.

## Compilación

El archivo codigo-fuente-pipe-gym.zip contiene el código fuente correspondiente.
Usa Node 24.23.0 o una revisión LTS compatible. En frontend instala las versiones
bloqueadas con npm ci --ignore-scripts y compila con VITE_DEMO=1, VITE_GRINDLANE_GYM=1
y npm run build. Deja VITE_UMAMI_SRC y VITE_UMAMI_ID vacías. Usa rutas relativas y
publica frontend/dist en la raíz de la web. Omite el paso stage-media del proyecto
original. No se requiere configurar un servidor, un secreto ni una clave de API.

Los cambios de esta edición y el código de la web se distribuyen bajo AGPL-3.0
con las atribuciones del proyecto original.

## Cambio de dirección

La dirección de Pipe Gym es https://felipeparra1607-alt.github.io/pipe-gym/.
La ruta anterior era /grindlane-gym/. Ambas rutas pertenecen al mismo origen.
En el mismo perfil del navegador se conservan los entrenamientos y adjuntos.
Abre la nueva URL en línea una vez para preparar la caché sin conexión.
Para recuperar una copia, abre Ajustes → Datos y copias → Importar copia.

## Fase 6.1

El plan inicial es Push el viernes, Pull el sábado y Legs el domingo. La edición pública utiliza un perfil ficticio que se identifica en Inicio. Si tu navegador ya tiene datos, se conserva su historial.

Un archivo de perfil privado, importado desde Ajustes → Datos y copias → Importar copia, actualiza el plan, la altura y añade registros orientativos sin sustituir el historial propio. Este archivo se prepara por separado y nunca forma parte de la publicación.
