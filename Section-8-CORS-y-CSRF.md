Los ataques relacionados con CORS y CSRF se relacionan mas con las aplicaciones Web que se usan a través de un navegador.

# Contexto CORS

<img width="1501" height="600" alt="imagen" src="https://github.com/user-attachments/assets/04afa36e-1481-4e1a-82a7-2cbfbd056b04" />

La solución:

<img width="1482" height="600" alt="imagen" src="https://github.com/user-attachments/assets/a834648a-6bd0-465a-842e-20ead3220c74" />

# Setup Angular

Antes de comenzar, debemos inicializar el Front End en Angular. Bajamos la App del Front end del repo del curso (lo dejamos también en este link [APP Angular](https://github.com/nelsonortfan/SpringSecurity/tree/main/FrontAngular8/bank-app-ui)) y ejecutamos el comando `npm install`:

<img width="1918" height="700" alt="Instalacion 1" src="https://github.com/user-attachments/assets/d3cc9803-95e3-4fe9-951c-7baf0883a5f5" />

Luego, ejecutamos el comando `npm install -g @angular/cli` para que pueda inicializarse la App:

<img width="1492" height="292" alt="instalacion 2 para ng serve" src="https://github.com/user-attachments/assets/6a3aae91-52c9-459f-9fb4-f4541a076171" />

Iniciamos la App con el comando `ng serve`:

<img width="1412" height="650" alt="inicio server 3" src="https://github.com/user-attachments/assets/91c63745-7a7d-4808-aea3-10ee7133baa2" />

Se vera la siguiente App ejecutada:

<img width="1918" height="600" alt="Inicio App 4" src="https://github.com/user-attachments/assets/15090ae7-8162-42b1-ad2a-95a2b62edda1" />

# Setup Base de Datos

Para la App del Backend, necesitamos limpiar la BD y ejecutamos los Scripts SQL del siguiente link: [SQL](https://github.com/nelsonortfan/SpringSecurity/blob/main/springsecsection8/src/main/resources/sql/scripts.sql)

<img width="1918" height="600" alt="BD 5" src="https://github.com/user-attachments/assets/b8b2c051-5329-4c3e-8a17-72cf464d913c" />

# Issue CORS

Iniciamos la App del [Backend](https://github.com/nelsonortfan/SpringSecurity/tree/Section.8.0/springsecsection8) y tratamos de acceder desde Postman al endpoint de /notices:

<img width="1918" height="600" alt="Postman 7" src="https://github.com/user-attachments/assets/9679a3cf-b494-411d-959a-566d115f28e8" />

Sin embargo, si hacemos lo mismo desde la UI no tendremos respuesta. Si vemos la consola de desarrollo del navegador, vemos que se presenta el error de CORS que es la proteccion que brinda el navegador:

<img width="1918" height="600" alt="Error CORS 6" src="https://github.com/user-attachments/assets/75625a11-2306-43fc-a102-ed872a9ed94c" />

# Solución Issue CORS

Modificamos la clase de configuración de seguridad para que acepte solo la url de Angular. Lo hacemos primero en la clase de profile default:

<img width="1917" height="600" alt="clase default seguridad 8" src="https://github.com/user-attachments/assets/9366a90f-d5dd-41b1-9169-260e441d4ba8" />

Copiamos el mismo cambio del código para el profile PRD:

<img width="1918" height="600" alt="clase prod seguridad 9" src="https://github.com/user-attachments/assets/5f8c818c-eefd-4d73-9e73-14eb43bd6b5e" />

Subimos de nuevo la App, y esta vez desde la UI vemos que se ve la información y ya no hay error CORS:

<img width="1918" height="600" alt="Cors solucionado 10" src="https://github.com/user-attachments/assets/b69dd64c-806c-4ad5-be08-e731b426752f" />

Si vemos en Network y en el name notices podemos ver los datos del Header:

<img width="1918" height="600" alt="consola web cors network 11" src="https://github.com/user-attachments/assets/ea65367a-21ea-4f32-8a50-b39cc74ffc3c" />

<img width="1918" height="400" alt="consola web cors network  response header 13" src="https://github.com/user-attachments/assets/da82c20b-23ec-4ab7-bccb-b7fe859aacf1" />

de igual forma podemos ver la respuesta del Body del backend:

<img width="1918" height="600" alt="consola web cors network  response body 12" src="https://github.com/user-attachments/assets/ee0add45-e5c6-4d92-b619-d920c0cd7c0d" />

# CSRF

# Contexto CSRF

<img width="1492" height="600" alt="imagen" src="https://github.com/user-attachments/assets/e0fbda06-c6f8-4d62-8fa9-67bb6a2c9468" />

<img width="1486" height="600" alt="imagen" src="https://github.com/user-attachments/assets/a2163927-d43a-4a9a-a90b-9fd366915f18" />

Solución:

<img width="1490" height="600" alt="imagen" src="https://github.com/user-attachments/assets/f5a6b1fe-7c6b-451e-a3e0-223ae6adb37a" />

<img width="1502" height="450" alt="imagen" src="https://github.com/user-attachments/assets/b18bb56e-6f0e-4719-b0a0-6e34b28a656a" />

Clases de Spring Security a tener en cuenta:

<img width="1480" height="450" alt="imagen" src="https://github.com/user-attachments/assets/574c87ba-f147-4940-bc18-119caa70434b" />

# Inicio CSRF en nuestra App

En la clase de configuración para el perfil default, eliminar la opción de CSRF:

<img width="1918" height="600" alt="CSRF_1" src="https://github.com/user-attachments/assets/d0036338-c1a5-4b3a-872b-d03983c04392" />

Guardar los cambios, subir la App y ejecutar desde Postman la petición POST /register u se obtiene error 404: 

<img width="1771" height="450" alt="CSRF 2" src="https://github.com/user-attachments/assets/6e2c11b7-fc2f-4900-83ce-36b6d62a364c" />

<img width="1298" height="600" alt="CSRF 3" src="https://github.com/user-attachments/assets/e5163acf-ffc1-4fe5-a578-ebcbd734d306" />

Este error es por la sesión invalida así que también eliminamos esta linea en la configuración:

<img width="1483" height="600" alt="CSRF 4" src="https://github.com/user-attachments/assets/014dfafb-028a-485a-bd46-9a3dffa142bf" />

Volvemos a enviar la petición y obtendremos un error 403 con un error CSRF Token:

<img width="1322" height="600" alt="CSRF 5" src="https://github.com/user-attachments/assets/381b5846-9d76-4495-b408-c64c242c9cb9" />

Si desde la UI App intentamos enviar información desde un Form veremos el mismo error desde la consola de desarrollador. Este error es porque no se tiene un token CSRF valido para las peticiones POST que nos garantice seguridad. 

<img width="1918" height="600" alt="CSRF 6" src="https://github.com/user-attachments/assets/c42aebee-b693-4ae3-bdeb-d5b365f1b83b" />

<img width="1918" height="600" alt="CSRF 7" src="https://github.com/user-attachments/assets/a78ecd85-851c-4153-b79b-cd7d15f74733" />

Para solucionarlo, en la clase de configuración de seguridad del profile default modificamos para que genere el token CSRF con opción de Cookie de manera Lazy: 

<img width="1918" height="600" alt="CSRF 7" src="https://github.com/user-attachments/assets/90bb6937-8977-4de5-a55b-b048e19a07b2" />

Ya que la inicialización es Lazy, debemos crear un código para que se lea la cookie. Se crea un nuevo paquete llamado filter y una clase dentro llamada CsrfCookieFilter que extiende a OncePerRequestFilter:

<img width="1741" height="550" alt="CSRF_solucion_9" src="https://github.com/user-attachments/assets/137078f8-6c9b-461d-bcde-9cca487de455" />

Implementamos el método para que el token sea generado con la ayuda del filter:

<img width="1127" height="600" alt="CSRF_solucion_10" src="https://github.com/user-attachments/assets/3caece09-a3b2-4fe5-abe9-c9dd37afe95e" />

Y para que la App sepa que debe usar ese filter, lo agregamos en la clase de configuración de seguridad del profile default para que cargue ese filter después de que se haya autenticado usando el filter de BasicAuthenticationFilter:

<img width="1573" height="600" alt="CSRF_solucion_11" src="https://github.com/user-attachments/assets/133c7aee-1491-4f65-ab0c-745ef8446a75" />

En la misma clase de configuración, creamos una variable para que nos ayude con el manejo de las peticiones http con CSRF:

<img width="1473" height="600" alt="CSRF_solucion_12" src="https://github.com/user-attachments/assets/01ccb8ec-1100-4461-99a9-83fe768ca435" />

Modificamos el método anterior con esta nueva variable:

<img width="1462" height="550" alt="CSRF_solucion_13" src="https://github.com/user-attachments/assets/d772c6f0-00a9-4e43-9283-abf80d797451" />

En este momento no se esta generando ninguna cookie de JSessionID, entonces tenemos que modificar el código para que lo genere pero que no lo guarde en el contexto por temas de seguridad. Asi se genera el JsessionID y no tenemos que loguearnos en cada request:

<img width="1562" height="600" alt="CSRF_solucion_14" src="https://github.com/user-attachments/assets/8eaa2d82-101b-48d7-87f7-6fc948fc44b9" />

Subimos la App.

Desde Postman vamos a hacer una petición POST con el endpoint /user y usando Basic Auth con user happy@example.com y password EazyBytes@54321:

<img width="1325" height="400" alt="CSRF_solucion_15" src="https://github.com/user-attachments/assets/30ff9554-8ce3-4478-8c76-774ef2f2704f" />

Durante la primera vez que se hace la autenticación, el token CSRF va a ser generado. Al enviar la petición tendremos la respuesta de usuario creado pero sin el password ya que en Customer el password (pwd) lo tenemos con la propiedad de solo escritura. Para la UI la fecha no es entregada y por eso se usa en ese campo de la clase la anotación @JsonIgnore:

<img width="1320" height="550" alt="CSRF_solucion_16" src="https://github.com/user-attachments/assets/95879eb7-a64b-401c-ab73-266ab4a942ef" />

En la respuesta de la petición de postman, vamos a Cookies y debemos ver 2, JSESSIONID y XSRF-TOKEN:

<img width="1328" height="550" alt="CSRF_solucion_17" src="https://github.com/user-attachments/assets/40ca677b-7512-4c31-95f3-f78bcf5591fe" />

Vamos a enviar otra petición POST al endpoint /contact pero sin datos de Basic Auth:

<img width="1325" height="488" alt="CSRF_solucion_18" src="https://github.com/user-attachments/assets/c888c416-6368-48e1-8d71-95cc06aacdf3" />

En su lugar, en las Cookies colocamos las cookies que se han creado de la petición anterior:

<img width="1057" height="600" alt="CSRF_solucion_19" src="https://github.com/user-attachments/assets/ddb93e28-9de7-4647-8fe9-1d50f8d68bde" />

Si enviamos la petición tendremos un error 403 ya que en la cabecera de la petición no se esta enviando el token con la llave X-XSRF-TOKEN:

<img width="1327" height="550" alt="CSRF_solucion_20" src="https://github.com/user-attachments/assets/d8c9edbf-2910-47fb-8b72-0b7f798fca13" />

Para solucionarlo, en el Header de la petición agregamos la llave X-XSRF-TOKEN con el valor de la Cookie obtenida. Al enviarla veremos que la petición es exitosa:

<img width="1317" height="550" alt="CSRF_solucion_21" src="https://github.com/user-attachments/assets/6f54a551-013d-4364-aa5f-4c3b1f01bd85" />

<img width="1316" height="550" alt="CSRF_solucion_22" src="https://github.com/user-attachments/assets/fa181c61-bb07-4b79-a012-e9bc005e5d98" />
 
Ahora vamos a hacer modificaciones sobre el Front End. En el archivo login.component.ts importamos la librería para la cookie. Modificamos ese archivo para que pueda leer la cookie XSRF y la agregue a la sesión:

<img width="907" height="600" alt="Angular_csrf_23" src="https://github.com/user-attachments/assets/7d9cffb6-ee7a-43c8-8c96-9f6685ec0a2e" />

Abrimos ahora el archivo app.request.interceptor.ts y modificamos para agregar la cookie X-XSRF-TOKEN en el header:

<img width="1802" height="600" alt="Angular_csrf_24" src="https://github.com/user-attachments/assets/dba420c5-09ed-4cfb-9521-1a9590d82400" />

Abrimos el archivo logout.component.ts y comentamos la linea del XSRF-Token:

<img width="1132" height="500" alt="Angular_csrf_25b" src="https://github.com/user-attachments/assets/4a3e42e6-b609-4dc0-9d41-72706aad931e" />

Abrimos el archivo dashboard.service.ts y en el método saveMessage le agregamos la opción de que sea con credentials ya que el backend estará esperando esta data:

<img width="1723" height="600" alt="Angular_csrf_25" src="https://github.com/user-attachments/assets/1c87103b-a2d3-4f31-85e8-411cec13884e" />

Subimos la App de UI y miramos en la consola de desarrollador que en Application no hayan Cookies para http://localhost:4200 (limpiar las cookies si aplica). En el formulario de "Contact Us" agregamos información de prueba y al momento de enviarla, si vemos la ventana de Console aparece un error 403:

<img width="1918" height="600" alt="Angular_csrf_26" src="https://github.com/user-attachments/assets/3a3dd927-6c43-4c50-ab24-c46d69ec174b" />

Para solucionarlo, en la UI vamos al formulario de Login y nos autenticamos con el usuario de happy@example.com usado anteriormente en Postman:

<img width="1918" height="600" alt="Angular_csrf_27" src="https://github.com/user-attachments/assets/acdcce40-0efe-4251-bee3-93679c7d114b" />

Una vez hecho eso, veremos que en la App de UI se generan las 2 cookies:

<img width="1918" height="600" alt="Angular_csrf_28" src="https://github.com/user-attachments/assets/7b0cb93f-46c3-44a9-999d-72885a1e931a" />

Nos deslogueamos de la App y vamos nuevamente al form de Contact US teniendo en cuenta que mantenemos las cookies y esta vez al enviar la data de prueba no veremos ningún error 403 en la consola:

<img width="1917" height="600" alt="Angular_csrf_30" src="https://github.com/user-attachments/assets/80632cf3-0a35-4ad1-8e66-bde732b1a49c" />

Si vamos a la pestaña Network y en Name buscamos "contact" veremos que en los Headers aparece el valor X-Xsrf-token. Esto que acabamos de hacer puede funcionar para paginas privadas que requieren la autenticación inicial para asegurarse contra CSRF. 

# CSRF Endpoints públicos

Veremos ahora como se manejan las paginas publicas. Para ello utilizaremos 2 endpoints públicos que en la clase de configuración tienen la opción permitAll (/contact y /register). Dado que no se aplicara protección CSRF sobre estos endpoints, lo que haremos es agregarlos en la opción de ignore de csrf:

<img width="1446" height="366" alt="CSRF_31" src="https://github.com/user-attachments/assets/c6e962ae-c413-48a1-9128-36c10fd7cb67" />

En la petición de Postman, borramos Cookies que existan y también del Header la Cookie de XSRF:

<img width="1387" height="506" alt="CSRF_32" src="https://github.com/user-attachments/assets/653eda5a-8303-4282-906b-c3714caa6b26" />

Iniciamos la App y si enviamos a este endpoint directo, veremos que se tiene la respuesta de manera directa sin protección CSRF:

<img width="1331" height="600" alt="CSRF_33" src="https://github.com/user-attachments/assets/5a0b4c2a-88c8-4e73-869d-6edaf80678c7" />

Aplicamos los mismos cambios de CSRF hechos hasta el momento en la clase de configuración del profile PRD:

<img width="1845" height="650" alt="CSRF_34" src="https://github.com/user-attachments/assets/16a98eb4-0174-4b73-9c5d-1421a279e085" />

En general si nuestra aplicación no posee una UI si no solo comunicaciones Backend se puede deshabilitar CSRF. Caso contrario no se recomienda y menos para ambientes productivos ya que puede ser victima de ataques el usuario final.

La Collection usada para los tests de esta seccion se encuentran [aqui](https://github.com/nelsonortfan/SpringSecurity/blob/main/Collections/Seccion%208%20y%20Antes/Spring_Security_curso.postman_collection.json)

