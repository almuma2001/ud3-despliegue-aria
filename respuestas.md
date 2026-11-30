# Respuestas
UD3 Servidores de aplicaciones
Nombre y apellidos: Álvaro Muñoz Martínez
Grupo: 2º DAW

Nombre: Álvaro Muñoz Martínez
Repositorio: https://github.com/almuma2001/ud3-despliegue-aria

1. ¿Qué diferencia hay entre un servidor web y uno de aplicaciones? Pon un ejemplo de contenido estático y otro dinámico de tu práctica. De las tres capas, ¿cuál no tiene un servidor propio y qué consecuencia tiene al reiniciar?

Un servidor web solo envía archivos tal cual están guardados en el disco, mientras que un servidor de aplicaciones ejecuta código para generar respuestas dinámicas. En la práctica, /hola/index.html es estático y /hola/hora.jsp o /carta/productos son dinámicos porque se procesan en el servidor. De las tres capas, la de datos no tiene un servidor propio porque los pedidos y las visitas se guardan en la memoria RAM. Por eso, al reiniciar Tomcat o Node se pierden los pedidos y el contador de visitas vuelve a 1.

2. ¿Cuándo se ejecutaron init(), doGet() y destroy()? ¿Por qué el contador volvió a 1? ¿Qué relación hay entre una JSP y un servlet?

El método init() se ejecutó una vez al cargar la aplicación, doGet() cada vez que alguien entró a /carta/productos y destroy() una vez al detenerla o retirarla. El contador volvió a 1 porque al desplegar de nuevo Tomcat destruye la instancia anterior del servlet y crea otra desde cero. Respecto a la JSP, Tomcat la traduce y la compila internamente en un servlet de Java la primera vez que se solicita.

3. ¿Qué hace mvn package antes de generar el WAR? ¿Por qué no se incluye en él la API de Servlets? ¿Para qué sirve web.xml?

Antes de crear el WAR, mvn package compila el código Java, copia los archivos de recursos como app.properties y ejecuta los tests unitarios. La API de Servlets no se incluye dentro del WAR porque tiene ámbito provided, ya que el propio Tomcat la trae instalada. El archivo web.xml sirve para registrar los servlets, indicar qué URL atiende cada uno y configurar páginas de error como el 404.

4. ¿Cómo llegó el error de la 1.1.0 a producción? ¿Por qué la corrección es la 1.1.1 y no la 1.2.0? ¿Qué habría cambiado con blue-green o con canary?

El fallo de la versión 1.1.0 llegó a producción porque se cambió el precio del bocadillo sin tener un test automático que lo comprobara antes de desplegar. Se numera como 1.1.1 y no 1.2.0 porque solo corrige un fallo sin añadir funciones nuevas. Con blue-green habríamos probado la 1.1.0 en un entorno paralelo antes de pasarle los usuarios, y con canary el error solo habría afectado a unos pocos clientes al principio.

5. ¿Qué diferencia hay entre package.json y package-lock.json? ¿Qué cambió entre desarrollo y producción sin tocar el código? ¿Qué aportarían PM2 y Nginx?

El archivo package.json guarda la configuración general y los rangos de versiones compatibles, mientras que package-lock.json fija las versiones exactas para que npm ci instale siempre lo mismo. Entre desarrollo y producción solo cambiaron las variables de entorno, haciendo que producción use el puerto 4000 y oculte los errores internos al cliente. En un servidor real, PM2 reiniciaría la API automáticamente si se cae y Nginx gestionaría HTTPS, los archivos estáticos y el reparto de carga.

6. ¿Tu pipeline hace distribución o implementación continua? ¿Por qué? ¿Qué habría que añadir para pasar de una a otra?

Mi pipeline hace distribución continua porque compila el proyecto, pasa todos los tests y deja el artefacto carta.war validado y listo. Sin embargo, no llega a publicarlo solo, sino que necesita que alguien lo copie y lo despliegue manualmente en el servidor. Para pasar a implementación continua habría que añadir un paso automático al final que suba y despliegue el WAR en Tomcat cuando main pase todas las pruebas.
