En ocasiones, necesitaremos hacer configuraciones de seguridad en nuestro proyecto que serán comunes en el día a día. Veremos algunas de ellas.

## Solicitudes HTTPS

Vamos a configurar el proyecto para que acepte peticiones Https únicamente por seguridad de los usuarios. Copiamos el proyecto y lo renombramos a **section7** y en el paquete config copiamos la clase ProjectSecurityConfig y la renombramos usando la palabra **prd** agregando las anotaciones que se usaron cuando trabajamos los profiles de Spring.

En la nueva clase de **prd**, vamos al método **defaultSecurityFilterChain** y para la variable http agregamos el método **redirectToHttps()** (ver código Github). Usaremos expresiones Lambda para decirle que cada petición requiere seguridad. 

Para la clase de los ambientes bajos, debemos configurar para que acepte peticiones inseguras http. Iniciamos la App con el profile **prd** y si intentamos usar la url de un endpoint con protocolo http para el navegador o para Postman tendremos un rechazo a la conexión. Si reiniciamos con el profile **default** veremos que ahora si funciona el protocolo http. 

## Excepciones Spring Security

En Spring Security se manejan 2 tipos de excepciones basadas en Authentication y Authorization. Esto se hace con la ayuda del filtro **ExceptionTranslationFilter** que a su vez maneja estas 2 interfaces:

* **AuthenticationEntryPoint** -> Arroja error **401** cuando la autenticación falla.
* **AccessDeniedHandler** -> Arroja error **403** cuando no estamos autorizados a acceder a un recurso.

A partir de la implementación de estas 2 interfaces podemos hacer nuestras excepciones personalizadas. La implementación que se llama depende del flujo de los filters que se manejan. Si enviamos la petición  desde Postman, se llama la interfaz AuthenticationEntryPoint y la implementación que llama es **BasicAuthenticacionEntryPoint** con el método **commence**, el cual vemos que devuelve en la cabecera de la respuesta el valor **WWW-Authenticate** que se puede confirmar en la respuesta de Postman si nuestra autenticación falla. En el caso de la interfaz **AccessDeniedHandler** el método que sobrescribimos es **handler**.
