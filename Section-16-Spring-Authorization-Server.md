# Set Up Spring Authorization Server

Comenzamos creando un proyecto en Spring Boot con las siguientes características y dependencias:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/af1c62b9-edcc-424c-8c2c-43b33816ef03" />

Cargamos el proyecto en Intellij:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/5b3c0e1c-e80b-4391-bc88-6a1f92cee4bd" />

Comenzamos creando un nuevo package **config** y dentro la clase **ProjectSecurityConfig** con las anotaciones **@Configuration** y **@EnableWebSecurity**:

<img width="1561" height="466" alt="imagen" src="https://github.com/user-attachments/assets/572ee0cd-c3c1-443c-945d-6f5348b0c14c" />

Vamos a la pagina oficial de la documentación de Spring Authorization Server y le damos la opción **Getting Started**:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/da0e4d7c-b873-45a3-ad51-02566ad95dd6" />

En este caso buscamos la opción de configuración usando Beans (Defining Required Components):

<img width="1902" height="600" alt="imagen" src="https://github.com/user-attachments/assets/02a6eb4d-51dc-4c59-a7c9-58d86d70c1cd" />

Copiamos todo su contenido en la clase:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/981804bb-aa8a-499c-bd77-40b6e171ce5f" />

Importamos las clases correspondientes y para la parte de **SecurityContext** lo hacemos de la libreria **com.nimbusds.jose.proc**.

De acuerdo con el código, algunos Beans se generan en un orden dentro del método usando la anotación **@Order**. 

Vemos también que se genera un Bean **UserDetailsService** el cual se usa para tener un usuario en memoria, por ahora lo borramos ya que manejaremos los usuarios por Base de Datos:

<img width="1472" height="572" alt="imagen" src="https://github.com/user-attachments/assets/d4ff7ec4-cbb5-42d5-af05-e55c45b26cfe" />

El método **registeredClientRepository** es para crear un cliente (como hacíamos en Keycloak) pero en memoria. También se podría dejar configurado para que guarde estos clientes en Base de Datos.

El método jwkService se usa para generar los tokens del JWT. Si queremos saber mas información del resto de métodos, podemos ver el resumen al final de la documentación de Spring Authorization Server:

https://docs.spring.io/spring-authorization-server/reference/getting-started.html

<img width="1915" height="600" alt="imagen" src="https://github.com/user-attachments/assets/9e7647fd-3c26-4e70-b440-4958291e519b" />

Finalmente, modificamos el archivo application.properties borrando la propiedad que tiene y agregando las siguientes:

<img width="1918" height="550" alt="imagen" src="https://github.com/user-attachments/assets/48aaa0dd-af5e-46cd-aafd-bee475c38cf9" />

# Client Credentials

Vamos a hacer la configuración de un Cliente usando **Client Credentials**. Para ello, vamos al método registeredClientRepository y hacemos las modificaciones creando un clientId llamado **eazybankapi** el cual le damos un password aleatorio como **ClientSecret** (si se desea se puede colocar con BCrypt el password para que no sea fácil de identificar). En el método de autenticación, colocamos que sea usando una petición Http y en el tipo de autorización configuramos que sea **Client Credentials**. Definimos por medio de una expresión Lambda el tema de los **Scopes** que vienen siendo los roles que le vamos a asignar a nuestro Cliente. Por ultimo, se configura para que el Token generado tenga una duración de 10 minutos y al decirle que es **Self_Contained** le estamos diciendo que sea un token tipo **JWT** y no un tipo Opaque. Se guarda en memoria este cliente:

<img width="1642" height="521" alt="imagen" src="https://github.com/user-attachments/assets/35aa5bb4-c068-4137-a332-dbc88cf72b0a" />

Por el momento, solo iniciamos la Base de Datos que tenemos en Docker y arrancamos la Aplicación del Authorization Server:

<img width="1747" height="575" alt="imagen" src="https://github.com/user-attachments/assets/d578a2fb-1bda-489a-8a22-64194bdf3486" />

Para ver la información de los Endpoints de nuestro Authorization Server, podemos usar la url: http://localhost:9000/.well-known/openid-configuration

<img width="985" height="600" alt="imagen" src="https://github.com/user-attachments/assets/77f16138-3dd0-4747-ab90-f7780ffbd9be" />

y podemos tomar el valor de token endpoint para configurar nuestro token en Postman. Le indicamos que se va a enviar el token por el Header dada la configuracion de CLIENT_SECRET_BASIC que hicimos:

<img width="1377" height="600" alt="imagen" src="https://github.com/user-attachments/assets/2fb96a39-8944-4dfa-94a5-ffd1d4a80206" />

En el Scope, el openid esta en minúscula ya que es el valor de la variable que configuramos:

<img width="1287" height="497" alt="imagen" src="https://github.com/user-attachments/assets/1885d643-aa5d-4bcc-9feb-7934674503ce" />

Le damos Generate Token en Postman y debe crear el token:

<img width="1442" height="600" alt="imagen" src="https://github.com/user-attachments/assets/8cc2828f-e4fa-4c6e-bbee-cb654db0f294" />

Tendremos un Access_token pero veremos que no hay Refresh Token ya que no lo configuramos. Tampoco hay un Id Token ya que ese es para Usuarios Finales:

<img width="1057" height="560" alt="imagen" src="https://github.com/user-attachments/assets/8b004ea8-e8e0-47b9-8482-cfa080804408" />

Podremos ver la información del token generado:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/a2474ea4-7111-4214-8027-9832e3172d61" />

# Test Using Postman and Resource Server

Hacemos una copia del Resource Server (La App) de la section15 y la renombramos a Section16. Abrimos Intellij con los cambios realizados en Maven. 

En la pagina de endpoints del Spring Authorization Server tomamos el valor del campo **jwks_uri**:

<img width="992" height="550" alt="imagen" src="https://github.com/user-attachments/assets/56a49fe1-ff7a-49de-a4c1-b90e25b0e8c3" />

Y en el archivo **application.properties** lo pegamos en la propiedad jwt.jwk-set-uri:

<img width="1858" height="600" alt="imagen" src="https://github.com/user-attachments/assets/dadd25d2-18f8-466e-87ab-46941b3121cd" />

Vamos a la clase KeycloakRoleConverter y vamos a modificar el método convert ya que el valor **realm_access** solo aplicaba para el token de Keycloak. Si se dejara como esta, en el token no se encontraría y daría un valor null lo que retornaría una respuesta con código de respuesta 403.  

En el nuevo token los roles vienen en el valor llave denominado **scope**. Hacemos la modificacion al método para que tome este valor y lo devuelva en un ArrayList que pueda entender nuestra App:

<img width="1918" height="642" alt="imagen" src="https://github.com/user-attachments/assets/7ea4ebfb-3505-4a8d-876c-d35322b606fd" />

Ejecutamos el Resource Server (la App) y hacemos la prueba desde Postman. Obtenemos el token y validamos que podamos obtener la respuesta:

<img width="1381" height="600" alt="imagen" src="https://github.com/user-attachments/assets/9e9c22b0-38bf-4c78-a343-56f051ebc4c6" />

# OAuth2 Token Customization in Spring Authorization

Si queremos que el token que genera Spring Auth Server tenga en su Payload la llave de los roles con los valores en vez de Scope vamos y creamos un Bean en la clase ProjectSecurityConfig del proyecto Spring Authorization Server. Este Bean sera del tipo OAuth2TokenCustomer que manejara como parámetro un Token JWT. Aquí se toma el contenido del token solo si es del tipo **ACCESS_TOKEN** y le decimos que traiga el Payload a través de Claims. Luego creamos la variable roles donde guardaremos el contenido de Scope y lo añadiremos al token a generar por medio de un Put usando la llave **roles**:

<img width="1572" height="600" alt="imagen" src="https://github.com/user-attachments/assets/474fca27-45f5-4803-a8c0-9ad2b8017693" />

Iniciamos de nuevo la App del Authorization Server y generamos un nuevo token desde Postman. Si copiamos este token en una pagina para ver la información del mismo, veremos que se tiene llave **roles** en su contenido:

<img width="1762" height="600" alt="imagen" src="https://github.com/user-attachments/assets/d3157504-5e5e-4a02-8b0f-9cb97257b1e5" />

Por su parte, en el Resource Server modificamos la clase KeycloakRoleConverter para que tome el valor de roles en vez de scope para confirmar que funcione:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/909c1d7f-7318-4bf5-9354-6d214dc74a8c" />

Generamos un nuevo token y enviamos de nuevo la peticion y vemos que funcione correctamente:

<img width="1385" height="600" alt="imagen" src="https://github.com/user-attachments/assets/42a4f4f7-3a40-420f-9090-7b3eeb6d4204" />

Se ven los detalles en la consola de Postman:

<img width="1918" height="651" alt="imagen" src="https://github.com/user-attachments/assets/a41b3226-75d3-4772-be27-72b140d6fc4b" />

Y el token con detalle:

<img width="1795" height="600" alt="imagen" src="https://github.com/user-attachments/assets/1a88022e-6664-42cc-906a-804e4134a10a" />

# Clients using Auth Code & PKCE Grant Type Flows

Vamos a agregar 2 clientes mas a nuestro Authorization Server cada uno con un tipo diferente de Grant Type Flow. El primero sera usando Auth Code, añadimos el cliente en nuestro método registeredClientRepository:

<img width="1393" height="600" alt="imagen" src="https://github.com/user-attachments/assets/893863e3-0abf-4813-b248-4cb70c47dfd3" />

Aquí vemos que se le da un nombre al ClientId junto con un ClientSecret aleatorio. Esta vez el método de autenticación sera POST indicando que la respuesta vendrá en el Body del request. El tipo de Grant Type sera Authorization Code y esta vez le daremos la opción  de que envíe un Token de Refresh. Dado que no tenemos una GUI con una URL para redireccionar, usaremos la que brinda Postman:

<img width="1328" height="377" alt="imagen" src="https://github.com/user-attachments/assets/ef9bc6d1-2dbd-43fc-af49-c5ede6cf94c4" />

Finalmente, no tendremos roles ya que esto se basara en el usuario con el que se autentique por lo que el Scope estará mas orientado hacia OpenId y el Email. Se le da un tiempo de validez al token de 8 horas y el valor en false indica que el token se revoca y se genera uno nuevo, lo cual es mas seguro.

Agregamos otro cliente usando PKCE:

<img width="1395" height="600" alt="imagen" src="https://github.com/user-attachments/assets/383d0cce-fe70-4830-9a52-6799c9b7ad57" />

El cliente tendrá configuraciones similares, solo que aquí al tratarse de un PKCE no se usa un ClientSecret. En el método de autenticación se coloca **NONE** ya que no se autentica con un secreto el cual es útil en aplicaciones con SPA o móviles donde no se puede proteger con un Client Secret. Con la configuración de ClientSettings y el **requireProofKey = true** obliga al cliente a enviar un Code_Challenge en la autorización y un Code_verifier al canjear el código. El resto se conserva.

Al final se agregan los clientes creados en Memoria.

Sin embargo, los roles aquí no se manejan ya que se tendrán en los usuarios almacenados en la base de datos. Por esa razón debemos agregar las siguientes clases para que podamos comunicarnos con la base de datos desde el Authorization Server:

<img width="1431" height="600" alt="imagen" src="https://github.com/user-attachments/assets/7f6e6ea6-bf00-4698-9e93-429c9fbad7e5" />

<img width="1517" height="600" alt="imagen" src="https://github.com/user-attachments/assets/48b41071-e690-4628-ac68-b09524f98f97" />

Lo mismo hacemos con la capa de Repository:

<img width="1508" height="600" alt="imagen" src="https://github.com/user-attachments/assets/de49c0ee-bb44-4928-93f0-1257d3462125" />

Y en el paquete config las siguientes clases:

<img width="1842" height="600" alt="imagen" src="https://github.com/user-attachments/assets/04d14bd5-40b1-494b-9afb-c9a13ac736ca" />

y para la autenticación la siguiente clase:

<img width="1697" height="600" alt="imagen" src="https://github.com/user-attachments/assets/c55482b1-e3d2-4441-b269-d61b52eca68d" />

En la clase de configuración agregamos los siguientes Beans para darle mas seguridad a los passwords:

<img width="1587" height="600" alt="imagen" src="https://github.com/user-attachments/assets/4f194dde-a15d-4c7f-93ae-dc555e1ac9b2" />

Subimos la base de datos de Docker, en el proyecto de Authorization Server lo iniciamos (si falla por el Lombok al no reconocer métodos, agregar la versión de lombok usando **<version>${lombok.version}</version>**  en la parte de <annotationProcessorPaths>) y de igual manera subimos el Resource Server (nuestra App).

Abrimos Postman y vamos a configurar el request para **Authorization Code** con los endpoints que nos da el Authorization Server:

<img width="1386" height="600" alt="imagen" src="https://github.com/user-attachments/assets/86813e12-9e27-4752-8074-d1c97f395d87" />

Si le decimos que genere el token nos enviara a esta pagina de Login para ingresar con las credenciales del usuario que tenemos configurado en la BD:

<img width="1586" height="462" alt="imagen" src="https://github.com/user-attachments/assets/3e6eec5f-a694-4e29-a28f-d331b45e2f74" />

**Nota:** Usuario happy@example.com y password EazyBytes@54321

Vemos que el token se genera:

<img width="1482" height="600" alt="imagen" src="https://github.com/user-attachments/assets/c512ac2b-0af2-4c1e-8627-6930d2a86a36" />

Se ve que cuenta con Refresh Token y ID Token:

<img width="1063" height="571" alt="imagen" src="https://github.com/user-attachments/assets/9896d189-0e87-4f94-ae8b-5b9c459f6706" />

Si enviamos el request tendremos un Código de respuesta 403:

<img width="1385" height="600" alt="imagen" src="https://github.com/user-attachments/assets/d71782f2-5f04-4420-b503-14940e2e244d" />

Si analizamos el Token obtenido veremos que no estan los roles de ADMIN y USER:

<img width="1912" height="600" alt="imagen" src="https://github.com/user-attachments/assets/90baa98e-78ee-4507-a306-5832e9f430ea" />

Para solucionarlo, debemos modificar el código que genera el token preguntando por el Grant Type Flow:

<img width="1827" height="600" alt="imagen" src="https://github.com/user-attachments/assets/95157a27-0284-4dd1-94f0-a2c8d45450ea" />

En el lo que se trae es el rol de la base de datos pero le quita la palabra ROLE_ ya que así es como se guarda en la base de datos y si lo dejamos así  quedaría doble y Spring Security no lo entenderia. El context trae los roles del usuario por medio del metodo getAuthorities del Principal que seria el usario:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/a59b5dd6-857b-483b-ad03-f35554cc24af" />

Subimos de nuevo la App y generamos un nuevo token, lo revisamos de nuevo y se deben ver los roles:

<img width="1918" height="600" alt="imagen" src="https://github.com/user-attachments/assets/9a3db7a2-3a55-461f-bb8c-a05c8710019a" />

Si enviamos la petición esta vez debe funcionar sin problema:

<img width="1388" height="600" alt="imagen" src="https://github.com/user-attachments/assets/d8edb81a-cadb-4ec9-b38e-0a4bad6c866d" />

Para la prueba con el cliente PKCE, configuramos Postman de la siguiente manera sin Client Secret y dejando en blanco el Code Verifier para que lo genere automáticamente. Se añaden los otros datos como hicimos anteriormente:

<img width="1390" height="600" alt="imagen" src="https://github.com/user-attachments/assets/8b3c3ce8-6d34-4d44-880e-83b55516c72e" />

<img width="1382" height="600" alt="imagen" src="https://github.com/user-attachments/assets/f5ff1ad4-477f-4561-9b3d-d48bd6eadfe2" />

Generamos el token y enviamos la petición para ver que es exitosa:

<img width="1378" height="600" alt="imagen" src="https://github.com/user-attachments/assets/1b75376a-0851-443c-844e-2375f06bdb46" />

Cuando generamos un nuevo token la ventana de Login aparece pero como ya nos logueamos en el navegador no vuelve a pedir credenciales.

Es importante siempre enviar los Scopes que pertenezcan al Client, en caso contrario tendremos un error de Scope como se puede ver a continuación si por ejemplo agregamos el Scope Manager en cualquier Grant Type Flow:

<img width="1376" height="600" alt="imagen" src="https://github.com/user-attachments/assets/461c4101-2821-4ff0-882f-4bf8f07502fb" />

Si generamos el token tendremos este error:

<img width="1386" height="600" alt="imagen" src="https://github.com/user-attachments/assets/db12a094-5915-4c91-9dc0-5947e8695b5a" />

Si miramos la consola de Postman este sera el error:

<img width="1913" height="235" alt="imagen" src="https://github.com/user-attachments/assets/2e43e858-4c77-4665-955f-1e9c7bfcad71" />

Es importante tenerlo en cuenta.

# Refresh Token Authorization Code

Si desde Postman intentamos refrescar el token en la peticion de Authorization Code tendremos un error:

<img width="1377" height="600" alt="imagen" src="https://github.com/user-attachments/assets/bfba7ede-4b2d-4512-81f5-14782dca13ee" />

Si vamos a la consola de Intellij del Authorization Server, veremos una excepcion que dice Client Authentication failed: authentication method:

<img width="1910" height="521" alt="imagen" src="https://github.com/user-attachments/assets/e01f1db2-9533-4f91-90e2-a5b5f08b477b" />

La razon por la cual falla es que cuando Postman envia el refresh token es porque se envia una peticion en formato standard. Para arreglar eso, en el cliente del Authorization Code y el de PKCE la opcion de CLIENT_SECRET_BASIC:

<img width="1911" height="600" alt="imagen" src="https://github.com/user-attachments/assets/32de151c-6f62-483c-8de4-86b53d9f651f" />

Adicional debemos agregar la siguiente condicion para que los roles puedan ser agregados en el token nuevo a generar cuando se haga el refresh:

<img width="1546" height="600" alt="imagen" src="https://github.com/user-attachments/assets/7e8d5de5-1da1-4d21-9113-3b049b49734c" />

Guardamos cambios, volvemos a recargar la App y obtenemos de nuevo el token. Enviamos la peticion y volvemos a refrescar el token. Enviamos la peticion y debe funcionar correctamente.

En la consola de Postman veremos las peticiones realizadas, se ve que se envia el refresh token y se obtiene respuesta con código 200 y al enviar de nuevo la peticion también es respuesta exitosa:

<img width="1918" height="393" alt="imagen" src="https://github.com/user-attachments/assets/42f82ed8-9798-44c3-9546-b1beb8ed4aca" />

# Opaque Token

Vamos a la App (Resource Server) y en la clasae de ProjectSecurityConfig comentando y descomentando los 3 campos que usamos eb Keycloak para probar Opaque Token:

<img width="1918" height="400" alt="imagen" src="https://github.com/user-attachments/assets/6a7c3a0a-558c-4379-aea8-4068431daa20" />

Tambien agregamos la linea que hace uso de estos 3 campos y removemos la que veniamos trabajando:

<img width="1918" height="550" alt="imagen" src="https://github.com/user-attachments/assets/b14c28f0-6d5c-43bf-b103-989981de054c" />

En el Authorization Server agregamos creamos el cliente introspectClient basado en el ClientCredential, usando el REFERENCE en el formato de Token para indicar que es Opaque Token:

<img width="1918" height="400" alt="imagen" src="https://github.com/user-attachments/assets/bc557a94-5639-4484-b4ea-21a00a00ac5d" />

Se agrega este cliente a la memoria:

<img width="1917" height="550" alt="imagen" src="https://github.com/user-attachments/assets/2eca7e70-bdcb-4eb8-b623-a19f5cb42d3f" />

Vamos a mirar en los endpoints de Authorization Server y miramos el introspection_endpoint:

<img width="1918" height="400" alt="imagen" src="https://github.com/user-attachments/assets/33ade9fa-99f7-48f2-b9b1-9ebeb2281c9b" />

Copiamos este valor y el del client Id y Secret Client en el archivo application.properties comentando la linea que veniamos manejando del jwk-uri en el Resource Server:

<img width="1918" height="550" alt="imagen" src="https://github.com/user-attachments/assets/18a8c0e3-f18e-4ca2-a7dd-def320db16c9" />

Vamos a la clase **KeycloakOpaqueRoleConverter** y hacemos los cambios necesarios para que funcione la App:

<img width="1918" height="550" alt="imagen" src="https://github.com/user-attachments/assets/e65c6707-3f0e-427d-8152-40b95b3cebdc" />

Configuramos la peticion de Postman basado con los datos del cliente introspection y con los scope ADMIN y USER:

<img width="1391" height="550" alt="imagen" src="https://github.com/user-attachments/assets/024c07da-f26d-4d27-9b11-2e3d944df480" />

Solicitamos el token y vemos que efectivamente el token generado es diferente al formato JWT:

<img width="1482" height="550" alt="imagen" src="https://github.com/user-attachments/assets/3738d039-31c7-4a38-8c26-4d712dbb2da6" />

Si enviamos la peticion debe ser exitosa:

<img width="1918" height="550" alt="imagen" src="https://github.com/user-attachments/assets/efb50338-9e13-46cd-8d16-76426bd832d2" />

Sin embargo, tener en cuenta que este tipo de Token no es tan común y se usa para aplicaciones criticas. Se recomienda trabajar más con JWT que es lo más común.