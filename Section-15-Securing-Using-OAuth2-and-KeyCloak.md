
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

# Resumen video 138

Copiamos el Backend de springsection12 y lo renombramos a springsection15. Renombramos archivos Maven. Abrimos Intellij.

De la pagina de Spring initializer copiamos la dependencia Maven de OAuth Resource Server y la pegamos en el archivo pom.xml de nuestro proyecto.

Dentro del proyecto, abrimos el package config y borramos las clases, EazyBankProdUsernamePwdAuthenticationProvider, EazyBankUserDetailsService y  EazyBankUsernamePwdAuthenticationProvider ya que ahora la autenticación la haremos con Keycloak. 

Abrimos la clase ProjectSecurityConfig y borramos el Bean authenticationManager. Lo mismo hacemos en la clase ProjectSecurityProdConfig. También borramos el vean compromisedPasswordChecker en esta ultima clase. Borramos también el Bean de PasswordEncoder. Borramos estos Beans en el otro archivo.

Borramos también de esta clase los filters que estaban relacionados con el BasicAuthenticationFilter.class (min 4.54) salvo el de CSRFCookieFilter. Hacerlo también en la otra clase. En el package filter borramos todas las clases excepto la de CsrfCookieFilter. 

En la clase ApplicationConstants borramos todos los atributos por el momento.

Abrimos la clase UserController y borramos todo el método post de /apiLogin y también el que tiene el endpoint /register. Debe quedar solo un método que es el endpoint /user. Borramos el atributo PasswordEncoder, AuthenticationManager y el de Environment. 

En el package config creamos una nueva clase llamada KeycloakRoleConverter. Ya que ahora es el servidor de Keycloak el que genera el token, debemos tener esta clase para convertir los roles que vienen del Access token en la forma de simple granted authority ya que esa es la única manera que Spring Security entiende los roles o authorities. 

Esta clase implementara una interfaz por lo que hacemos los primeros cambios que nos ayude a implementar el método que necesitamos (min 8.50). Modificamos el método con nuestra necesidad (min 10.26) en el cual del token obtenemos el valor realm_access el cual posee varios key-value objetos y luego tomamos el listado que tiene el key "roles" para crear un nuevo SimpleGrantedAuthority y guardarlos en una lista. Se agrega el prefijo "ROLE_" ya que así es como lo identifica Spring Security.

# Resumen video 139

En la clase ProjectSecurityConfig, vamos al método defaultSecurityFilterChain y creamos un objeto JwtAuthenticationConverter, del cual hacemos el setJwtGrantedAuthoritiesConverter y pasamos como parámetro una nueva clase de nuestro KeycloakRoleConverter (min 0.52).

adicional en ese método al final, borramos las configuraciones http de formlogin y la que le siguen (min 1.46) y agregamos una de oauth2ResourceServer junto con una expresión lambda usando un token tipo jwt y copiamos la variable jwtAuthenticationConverter creada al inicio (min 3.22).

También en ese método borramos los endpoints que eliminamos en el requestMatchers (linea 66 min 3.02) y en la opción de ignoringRequestMatchers (linea 56 min 3.08). 

Vamos a la clase ProjectSecurityProdConfig y hacemos los mismos cambios. 

Luego vamos a la clase AccountController y vemos que el método recibe un id para hacer la búsqueda. Para las Apps con GUI esto tiene sentido ya que ese ID lo obtiene luego de hacer la autenticación con usuario y password, pero aca en nuestro caso no lo tiene ya que son Apps de backend quienes invocaran nuestro recurso. Por eso cambiamos el método para que en vez de id reciba el email (min 5.04). 

Para ello también inyectamos un CustomerRepository que nos ayude a buscar el objeto por el email y cuando lo obtenga traiga el id. Los cambios completos del método se ven (min 6.29).

Este cambio realizado se hace sobre los otros controllers que tienen una situación similar (BalanceController (min 7.00), CardsController (min 7.05), LoansControllers (min 7.10)). 

Vamos ahora al archivo application.properties y agregamos la propiedad para comunicarnos con Keycloak usando jwt (min 7.45). El valor que tomara lo podemos tomar ingresando a Keycloak y sobre nuestro realm. seleccionamos Realm settings y en la pestaña General veremos la opción de enpdoints, de la cual tomamos la de OpenID la cual nos mostrara varios valores. Tomamos el valor de la que dice jwks_uri. 

Esa url muestra diferentes keys con las cuales el Resource Server puede validar si un Access token es valido o no (min 9.12). Esto lo que hará es bajar todas las llaves publicas (de ahí que sea la extensión certs) para que nuestra App no tenga que estarse conectando directamente con Keycloak para validar. 

Copiamos el valor, pero también lo podemos definir como una variable de ambiente, que en caso de no encontrarse toma como default la que copiamos (min 10.44).

Copiamos la misma propiedad en el archivo application_prod.properties.
