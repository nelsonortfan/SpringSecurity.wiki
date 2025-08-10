# Servlets y Filters

Antes de comenzar a ver el flujo de Spring Security, es necesario entender que son los Servlets y los Filtros:

<img width="747" height="421" alt="imagen" src="https://github.com/user-attachments/assets/1c53d074-f878-42cf-97ca-044dd6393e06" />

En una aplicación Web, cada petición o request del usuario viaja a través del protocolo HTTP o HTTPS. En nuestra aplicación Web, Java no entiende estas peticiones y por eso existen los **Servlets**, que se encargan de transformar estas peticiones a Objetos de Java y redireccionarlos a los correspondientes Servlets para ejecutar la lógica de negocio correspondiente. Anteriormente, las aplicaciones Web tenían que ser construidas manualmente para recibir y enviar las respuestas al usuario usando los Servlets, pero con la aparición de Frameworks como **Spring Boot** o **Spring Security** ya no tenemos que preocuparnos de esto y centrarnos en la lógica de la aplicación. 

Algo importante a mencionar es que estos Servlets se encuentran ubicados en un contenedor Web que puede ser un servidor Web como Tomcat o JBoss o un Servidor de Aplicaciones. 

Por su lado, los filtros son usados para interceptar las peticiones y respuestas recibidas y enviadas al cliente (como un navegador Web por ejemplo) para verificar información antes de que el Servlet la procese. En estas validaciones puede revisar si el usuario esta autenticado o si esta autorizado a obtener el recurso o resultado solicitado. De ahí la importancia que estos existan antes de que lleguen las solicitudes a los Servlets.