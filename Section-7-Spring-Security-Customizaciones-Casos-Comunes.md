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

Resumen video 52

Creamos un nuevo paquete llamado exceptionhandling y dentro una clase llamada CustomBasicAuthenticationEntryPoint el cual será llamado para las peticiones Http entre 2 Apps de Backend. Para la parte de UI de formularios se discutirá posteriormente. Hacemos que la clase creada implemente la interfaz AuthenticationEntryPoint y le damos que implemente el método commence.  Como primer punto, copiamos la lógica que se tiene en la clase BasicAuthenticationEntryPoint para el método commence, y lo modificamos colocando nuestra propia cabecera personalizada con el nombre de eazybank-error-reason como llave y el valor que tendrá será Authentication failed.  El error 401 lo mantenemos ya que es lo que queremos devolver.
Para conectar esta clase con Spring Security, vamos a la clase ProjectSecurityProdConfig y agregaremos una expresión lambda en la parte de http.httpBasic(). Usaremos la variable hbc (Http Basic Config) (minuto 4:35). Hacemos el mismo cambio en la clase  ProjectSecurityConfig.  Guardamos los cambios e iniciamos la App. 

Enviamos una petición desde Postman con Basic Auth y colocando un usuario y un password erróneo, como resultado debemos ver un error 401. Y si miramos en los Headers, veremos la key-value que hemos definido. Si queremos cambiar el body del response, podemos hacer modificaciones en el método commence de nuestra clase implementada colocando los valores que deseamos mostrar en el formato necesario para ser mostrados en el body (minu 12:25). 
Volvemos a enviar la petición en Postman con un password erróneo y veremos la respuesta personalizada.
