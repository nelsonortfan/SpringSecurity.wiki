# Servlets y Filters

Antes de comenzar a ver el flujo de Spring Security, es necesario entender que son los Servlets y los Filtros:

<img width="747" height="421" alt="imagen" src="https://github.com/user-attachments/assets/1c53d074-f878-42cf-97ca-044dd6393e06" />

En una aplicación Web, cada petición o request del usuario viaja a través del protocolo HTTP o HTTPS. En nuestra aplicación Web, Java no entiende estas peticiones y por eso existen los **Servlets**, que se encargan de transformar estas peticiones a Objetos de Java y redireccionarlos a los correspondientes Servlets para ejecutar la lógica de negocio correspondiente. Anteriormente, las aplicaciones Web tenían que ser construidas manualmente para recibir y enviar las respuestas al usuario usando los Servlets, pero con la aparición de Frameworks como **Spring Boot** o **Spring Security** ya no tenemos que preocuparnos de esto y centrarnos en la lógica de la aplicación. 

Algo importante a mencionar es que estos Servlets se encuentran ubicados en un contenedor Web que puede ser un servidor Web como Tomcat o JBoss o un Servidor de Aplicaciones. 

Por su lado, los filtros son usados para interceptar las peticiones y respuestas recibidas y enviadas al cliente (como un navegador Web por ejemplo) para verificar información antes de que el Servlet la procese. En estas validaciones puede revisar si el usuario esta autenticado o si esta autorizado a obtener el recurso o resultado solicitado. De ahí la importancia que estos existan antes de que lleguen las solicitudes a los Servlets.

# Flujo general de Spring Security

Este es el flujo interno que se usa en Spring Security:

<img width="1420" height="500" alt="imagen" src="https://github.com/user-attachments/assets/94271644-35a7-47ee-b84f-8b30a257250b" />

El primer paso consiste en que el usuario envía la petición hacia la aplicación y un filtro lo intercepta para validar ya sea en los Headers o en el Body de la petición HTTP si el usuario esta autenticado. Estos filtros pueden llegar a tener hasta 20 interceptores, dependiendo de la configuración que le asignemos. La primera vez que se envía la petición el filtro lo que hace es redireccionar la petición hacia la pagina de **login** de donde toma las credenciales y una variable boolean en **false** relacionada con si esta autenticada. De igual manera, en el elemento Authentication convierte la información de login en un Objeto de Java para validar la autenticación. 

Luego el filtro envía este Objeto de Java al componente **Authentication Manager** quien le responderá al filtro si el usuario esta autenticado o no, pero no es este elemento quien hace esa validación. Para ello, este componente llama al **Authentication Providers** que en una aplicación Web puede tener mas de uno como veremos mas adelante. El Authentication Providers no lo hace solo, primero con la ayuda del componente **UserDetailsManager** carga la información del usuario y para comparar si el password enviado es igual al almacenado ya sea en texto plano, cifrado o con Hash usa el componente **Password Encoded**. Con estos 2 elementos, el Authentication Providers devuelve una variable booleana indicando si el usuario esta autenticado o no y este se lo regresa al Authentication Manager que le informa al filtro la respuesta.

El filtro guardara la información detallada de la autenticación al igual un ID de Sesión para el cliente Web que hizo la petición dentro del elemento **Security Context**. Por esta razon, todo el proceso mencionado anteriormente solo se hace la primera vez, las próximas peticiones del cliente lo que el filtro hará es validar dentro del Security Context que el ID de Sesión sea valido. Adicional se creara una Cookie del lado del cliente denominada **JSESSIONID** con la cual no es necesario volver a enviar credenciales, ya que esto mantiene la sesión y Spring Security al conocerla deja que siga el flujo sin pedir de nuevo autenticación. 

 
