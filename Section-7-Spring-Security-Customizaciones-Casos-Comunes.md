En ocasiones, necesitaremos hacer configuraciones de seguridad en nuestro proyecto que serán comunes en el día a día. Veremos algunas de ellas.
Solicitudes HTTPS

Vamos a configurar el proyecto para que acepte peticiones Https únicamente por seguridad de los usuarios. Copiamos el proyecto y lo renombramos a **section7** y en el paquete config copiamos la clase ProjectSecurityConfig y la renombramos usando la palabra **prd** agregando las anotaciones que se usaron cuando trabajamos los profiles de Spring.

En la nueva clase de **prd**, vamos al método **defaultSecurityFilterChain** y para la variable http agregamos el método **redirectToHttps()** (ver código Github). Usaremos expresiones Lambda para decirle que cada petición requiere seguridad. 

Para la clase de los ambientes bajos, debemos configurar para que acepte peticiones inseguras http. Iniciamos la App con el profile **prd** y si intentamos usar la url de un endpoint con protocolo http para el navegador o para Postman tendremos un rechazo a la conexión. Si reiniciamos con el profile **default** veremos que ahora si funciona el protocolo http. 
