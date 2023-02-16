Cuando se desee ocupar el projecto, se debe tomar en cuenta que se utiliza Spring Cloud con git por lo que el directorio donde se encuentren los archivos de los microservicios se debe inicializar un repositorio de git y agregar los archivos:

git init #para generar el repositorio de manera local
git add . # para agregar todos los archivos al repositorio
git commit # para confirmar y agregar los archivos 

con esto el servidor de spring cloud podrá detectar los archivos del repositorio y poder servir la información cuando sea requerida, esto se configura en el archivo de application.properties
spring.cloud.config.server.git.uri=file:///C:/ruta_repositorio_archivos_con_extension_properties
