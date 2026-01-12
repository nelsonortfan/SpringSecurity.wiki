
A continuación usaremos el servidor de Keycloak como OAuth2 para que nuestra aplicacion pueda manejar la seguridad:

<img width="1512" height="600" alt="imagen" src="https://github.com/user-attachments/assets/580cc278-8313-4114-a0ec-64934e601dca" />

# Keycloak Server

Comenzamos haciendo la instalacion de Keycloak, en este caso usaremos una imagen de Docker para lo cual ejecutamos el siguiente comando:

`docker run -d -p 7080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.2.5 start-dev`

Veremos que se crea correctamente:

![Docker keycloak Inicio](https://github.com/user-attachments/assets/6b32722d-417b-4aaa-9574-852e030b9a53)

Una vez iniciado, abrimos la consola en el puerto 7080 ya que el 8080 esta siendo usado por nuestra aplicación. Nos logueamos usando el usuario y password **admin**:

<img width="1863" height="600" alt="imagen" src="https://github.com/user-attachments/assets/622ca166-8822-44d2-b90f-b6a739797e37" />

Damos click en Create Realm para crear uno para nosotros:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/213c7506-705a-4d3c-a425-7347b681f828" />

Una vez creado, veremos que estamos ubicados en ese realm:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/1de9d59a-c5dc-4447-ab38-a450d93cc9de" />

# Creacion del cliente

La idea es que vamos a usar la siguiente comunicación (**Client Credentials** ya que vamos a comunicarnos entre Backends) para que podamos conectarnos a nuestra App que sera la que tenga los recursos:

<img width="1487" height="600" alt="imagen" src="https://github.com/user-attachments/assets/25b5391f-2b4c-4ebe-9992-ec5583048995" />

En Keycloack sobre el Realm que hemos creado miramos la opción de Clients:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/7fa6aa1e-3756-4c05-a5a4-66fbe25ab2fb" />

Creamos un nuevo Client con las siguientes características:

<img width="1860" height="600" alt="imagen" src="https://github.com/user-attachments/assets/937677bc-c7b8-45b2-84d7-b2744a11fe43" />

Marcamos la opción de **Client authentication** y si miramos las diferentes opciones en el flow, veremos que la que dice **Service Accounts Roles** nos muestra que se usa para el tipo de flujo **Client Credentials** Grant que es el que necesitamos:

<img width="1851" height="600" alt="imagen" src="https://github.com/user-attachments/assets/69648d12-53c2-44ae-808d-a20b83d20640" />

Ignoramos las siguientes opciones y damos click en Save:

<img width="1851" height="600" alt="imagen" src="https://github.com/user-attachments/assets/f31e15b7-1022-4ffe-973d-2c5182d46899" />

Y veremos la confirmación de que nuestro Client fue creado:

<img width="1842" height="600" alt="imagen" src="https://github.com/user-attachments/assets/1eaa71d0-8df7-44f9-b096-87e25763e8ee" />

Si damos click en la pestaña Credentials, veremos que podemos obtener el secret de nuestro Client:

<img width="1852" height="600" alt="imagen" src="https://github.com/user-attachments/assets/eb4f21e7-912e-438b-a063-afc74505f3f2" />

# Configuración del Proyecto Spring Boot

Copiamos el Backend de springsection12 y lo renombramos a springsection15. Renombramos archivos Maven. Abrimos Intellij:

<img width="1682" height="500" alt="imagen" src="https://github.com/user-attachments/assets/4c69180c-6c87-4d03-8397-1aa3983b7d87" />

De la pagina de Spring initializer copiamos la dependencia Maven de OAuth Resource Server y la pegamos en el archivo pom.xml de nuestro proyecto:

<img width="1542" height="287" alt="imagen" src="https://github.com/user-attachments/assets/ecc6b0a6-e467-41cd-98af-c2d2663ca803" />

Dentro del proyecto, abrimos el package config y borramos las clases, EazyBankProdUsernamePwdAuthenticationProvider, EazyBankUserDetailsService y  EazyBankUsernamePwdAuthenticationProvider ya que ahora la autenticación la haremos con Keycloak:

<img width="716" height="635" alt="imagen" src="https://github.com/user-attachments/assets/3c5b14c9-b5fb-49e3-8814-f2d80fa5eaad" />

Abrimos la clase ProjectSecurityConfig y borramos el Bean authenticationManager. Lo mismo hacemos en la clase ProjectSecurityProdConfig. También borramos el vean compromisedPasswordChecker en esta ultima clase. Borramos también el Bean de PasswordEncoder. Borramos estos Beans en el otro archivo:

<img width="1736" height="518" alt="imagen" src="https://github.com/user-attachments/assets/c7659e6c-a253-4b43-a4fe-cdac02e37ecd" />

Borramos también de esta clase los filters que estaban relacionados con el BasicAuthenticationFilter.class salvo el de CSRFCookieFilter. Hacerlo también en la otra clase:

<img width="1847" height="500" alt="imagen" src="https://github.com/user-attachments/assets/2344c723-e7fc-44ba-8c87-140e3fe1e1b0" />

En el package filter borramos todas las clases excepto la de CsrfCookieFilter:

<img width="730" height="500" alt="imagen" src="https://github.com/user-attachments/assets/59ce12bd-db2f-4bc1-a181-4912880dda0c" />

En la clase ApplicationConstants borramos todos los atributos por el momento:

<img width="1241" height="500" alt="imagen" src="https://github.com/user-attachments/assets/2c898871-a0d6-427a-bc84-6688ae9179ee" />

Abrimos la clase UserController y borramos todo el método post de /apiLogin y también el que tiene el endpoint /register. Debe quedar solo un método que es el endpoint /user. Borramos el atributo PasswordEncoder, AuthenticationManager y el de Environment:

<img width="1696" height="500" alt="imagen" src="https://github.com/user-attachments/assets/bc72efaf-d282-443d-99f6-94168d384f12" />

En el package config creamos una nueva clase llamada KeycloakRoleConverter. Ya que ahora es el servidor de Keycloak el que genera el token, debemos tener esta clase para convertir los roles que vienen del Access token en la forma de Simple Granted Authority ya que esa es la única manera que Spring Security entiende los roles o authorities. 

Esta clase implementara una interfaz por lo que hacemos los primeros cambios que nos ayude a implementar el método que necesitamos:

<img width="1670" height="523" alt="imagen" src="https://github.com/user-attachments/assets/50811aef-8d7e-475d-903e-cfd28b8414e2" />

Modificamos el método con nuestra necesidad en el cual del token obtenemos el valor realm_access el cual posee varios key-value objetos y luego tomamos el listado que tiene el key **roles** para crear un nuevo SimpleGrantedAuthority y guardarlos en una lista. Se agrega el prefijo **ROLE_** ya que así es como lo identifica Spring Security:

<img width="1730" height="500" alt="imagen" src="https://github.com/user-attachments/assets/7a566661-78bc-44a5-ae1a-022c68545ec9" />

En la clase ProjectSecurityConfig, vamos al método defaultSecurityFilterChain y creamos un objeto JwtAuthenticationConverter, del cual hacemos el setJwtGrantedAuthoritiesConverter y pasamos como parámetro una nueva clase de nuestro KeycloakRoleConverter:

<img width="1835" height="392" alt="imagen" src="https://github.com/user-attachments/assets/d9f4597e-f598-49f8-9b2c-1db4ba62cba5" />

adicional en ese método al final, borramos las configuraciones http de formlogin y la que le siguen y agregamos una de oauth2ResourceServer junto con una expresión lambda usando un token tipo jwt y copiamos la variable jwtAuthenticationConverter creada al inicio:

<img width="1842" height="500" alt="imagen" src="https://github.com/user-attachments/assets/64580d68-f57d-4c62-b08c-d8e2cc876d24" />

También en ese método borramos los endpoints que eliminamos en el requestMatchers y en la opción de ignoringRequestMatchers:

<img width="1828" height="500" alt="imagen" src="https://github.com/user-attachments/assets/a627195e-44ca-47d4-ae86-3d9f50ac0693" />
 
Vamos a la clase ProjectSecurityProdConfig y hacemos los mismos cambios:

<img width="1845" height="700" alt="imagen" src="https://github.com/user-attachments/assets/912b630e-9373-4757-88fe-8a6aa1122bad" />

Luego vamos a la clase AccountController y vemos que el método recibe un id para hacer la búsqueda. Para las Apps con GUI esto tiene sentido ya que ese ID lo obtiene luego de hacer la autenticación con usuario y password, pero aca en nuestro caso no lo tiene ya que son Apps de backend quienes invocaran nuestro recurso. Por eso cambiamos el método para que en vez de id reciba el email. 

Para ello también inyectamos un CustomerRepository que nos ayude a buscar el objeto por el email y cuando lo obtenga traiga el id. Los cambios completos del método se ven:

<img width="1597" height="500" alt="imagen" src="https://github.com/user-attachments/assets/a7bd9f3c-6843-4a04-a738-e1613a41f0f9" />

Este cambio realizado se hace sobre los otros controllers que tienen una situación similar:

* BalanceController:

<img width="1526" height="500" alt="imagen" src="https://github.com/user-attachments/assets/25bb377b-10b2-47de-9d7e-53c105ffcb22" />

* CardsController:

<img width="1567" height="500" alt="imagen" src="https://github.com/user-attachments/assets/7e3af0ca-8b6f-43e8-99f5-1345c0bd8918" />

* LoansControllers:

<img width="1737" height="500" alt="imagen" src="https://github.com/user-attachments/assets/df9094ef-6809-4c83-84a4-51ea964f0f17" />

Vamos ahora al archivo application.properties y agregamos la propiedad para comunicarnos con Keycloak usando jwt. El valor que tomara lo podemos tomar ingresando a Keycloak y sobre nuestro realm. seleccionamos Realm settings y en la pestaña General veremos la opción de enpdoints, de la cual tomamos la de OpenID la cual nos mostrara varios valores:

<img width="1637" height="700" alt="imagen" src="https://github.com/user-attachments/assets/c137a2e1-e7dd-4b17-8770-5c4f06729c88" />

Tomamos el valor de la que dice jwks_uri:

<img width="1373" height="500" alt="imagen" src="https://github.com/user-attachments/assets/76d6718e-9916-4cc7-af99-752eb2544651" />
 
Esa url muestra diferentes keys con las cuales el Resource Server puede validar si un Access token es valido o no. Esto lo que hará es bajar todas las llaves publicas (de ahí que sea la extensión certs) para que nuestra App no tenga que estarse conectando directamente con Keycloak para validar:

<img width="1918" height="917" alt="imagen" src="https://github.com/user-attachments/assets/1ba4a317-d584-4c50-b1ee-02696ba8c051" />
 
Copiamos el valor, pero también lo podemos definir como una variable de ambiente, que en caso de no encontrarse toma como default la que copiamos:

<img width="1492" height="500" alt="imagen" src="https://github.com/user-attachments/assets/7639e881-1205-4705-a3c0-e23c01e3eed4" />

Copiamos la misma propiedad en el archivo application_prod.properties:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/cdfe158c-1576-405b-89de-215bf3c42695" />

# Test Client Credentials Using Postman

Usaremos Postman como third Application. 

Ya que no usaremos el id, debemos corregir algunas urls de los endpoints en Postman. Para el endpoint GET de myAccount usaremos el email por lo que usaremos la url /myAccount?email=happy@example.com luego en la pestaña Authorization usaremos la opción OAuth 2.0. En la opción de Token Name le damos un nombre, en nuestro caso diremos que se llama AccessToken. En el Grant Type asegurarnos que sea Client Credentials. 

De la pagina que vimos con anterioridad de donde sacamos jwks_uri ahora sacaremos el valor de la llave token_endpoint y lo copiamos en Postman en la opción Access Token URL sin las comillas:

<img width="1597" height="418" alt="imagen" src="https://github.com/user-attachments/assets/8e054b6e-da25-4176-bbe6-7a895e4ccf7b" />

En keycloak creamos el client eazybankapi luego usaremos ese valor para para el parámetro Client ID. De keycloak para este Client copiamos el Client Secret y lo ponemos en Postman:

<img width="1902" height="650" alt="imagen" src="https://github.com/user-attachments/assets/6dccf508-c483-44e3-9e89-5a1f6d3c668d" />

Para los valores de Scope agregamos openid y email. Para la opción  de Client Authentication  seleccionamos la opción de Send client credentials in body:

<img width="1315" height="500" alt="imagen" src="https://github.com/user-attachments/assets/f5126113-e5d9-4385-a3e7-722d5ed203c5" />
 
Bajamos y le damos click en la opción de Get New Access Token. Obtenemos el Access Token y le decimos que use ese token el cual será cargado en la parte de Current Token:

<img width="1448" height="500" alt="imagen" src="https://github.com/user-attachments/assets/793e0340-259a-4892-9af0-96c5c8858b47" />

Veremos en esa parte que el token y el Use Token Type será Access Token y que el Header Prefix es Bearer. Veremos la fecha de expiración del token.

<img width="1313" height="500" alt="imagen" src="https://github.com/user-attachments/assets/4121c129-9c9a-4578-9a21-cfcffa932315" />

Si enviamos ahora la petición obtendremos un error 403 y la razón es que en nuestra clase de configuración tenemos que el acceso a ese endpoint esta basado en el rol:

<img width="1312" height="500" alt="imagen" src="https://github.com/user-attachments/assets/19ea38cd-7eec-4ff9-a2b3-ba0bd13b3915" />

Para solucionarlo, vamos a Keycloak y en la pestaña de Realm Roles creamos el rol USER. Luego creemos otro rol ADMIN:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/771ecef8-4364-48a2-8782-0482ba4acab9" />

Luego vamos a los clients y seleccionamos nuestro client eazybankapi sobre la pestaña Service account roles asignamos los roles creados. Se escoge esta opción y no la pestaña Roles por el tipo de configuración elegida de Client Credentials:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/fb75544d-307f-477a-8d11-240f994951da" />

<img width="1370" height="500" alt="imagen" src="https://github.com/user-attachments/assets/4cda9e6a-9110-454b-83a8-3efd338f2c57" />

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/ef37a7c8-fc64-451b-bc78-77e6c330377d" />

Dado que hemos asignado roles, debemos obtener un nuevo token ya que el anterior no tenia esos roles. Con el token obtenido podemos ver que se debe ver los roles creados:

<img width="1918" height="700" alt="imagen" src="https://github.com/user-attachments/assets/824dd129-2ad3-4b22-8e32-c6fb51faa6c5" />

Enviamos de nuevo la petición desde Postman y ya se debe ver la respuesta exitosa:

<img width="1323" height="500" alt="imagen" src="https://github.com/user-attachments/assets/f9060c37-f2c7-4c41-8592-7d6aade8358c" />
 
Podemos ver tambien el resultado en la consola de nuestra App:

<img width="1767" height="500" alt="imagen" src="https://github.com/user-attachments/assets/985d599b-6acd-4711-8c75-c962fe10fe53" />

# Opaque Tokens

Cuando usamos los Token JWT vemos que al iniciar el Resource Server descarga los certificados de Keycloak para no tener que validar en cada petición que recibe si el token es valido o no. Incluso si el servidor de Keycloak se cae, el Resource Server puede seguir manejando las peticiones ya que tiene los certificados ya descargados. En aplicaciones criticas donde se requiere que cada petición se valide, lo mejor es trabajar **Opaque Tokens**.

Para ello, creamos una nueva clase llamada **KeycloakOpaqueRoleConverter** en el paquete config y que implemente la interfaz OpaqueTokenAuthenticationConverter:

<img width="1840" height="400" alt="imagen" src="https://github.com/user-attachments/assets/4ab8ec85-6b40-4650-abae-50741880215a" />

Modificamos el método para que el token que se reciba se tomen los parámetros, se construyan los roles y se retorne un UsernamePasswordAuthenticationToken:

<img width="1842" height="500" alt="imagen" src="https://github.com/user-attachments/assets/83e80fed-ae85-439f-ac9a-b272a647dcc1" />

Vamos al archivo application.properties y comentamos la propiedad que definimos para oauth2 y agregamos otras 3 que seran usadas para manejar los Opaque Tokens:

<img width="1745" height="500" alt="imagen" src="https://github.com/user-attachments/assets/aca64426-ff71-4cb9-b331-1b03b6c55b7f" />

Los valores de estos 3 valores dependeran de una llave que tiene Keycloak llamada introspection_endpoint y lo colocaremos en el valor **spring.security.oauth2.resourceserver.opaque.introspection-uri**:

<img width="1375" height="410" alt="imagen" src="https://github.com/user-attachments/assets/a4ec5dbe-9768-4ac1-86b2-98ced42febf1" />

Ahora creamos un nuevo cliente para esta configuración con estas caracteristicas:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/f1d1f142-ede5-4647-ae69-60116e3de723" />

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/2a96dd46-a5c2-43a3-8af7-9a25cb48efb1" />

Obtenemos el Client Secret del cliente:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/c7342435-7944-4ef9-b5b8-31df7f09d28d" />

Actualizamos los valores en las propiedades:

<img width="1830" height="500" alt="imagen" src="https://github.com/user-attachments/assets/248dce3d-8621-42df-9bb1-2ad18b3df9ee" />

Ahora vamos a la clase ProjectSecurityConfig y agregamos los siguientes 3 campos cuyos valores se tomaran de los que añadimos en el archivo application.properties:

<img width="1840" height="400" alt="imagen" src="https://github.com/user-attachments/assets/a56625b9-fa38-446b-9437-a1e6db0b6247" />

Vamos al método **defaultSecurityFilterChain** y comentamos la linea que usamos para conectarnos al OAuth2ResourceServer:

<img width="1850" height="500" alt="imagen" src="https://github.com/user-attachments/assets/dca289eb-907e-4188-bfe0-e618b484d747" />

Y en su lugar agregaremos la siguiente linea que usara los campos que añadimos para poder manejar los Opaque Tokens:

<img width="1611" height="600" alt="imagen" src="https://github.com/user-attachments/assets/6a6645b6-03b5-4ef0-8540-88194b50050f" />

Iniciamos la App en modo Debug:

<img width="1786" height="500" alt="imagen" src="https://github.com/user-attachments/assets/593e6e90-5ae1-4e96-bb78-db447ceaa36d" />

Abrimos Postman y enviamos la misma petición que hicimos con el JWT token obteniendo un nuevo token y vemos que la respuesta es correcta:

<img width="1326" height="500" alt="imagen" src="https://github.com/user-attachments/assets/66506ade-fff5-43af-b1aa-a1d3725d275d" />

Apagamos el server de Keycloak:

<img width="1918" height="450" alt="imagen" src="https://github.com/user-attachments/assets/67a17e0e-88dc-4d5f-b192-6b60d81fc5f3" />

Si volvemos a enviar la petición, fallara ya que cada request es validado directo con Keycloak:

<img width="1317" height="600" alt="imagen" src="https://github.com/user-attachments/assets/74fbf524-6cb4-4e89-87c1-00fddf319146" />

Vemos que en la consola de la App, veremos que existe error al conectarnos hacia Keycloak:

<img width="1786" height="500" alt="imagen" src="https://github.com/user-attachments/assets/3b17fbd1-7e92-4fc6-bd06-3fcc1dc7b9df" />

Para las siguientes configuraciones, devolveremos los cambios a Tokens con JWT ya que es lo más comun que se trabaja en las organizaciones. 

# Authorization Code Grant Type

Vamos a manejar ahora Authorization Code Grant Type Flow.

En Keycloak comenzamos creando un nuevo cliente llamado eazybankclient y en la descripción colocamos "Client to see the demo of Auth Code Grant type Flow":

<img width="1913" height="600" alt="imagen" src="https://github.com/user-attachments/assets/78d57707-e8d0-4f6c-ac58-df060134aa88" />

Habilitamos la opción de Client Authentication y en el Flow colocamos solo Standard Flow:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/5670011d-276a-4e21-916f-eeb2a0ee35f5" />

En la opción de Valid redirect Url colocamos el valor de * que significa que esta bien cualquier url donde el auth server va a redireccionar al usuario final después de que la autenticación es completa, pero en la vida real se debe colocar la url de la App a donde se quiere enviar al usuario. Por ahora estará bien asi ya que usaremos el cliente de Postman:

<img width="1912" height="600" alt="imagen" src="https://github.com/user-attachments/assets/d4f20a93-e9d6-4db4-9d8e-4bee85e5cbe5" />

Guardamos el cliente creado y vamos a mirar en Credentials para ver el Client Secret. 

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/4de1c58c-5518-4546-97d5-cd157cfd51ec" />

En este tipo de flujo, necesitamos tener una cuenta de un cliente, por eso en Keycloak creamos un User sobre nuestro Realm en la opción de Users Crearemos un nuevo User de manera manual, en username colocaremos el valor **happy@example.com**, con el mismo valor de email. En First name colocamos Happy y Last Name dejamos Example. Habilitamos la opción de email verified y le damos créate:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/2f13c95d-26de-4379-b4bc-bcb2cac8dd82" />

Una vez creado, click en la pestaña Credentials y le damos la opción de Set Password. Pero antes, en keycloak vamos a la opción de Authenticaion y luego la opción Policies y sobre la pestaña de Password Policy click en la opción de la longitud del password y le dejamos el valor de 8. Agregamos otra política para el password llamada Not Username. Otra policie agregada es Uppercase characters y le dejamos el valor de 1. hacemos lo mismo con lowercase, con special characters y con digits:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/344dab70-30d7-40d8-83c5-2ea3110c1426" />

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/4ba24b06-a224-4858-9731-c210176a3f1f" />

Con esto guardamos las policies y ahora si volvemos a la opción de Set Password y todo esto se hizo para que el password que vayamos a definir cumpla con estos requisitos y nos brinde seguridad. Definimos el password **EazyBytes@12345** para que cumpla con los criterios y colocamos el valor de temporary en off. Damos click en guardar:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/53fa961c-dfd5-43b6-b8cf-b978213fdb81" />

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/d2f211f3-cd8a-4be7-9e87-b0aa7399a8d4" />

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/085834e1-b9a7-4b04-af6a-de1944c19fe3" />

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/dee1c0e5-3f92-45c6-9c0a-dfe3b57c4c03" />

Para probarlo desde Postman, podemos tomar la misma de petición de prueba que hemos venido trabajando sin inconveniente, solo que en la parte de Configure New Token en la parte de Grant Type elegimos la opción **Authorization Code**. En la parte de Callback Url seleccionar la parte de **Authorize using browser**. En el valor de Auth Url colocamos el valor de la url de la pagina de endpoints de Keycloak la que tiene el campo **authorization_endpoint**. De la misma pagina tomamos el valor del campo **token_endpoint** para colocarlo en el campo Access Token Url:

<img width="1322" height="467" alt="imagen" src="https://github.com/user-attachments/assets/eeb80f35-b6c5-4f61-8a19-97e9193e5779" />

En el Client ID colocamos el valor del cliente creado que es eazybankclient al igual que su Client Secret. El resto lo dejamos igual, en State se deja un valor random de tipo UUID:

<img width="1390" height="500" alt="imagen" src="https://github.com/user-attachments/assets/64105c8f-6802-407f-9ca1-bc5298afe394" />

<img width="1383" height="500" alt="imagen" src="https://github.com/user-attachments/assets/064cea81-cfeb-465f-8af3-ca38a009514a" />

Cerramos todos los navegadores que tengamos abiertos y desde Postman le decimos que nos genere un nuevo token. Esto abrirá un web browser donde nos logueamos con el User y Password creado hacia el Realm name que hemos creado:

<img width="921" height="500" alt="imagen" src="https://github.com/user-attachments/assets/a48588e5-6a87-4cab-93fe-92ee8b444314" />

<img width="921" height="435" alt="imagen" src="https://github.com/user-attachments/assets/dc26ccc3-a889-4140-87bd-bbd604770daf" />

<img width="1382" height="500" alt="imagen" src="https://github.com/user-attachments/assets/b1a9f3c2-7aad-466a-854a-7fc3f8dd688a" />

<img width="1918" height="300" alt="imagen" src="https://github.com/user-attachments/assets/a91bf74f-76d4-4d60-b54b-250c8eba9d0d" />

Una vez autenticado nos devolverá a Postman diciendo que fue exitoso y tendremos el token. Usamos el token y enviamos la petición teniendo como respuesta un Code Response 403:

<img width="1517" height="500" alt="imagen" src="https://github.com/user-attachments/assets/ccef3fc7-8da8-4472-a672-f80229350935" />

<img width="1380" height="500" alt="imagen" src="https://github.com/user-attachments/assets/8ae052ab-ce1e-4bdd-a18b-8a43a466a47d" />

La razón por la que falla es porque nuestro usuario creado no tiene roles, entonces debemos proceder a crearlo. Pero antes, en la consola de Postman podemos ver las peticiones realizadas y con mas detalle la información obtenida:

<img width="921" height="489" alt="imagen" src="https://github.com/user-attachments/assets/aa2c0e52-7a33-4939-8faf-402ff61bf869" />

Vamos a keycloak con el usuario admin y sobre nuestro User creado vamos a la pestaña Role mapping y le decimos que asigne un rol filtando por Real roles. Seleccionamos los roles ADMIN y USER. Obtenemos un nuevo token en Postman, sin necesidad de cerrar los browser ya que ya nos habíamos logueado, y una vez tengamos el token enviamos la petición y debe ser exitosa:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/7e2b5aed-23f7-4cb6-be8d-f883669db3e4" />

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/399cb47e-9276-4ddb-9766-b117d4a6669c" />

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/d363f11c-9a8e-4b32-ad66-351cb6aa6f92" />

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/6d4416c2-dca4-4370-8cfb-e4185e982b98" />

<img width="1378" height="500" alt="imagen" src="https://github.com/user-attachments/assets/386155f4-9855-498f-8edd-da0e89ef106c" />

En este momento la duración de los tokens es de 5 minutos pero si queremos ampliarlo vamos a Realm Settings de Keycloak y en la opción Tokens miramos el campo Access Token Lifespan podemos cambiar el tiempo. Por ahora no haremos cambios. En caso de que el token expire, en Postman donde esta el token sale un botón que dice refresh que actualiza el token sin tener que hacer todo el proceso de nuevo. Podemos hacer la prueba en Postman, borramos todo lo de la consola de Postman y enviamos el refresh cuando el token haya vencido y si vemos de nuevo la consola solo veremos una petición Post donde al verla con detalle se envía de información un token de refresh. 

<img width="1373" height="500" alt="imagen" src="https://github.com/user-attachments/assets/d2487a06-0ca9-4944-afbc-9403ff8afe80" />

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/a36e7dc3-9a1e-4e45-bb09-a5a9733afebb" />

# Flujo PKCE

Para este tipo de configuración, en Keycloak creamos un nuevo cliente llamado eazypublicclient con la descripción de Client to show the demo of PKCE grant type Flow:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/57827046-ffdb-4f7f-a8bd-8ba70d33b20f" />

En el client authentication debe estar deshabilitado y el único flujo seleccionado es Standard Flow:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/680411b9-ac02-4b26-a09c-8f94478d13b9" />

En Valid redirect URl dejamos de nuevo el valor * y damos la opción de guardar:

<img width="1913" height="600" alt="imagen" src="https://github.com/user-attachments/assets/7ea7809f-58bb-4069-91ea-f2bb41b36834" />

Ya que deshabilitamos la authentication, no veremos la pestaña credentials en nuestro cliente:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/af873517-4004-434d-be82-b21e56e8bd85" />

Seleccionamos la pestaña advanced del cliente y buscamos el campo Proof Key for Code Exchange Code Challenge Method y seleccionamos el valor S256. Guardamos los cambios:

<img width="1916" height="600" alt="imagen" src="https://github.com/user-attachments/assets/84c5d126-878e-4be6-8d23-6ea31b6474d2" />

Vamos a Postman y sobre la petición, en la parte del token elegimos en Grant Type la opción Authorization Code (With PKCE). En la opción Code Challenge Method elegir SHA-256. En Client ID dejamos el valor eazypublicclient y en Client Secret removemos cualquier valor de ese campo:

<img width="1382" height="500" alt="imagen" src="https://github.com/user-attachments/assets/e3efd8c3-2654-438b-80e7-e4b3ddf39917" />

Le damos Generate Token y nos logueamos con el User creado anteriormente:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/525ac90b-b84f-43e3-8e3f-692f633bc636" />

Usamos el token generado y enviamos la petición y debe ser Code Response 200:

<img width="1378" height="600" alt="imagen" src="https://github.com/user-attachments/assets/95b034e1-8d82-4c66-b5b4-a9ff92a797c9" />

Vamos a la consola de Postman y veremos detalle de la petición:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/2c1d1d77-71b0-4886-a994-623d63688c2a" />

Si quisiéramos usar PKCE con Code Grant Type lo que hacemos es que en el flujo habilitamos la authentication y en Postman copiamos el Client Secret de las Credentials. 

Siempre que obtenemos el token, veremos 3 tokesn: Access_token, refresh_token y id_token. Si no queremos tener este ultimo quitamos del Scope la opción openid. Si no queremos el refresh_token lo podemos configurar en Keycloak para que no lo genere pero en la practica este es necesario por las Apps de las organizaciones:

<img width="1911" height="600" alt="imagen" src="https://github.com/user-attachments/assets/01e28f6e-754c-47b2-90eb-e8fcb39afede" />

# PKCE Authorization Grant Code con UI

En la pagina de Angular no se podrá guardar un Secret Client por ende usaremos PKCE. Para hacerlo, no lo haremos desde ceros, usaremos una de los paquetes que ofrece Angular para integrarnos con Keycloak. 

Empezamos con una copia de nuestra UI de Angular y en el archivo package.json agregamos las dependencias:

"keycloak-angular": "^14.4.0"

"keycloak-js": "^24.0.5"

<img width="1101" height="600" alt="imagen" src="https://github.com/user-attachments/assets/17bd0836-bbfa-42fd-b11d-59dc3cf9e59d" />

Luego abrimos el archivo angular.json y agregamos las líneas 17 y 18 en allowedCommonJsDependencies:

"base64-js",
"js-sha256"

<img width="1220" height="600" alt="imagen" src="https://github.com/user-attachments/assets/ed01743f-b7e1-479d-8900-5b336130bdd3" />

Abrimos el archivo app.module.ts e importamos la libreria de keycloak:

import { KeycloakAngularModule, KeycloakService } from 'keycloak-angular';

<img width="1512" height="500" alt="imagen" src="https://github.com/user-attachments/assets/734f38f3-6e7d-499b-a875-66dbf28d97cf" />

y luego agregamos la funcion initializeKeycloak. Tener en cuenta que nuestro puerto es 7080 para conectarnos a Keycloak:

<img width="1292" height="500" alt="imagen" src="https://github.com/user-attachments/assets/3027f37c-f677-4b4a-9be3-ddc94be04a8d" />

En keycloak abrimos nuestro cliente eazypublicclient y en settings en la direccion de redireccion de URIs quitamos el * y ponemos http://localhost:4200/dashboard que es la url de nuestra App de Angular:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/9f211363-284a-4453-93ab-d2c3caaa107a" />

Volvemos al archivo app.module.ts y en la opcion de providers agregamos el APP_INITIALIZER junto a las demas lineas que referencian Keycloak. Tambien incluir el import de Keycloak:

<img width="1055" height="600" alt="imagen" src="https://github.com/user-attachments/assets/a42e2e53-d44a-481a-8938-cb23c65b4eb7" />

Abrimos ahora el archivo header.component.html y vemos que para login y logout tenemos unas funciones:

<img width="1788" height="500" alt="imagen" src="https://github.com/user-attachments/assets/c28daf37-3df9-46eb-8e5e-05ae07c63c50" />

Estas funciomnes estan definidas en el archivo header.component.ts. En ese archivo importamos las siguientes librerias:

import { KeycloakService } from 'keycloak-angular';
import { keycloakProfile } from 'keycloak-js';

vamos y agregamos los metodos login() y logout() que nos ayudaran a redireccionar hacia keycloak y la pagina home.

En ese mismo archivo debemos ver la variable de userProfile relacionada con Keycloak y también el constructor. Modificamos también el método ngOnInit() el cual valida si el usuario ya esta logueado y si es asi cargue el profile de Keycloak. Al final el archivo lucira asi:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/dbf5c033-e90f-481c-8ee1-ab714eb15388" />

En keycloak volvemos de nuevo al settings de nuestro cliente y en la opción Valid post logout redirect URIs colocamos el valor de http://localhost:4200/home:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/cc2ce9b0-2356-424f-a6be-7b08df78a94e" />

En nuestra aplicación de Angular borramos el interceptor que veníamos trabajando ya que Keycloak tiene el propio suyo para hacer todas estas configuraciones. 

Abrimos el archivo app-routing.module.ts y vemos que en todos los paths se agrega la opción de AuthKeyClockGuard el cual será una clase que esta en la clase auth.route.ts:

<img width="1528" height="600" alt="imagen" src="https://github.com/user-attachments/assets/1476f3d9-1f13-4f28-9c74-a4880cee5224" />

Aquí veremos una validación si la autenticación fue completa o no (this.authenticated linea 29), la cual a su vez usa viene de la clase keycloak-auth-guard.d.ts que viene de la librería de Keycloak. En caso de que este autenticado cargaremos el profile:

<img width="1523" height="600" alt="imagen" src="https://github.com/user-attachments/assets/7a612f51-5826-47ae-8823-9753128f532a" />

Veremos tambien que en el archivo auth.route.ts se cargan los roles en la variable requiredRoles. En el archivo app-routing.module.ts vemos que en algunos casos, el AuthKeyClockGuard viene con data que posee roles como USER y/o ADMIN. Estos roles son los mismos que se definieron en los permisos del backend en Spring Boot para las urls:

<img width="1481" height="532" alt="imagen" src="https://github.com/user-attachments/assets/504885cc-2ddc-4143-9550-d0acfb63fa0b" />

En caso de que los roles se requieran o no, se agrega la logica correspondiente en el archivo auth.route.ts

Abrimos el archivo dashboard.service.ts y en los paths cambiamos el parametro a enviar por el de ?email al igual que el campo a enviar que sera el string email:

<img width="1795" height="600" alt="imagen" src="https://github.com/user-attachments/assets/216baa1c-29dc-4774-8113-203769e1236c" />

Lo mismo abrimos el archivo account.component.ts y en el metodo ngOnInit() cambiamos para que busque por el email. Estos cambios tamnbien tienen que hacerse en loans, balance, cards componentes:

<img width="1225" height="600" alt="imagen" src="https://github.com/user-attachments/assets/9adbf820-3e70-49d6-ae08-3c29b57d9579" />

<img width="1243" height="600" alt="imagen" src="https://github.com/user-attachments/assets/d0201c23-b311-466a-a06e-c718a8b38df5" />

<img width="1275" height="600" alt="imagen" src="https://github.com/user-attachments/assets/ac5aee65-7d7a-4135-82d6-a96374d7fc3a" />

<img width="1375" height="600" alt="imagen" src="https://github.com/user-attachments/assets/dab5813c-1955-4bff-bf00-8e7bef424b61" />

Abrimos la terminal cmd y parados sobre el proyecto ejecutamos el comando:

npm install

<img width="1482" height="500" alt="imagen" src="https://github.com/user-attachments/assets/8f15bd74-681c-449e-94c6-15bc46488b41" />

Una vez todo este completado, ejecutar el comando ng serve para ver que todo funcione OK (tener ya el backend ejecutandose y keycloak):

<img width="1480" height="500" alt="imagen" src="https://github.com/user-attachments/assets/5d9117d2-cd64-4ce5-bbb9-44088b0ca6cd" />

# Test Angular con PKCE Authorization Grant Code

Vamos a la url http://localhost:4200/home y si seleccionamos la opción de Notices debería funcionar sin problema (en nuestro caso no tenemos data asi que es normal que no traiga nada):

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/29bb11cd-ad6e-49fa-9e48-546683937bb8" />

Luego le damos click en login y nos debe enviar a la pagina de Keycloak y nos autenticamos con el usuario happy@example.com y abrimos la consola de desarrollador del navegador. Veremos que existe un error de crossOrigin ya que intenta conectarse con un backend de Keycloak:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/404bc8bf-74a1-4378-a0cb-ac86afa22fda" />

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/f60a3c42-8438-45dc-b617-dd060bd8df45" />

Para resolver este problema, vamos al cliente en keycloak eazypublicclient y en los settings buscamos el campo web origins donde pondremos el valor * y guardamos:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/c5bab5d4-3a57-4ef2-97b3-a9fc6bf47045" />

Volvemos al navegador, refrescamos la pagina y ahora si debemos ver la pagina cargada:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/7deb9407-33db-404c-b464-33061ceac197" />

Si vemos los servicios Cards, Loans y Balance deben cargar la data y si vemos la de Account veremos la información con Name y Email traídos de Keycloak (celular vacio ya que no lo agregamos en el User):

<img width="1915" height="600" alt="imagen" src="https://github.com/user-attachments/assets/c8c48b31-351c-451e-b0df-296c17f0c6f7" />

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/d3d3e479-c762-4926-b371-86b4fb14d451" />

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/ed6ea016-ae6a-4078-85f9-599780134584" />

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/4aa8f7f2-5043-4833-8fce-5d7222da3899" />

Luego damos click en logout y veremos que nos envia a la pagina home. Si le cambiamos la url para ir al dashboard nos pedirá credenciales.

Antes de ingresar de nuevo, podemos ir a keycloak y al User quitarle los roles:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/38260e80-2f51-4453-910d-e71d45ada4d7" />

Ingresamos de nuevo a la pagina de Angular con las credenciales y los servicios Balance y Card no se moverán al hacer click, el de Loans mostrara la pagina con datos vacíos ya que a nivel de UI pasa pero a nivel de Backend el usuario no tiene rol para ver la información: 

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/151cbdc9-252a-4601-aeab-bb356d5e9c9a" />

Devolvemos de nuevo los roles al usuario.

Vamos ahora a probar el refresh token pero antes en Keycloak le bajamos al spantime del token a 1 minuto:

<img width="1917" height="600" alt="imagen" src="https://github.com/user-attachments/assets/6007218b-d074-41f2-995e-0164988839d5" />

Nos logueamos en la App de Angular con el usuario, vemos los diferentes endpoints y esperamos por mas de 1 minuto. Abrimos la consola de desarrollador en la parte de Network y si volvemos a seleccionar un endpoint como Loans veremos que funciona, pero si miramos en Network en el Name token, al ver el payload vemos que automáticamente ha enviado el refresh token y en response veremos el nuevo token con la nueva fecha de expiración. Sin embargo, es importante señalar que para aplicaciones criticas el refresh token no es algo recomendado, en los otros casos no hay problema en usarlo.
 
<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/76c33b6c-ed11-45e1-a9c9-32921e4ce5ca" />


