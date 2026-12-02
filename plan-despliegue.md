# Plan de despliegue carta 1.1.0

1. Planificación
- Qué cambia: Se añade el producto "Bocadillo" a la carta en Carta.java y se actualiza la versión del proyecto en pom.xml de 1.0.0 a 1.1.0 (MINOR)[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span).
- Día y hora, y por qué: A partir de las 21:00 (al cerrar la cafetería, cuyo horario es de 7:30 a 21:00) y siempre fuera de la hora punta (8:00 a 11:00), porque apenas hay usuarios utilizando la aplicación y el corte afecta al mínimo de clientes[span_4](start_span)[span_4](end_span).
- Quién supervisa y puede arreglarlo: Álvaro Muñoz Martínez (responsable del despliegue), disponible durante la ventana de mantenimiento para comprobar que todo funciona o aplicar el rollback si surge algún fallo[span_5](start_span)[span_5](end_span).

2. Desarrollo (en qué entorno se hace el cambio):
El cambio se realiza en el entorno local de desarrollo (equipo personal con VS Code, Maven y el repositorio Git), sin editar nunca archivos directamente en el servidor de producción[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span).

3. Pruebas (qué se comprueba antes de producción):
Se ejecutan las pruebas unitarias con mvn clean package para comprobar que el código compila sin errores, que pasan todos los tests de CartaTest y que se genera correctamente el paquete target/carta.war[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span).

4. Despliegue
- Estrategia elegida y qué efecto tiene en los usuarios: Estrategia recreate; se retira la versión 1.0.0 y se despliega la 1.1.0 encima, lo que provoca un breve corte de servicio de unos segundos mientras Tomcat recarga la aplicación y reinicia la sesión en memoria[span_11](start_span)[span_11](end_span)[span_12](start_span)[span_12](end_span).
- Pasos:
  1. Ejecutar mvn clean package y verificar que termina con BUILD SUCCESS[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span).
  2. Guardar una copia del WAR en artefactos/carta-1.1.0.war y etiquetar el commit en Git como v1.1.0[span_15](start_span)[span_15](end_span).
  3. Copiar target/carta.war a C:/tomcat/webapps/carta.war para que Tomcat realice el despliegue automático (autodeploy)[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span).

5. Supervisión (qué se revisa justo después):
Revisar en la terminal de Tomcat que no aparezcan errores y que se ejecute init() con la versión 1.1.0, y entrar en http://localhost:8080/carta/productos para comprobar que se muestran todos los productos con sus precios correctos[span_18](start_span)[span_18](end_span)[span_19](start_span)[span_19](end_span).

6. Rollback
- Qué situación lo activa: Que la aplicación no arranque, devuelva errores 404/500 o muestre información incorrecta en producción (como un precio erróneo en la carta)[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span).
- Qué artefacto se restaura y cómo: Se restaura el artefacto anterior funcional artefactos/carta-1.0.0.war copiándolo sobre C:/tomcat/webapps/carta.war para que Tomcat redespliegue de inmediato la versión 1.0.0[span_22](start_span)[span_22](end_span)[span_23](start_span)[span_23](end_span)[span_24](start_span)[span_24](end_span).
