# Tokens

En general existen 2 formatos de Tokens:

* **Opaque Token:** Son cadenas aleatorias sin significado. Usado para referenciar información de autenticación guardada en el lado del servidor. Requiere una llamada al servidor de autorizacion para validar y obtener la información del usuario.
* **JSON Web Token (JWT):** Son Tokens auto contenidos que consiste de 3 capas: Un Header, Un Payload y una Signature codificada en una url base 64. Codifica la información del usuario y sus roles dentro del token. Son Stateless lo que los hace rápido de validar y útiles en sistemas distribuidos sin hacer llamadas frecuentes a los servidores.

En general el cliente envia el token en una cadena de consulta o en el Header Authorization. El server valida el token y si es valido retorna el recurso al cliente:

<img width="1495" height="487" alt="imagen" src="https://github.com/user-attachments/assets/db9f3582-ee27-4608-8406-40fb005a418f" />

Estas son algunas de las ventajas del uso de Tokens:

<img width="1446" height="737" alt="imagen" src="https://github.com/user-attachments/assets/1a214978-d6c4-4f09-b3e7-206d5df1fd1c" />

JWT son tokens que usan el formato JSON utiles para peticiones Web. Puede ser usado en escenarios de Autenticación/Autorización con la informacion necesaria del usuario que se quiera compartir (salvo el Password, ese nunca va). Cada parte del token JWT es separada por un punto "**.**" y de esas partes solo el Header y el Payload son obligatorios:

<img width="1368" height="327" alt="imagen" src="https://github.com/user-attachments/assets/951abd86-3f79-4dae-b115-c91f5f577bce" />

Ambas partes obligatorias van codificias en Base64 como se puede apreciar:

<img width="1373" height="702" alt="imagen" src="https://github.com/user-attachments/assets/c58864be-7ea4-4c2b-8136-629adc49e3c0" />

Por otro lado, el Signature es opcional si se comparte con alguien interno el cual se puede confiar pero no esta abierto en la Web. Sin embargo, si se comparte con terceros, el Signature nos servira para validar que el Header y el Payload no fueron modificados (Tamper el token). Para ello se pueden usar algoritmos ya establecidos sobre los valores de estos elementos como es HMAC SHA256:

<img width="1366" height="287" alt="imagen" src="https://github.com/user-attachments/assets/c4462aa5-cf70-4789-9482-ba90599855ba" />

Luego se vuelve a calcular la Signature desde el lado del Backend con la Secret Key y se comparan los valores Hash del valor calculado y el que viene en el token. Si son iguales entonces es aceptado:

<img width="1462" height="835" alt="imagen" src="https://github.com/user-attachments/assets/215765b6-86e6-4aa9-ad2a-d8d0472490c3" />



# Configuration to Use JWT

Creamos un nuevo proyecto section11 para JWT. Copiamos en el archivo pom.xml las librerías que necesitamos para manejar JWT en nuestro proyecto:

<img width="893" height="652" alt="imagen" src="https://github.com/user-attachments/assets/efaa9213-893e-4cf1-88ff-28af818d8897" />

Vamos ahora a la clase de configuración de seguridad del profile default. El primer cambio que hacemos es decirle que no genere siempre la cookie JSESSIONID con el parámetro ALWAYS si no que ahora sea STATELESS ya que queremos que la  sesión se guarde en el token. 

Ya que no vamos a trabajar con JSESSIONID (dado que el uso de Token es mas seguro), removemos la linea de SecurityContext. La otra modificación que debemos hacer es en la parte de CORS, ya que desde nuestro backend debemos enviar el token a través del Header hacia nuestro cliente UI. Agregamos entonces la linea para enviar en el Header de Response el token como "Authorization":

<img width="1177" height="552" alt="imagen" src="https://github.com/user-attachments/assets/4edeb6c5-d291-48fd-b1e4-ca84ca91cb5e" />

La idea es que se genere el token una vez el proceso de autenticación haya sido exitoso, y para eso usaremos los Filters. En el paquete Filter creamos una nueva clase llamada JWTTokenGeneratorFilter. Dado que solo queremos que se genere el token una sola vez y no multiples veces, la clase extendera la clase OncePerRequestFilter y sobreescribiremos el método doFilterInternal:

<img width="1101" height="623" alt="imagen" src="https://github.com/user-attachments/assets/c29fac5f-c064-4e92-a0b1-af0abe28301f" />

Algo a tener en cuenta es que dado el requerimiento de negocio, necesitamos que el token se genere la primera vez que se haga el login pero en los próximos request debemos evitar que se generen mas tokens y por el contrario que se valide el token que viene. Para hacer eso, en la misma clase del Filter que hemos creado debemos sobreescribir el método shouldNotFilter y por ahora le dejamos la implementación para que no se aplique con ese endpoint que le pasamos:

<img width="1110" height="491" alt="imagen" src="https://github.com/user-attachments/assets/d86d6477-0047-460e-a2a5-58895cff6867" />

Necesitamos otro Filter que se encargue de validar el Token que se recibe, para ello creamos otra clase en el paquete Filter llamada JWTTokenValidatorFilter. Esta clase también extenderá la clase OncePerRequestFilter y sobreescribimos los métodos doFilterInternal y shouldNotFilter pero esta vez le quitamos la negación que pusimos en el otro:

<img width="1115" height="496" alt="imagen" src="https://github.com/user-attachments/assets/583b86d2-196e-4ef6-baa1-9f0319322350" />

En la clase de configuración de seguridad, agregamos estos filters para que puedan ser ejecutados:

<img width="1297" height="447" alt="imagen" src="https://github.com/user-attachments/assets/be006d0a-c342-4e89-a9f5-ec09aa78490d" />

Copiamos estos filters y los pegamos en la clase de configuración de seguridad para el profile PRD. Cambiamos también lo de STATELESS y removemos lo de SecurityContext como hicimos anteriormente. Lo mismo con lo de CORS para el Header:

<img width="1311" height="877" alt="imagen" src="https://github.com/user-attachments/assets/e83d503e-6201-4a87-895c-18ebe4c93036" />

# Logic to build JWT

Ahora nos enfocaremos en la lógica para crear el Token una vez el login sea exitoso. Primero obtenemos del SecurityContextHolder la authenticacion para validar que no sea null:

<img width="1122" height="317" alt="imagen" src="https://github.com/user-attachments/assets/763c4ec5-dc14-4eb6-a36f-859542cb0e4c" />

Si no es null, lo primero que haremos es leer una SecretKey que tendremos almacenada como variable de ambiente. Para eso primero traemos en una variable todo el tema de las variables de environment. Si esa variable no es null, obtenemos la variable de entorno JWT_SECRET y en caso de que no exista le decimos que tome un valor por default que en este caso será un valor random agregado:

<img width="1132" height="395" alt="imagen" src="https://github.com/user-attachments/assets/e1f5901f-253e-489c-a0ff-db86645ad499" />

Para tener un mejor diseño, creamos el paquete constants y en el la clase final ApplicationConstants. Creamos las constantes que usaremos como valores de ambientes:

<img width="1423" height="386" alt="imagen" src="https://github.com/user-attachments/assets/d3797da3-2fdc-4a94-b63e-7ac67c649a33" />

Luego podemos hacer el cambio en el método que estábamos definiendo:

<img width="1277" height="397" alt="imagen" src="https://github.com/user-attachments/assets/67415ed1-8de9-4f07-98b1-de820f3ef4aa" />

Luego pasamos ese valor String como bytes:

<img width="1141" height="452" alt="imagen" src="https://github.com/user-attachments/assets/324e4700-60d4-461e-bbd8-900b4188c7ff" />

Ahora procederemos a construir el token con la ayuda de Jwts.builder. El issuer es el nombre de nuestra App como información y el subject para indicar que queremos generar un JWT Token. Luego usaremos el método claim() para construir los valores de nuestro token, los cuales los tomara de la información que obtuvo de la authentication:

<img width="1177" height="278" alt="imagen" src="https://github.com/user-attachments/assets/1c67e5d6-ea73-4b22-b0d2-300819910f64" />

Luego le agregamos el método issuedAt para pasarle la fecha actual y con eso indicar cuando se creo el token. Luego el método expiration toma la fecha actual en milisegundos y le agregamos un valor en milisegundos de 30000000 (8 horas) que será el tiempo que durara sin expirar el token. Le pasamos el método signWith donde pasamos el secretKey para firmar digitalmente el token, y lo agregamos el metodo compact() para que se genere un String y podamos asignar todo a una variable String jwt:

<img width="1195" height="592" alt="imagen" src="https://github.com/user-attachments/assets/acf855b7-cb1d-4b36-b72c-408a6c92799a" />

En la clase ApplicationConstants creamos una nueva constante llamada JWT_HEADER y en nuestro método en la variable response devolvemos el Header con este valor y con el valor String del token creado. No olvida agregar el método chain para pasar al siguiente filter:
 
<img width="1192" height="640" alt="imagen" src="https://github.com/user-attachments/assets/8156581e-bb56-431b-9fc5-5e0d79e6bae9" />

# Logic to Validate JWT

Ahora vamos a construir la lógica para validar los tokens JWT. Vamos a la clase JWTTokenValidatorFilter. No olvidar agregar la linea doFilter del chain en el método doFilterInternal:

<img width="1107" height="257" alt="imagen" src="https://github.com/user-attachments/assets/28f7cea0-61df-4e58-a16f-384b084e5fd7" />

Primero obtendremos del request el Header y mas específicamente el valor de la constante JWT_HEADER que es Authorization, asignando el valor a un String jwt. Si este valor no es null agregamos el código dentro de un try-catch. Obtenemos el valor del environment similar a como lo hicimos anteriormente y si el secretKey no es null entonces recuperamos los claims del valor jwt obtenido del Header. Obtenemos el username y los authorities. 

Creamos un objeto de tipo Authentication con ayuda de la clase UsernamePasswordAuthenticationToken en la cual pasamos el username, los authorities y el password como null. Por debajo, esta clase indicara que ya esta autenticado lo cual evita que tengamos que loguearnos de nuevo. Guardamos esta autenticación en el SecurityContextHolder. En caso de que algo falle la excepción dira que el token es invalido:

<img width="1345" height="896" alt="imagen" src="https://github.com/user-attachments/assets/592cee9a-898d-4d06-b658-040a9c50365a" />

# Changes on Client Side for JWT based Authentication

Ahora nos vamos al cliente de Angular. Abrimos el archivo login.component.ts y en el método validateUser después de responseData agregamos la linea que nos permite obtener el token del Header y guardarlo en la sesión para que este disponible para toda la App a nivel de UI: 

<img width="912" height="572" alt="imagen" src="https://github.com/user-attachments/assets/5d238661-cf5c-40ed-8570-d85eeade660f" />

Vamos ahora al archivo app.request.interceptor.ts y agregamos la condición de else relacionada con JWT:

Abrimos ahora el archivo logout.component.ts y en el método ngOnInit agregamos la linea para borrar la información de la llave Authorization:

<img width="786" height="377" alt="imagen" src="https://github.com/user-attachments/assets/3a1322a0-d02b-486a-9a12-99712d160c92" />

Subimos la App de UI:

<img width="1403" height="513" alt="imagen" src="https://github.com/user-attachments/assets/aa30c3bc-b987-4b61-914f-969da3a9507d" />

Por el lado del Backend, antes de subirlo vamos a las variables de ambiente en el edit y pasamos un valor aleatorio a la variable JWT_SECRET:

<img width="743" height="607" alt="imagen" src="https://github.com/user-attachments/assets/d0118edb-0d1a-44c7-8d8b-6f420320bca1" />

Vamos a la clase principal y en la anotación @EnableWebSecurity y removemos el valor entre paréntesis para no llenar la consola de informacion innecesaria:

<img width="1290" height="398" alt="imagen" src="https://github.com/user-attachments/assets/b8cbb820-77fa-4a05-83fa-866e436138a6" />

Iniciamos la App desde el backend:

<img width="1835" height="630" alt="imagen" src="https://github.com/user-attachments/assets/c9e2bf02-d885-41bc-895c-e72b0a2dc782" />

# Postman and UI Tests

Empezamos abriendo Postman y vamos a hacer la petición que hemos venido trabajando del método Get y el endpoint /user. Validar que la petición no tenga cookies de peticiones pasadas y que se esta haciendo con autorización básica. Veremos que en la respuesta se obtiene una cookie de CSRF. Luego miramos el Header de response y buscamos el valor Authorization que contendrá el token. Copiamos el token y lo pegamos en la pagina de jwt para decodificar la información contenida:

<img width="1307" height="572" alt="imagen" src="https://github.com/user-attachments/assets/ee928d69-6258-4d6a-995f-2310dce28cab" />

<img width="1327" height="858" alt="imagen" src="https://github.com/user-attachments/assets/145d287e-e288-47ce-b2fa-3ee69af669c9" />

A continuación haremos otro request GET al endpoint /myAccount?id=1 y en el tipo de Authentication colocamos No Auth. Luego en el Header agregamos la llave Authorization y como valor el token obtenido. Borramos cookies de ese request y al enviarlo veremos que es exitoso:

<img width="1330" height="857" alt="imagen" src="https://github.com/user-attachments/assets/aaa5964e-4d34-4e13-871a-51df968e1d41" />

Si ahora cambiamos el valor del token en un valor y volvemos a enviar la petición veremos que recibimos un error 500 diciendo que es un token invalido:

<img width="1301" height="871" alt="imagen" src="https://github.com/user-attachments/assets/deacf76f-f119-403f-8f06-4a5d09a2be5b" />

Ahora vamos a la aplicación UI en Angular y abrimos la consola de navegador. Borramos las cookies existentes. Nos logueamos con el mismo usuario que utilizamos para Postman:

<img width="1918" height="942" alt="imagen" src="https://github.com/user-attachments/assets/8332a7a0-d896-4a88-aa6d-f99150f78903" />

Y veremos que se crea la cookie CSRF en el navegador:

<img width="1918" height="943" alt="imagen" src="https://github.com/user-attachments/assets/82302c57-d754-49d8-87c0-dcceace11810" />

Seleccionamos en la consola la opción Network y luego buscamos la petición user. Alli buscaremos los Headers y nos centramos en Response para buscar la llave Authorization y ver el token obtenido una vez el login es exitoso:

<img width="1918" height="963" alt="imagen" src="https://github.com/user-attachments/assets/5b03c3b7-d6f1-40ce-b6f3-9a3bed00850f" />

Si seleccionamos la opción de Balancer si el token es exitoso podremos ver la data correspondiente:

<img width="1918" height="953" alt="imagen" src="https://github.com/user-attachments/assets/dac2bf0f-4490-43d6-a39b-c88cd975783e" />

# JWT in the body of a request

En ocasiones se pedirá que el token sea devuelto como parte del cuerpo de una petición en vez de venir en el header. Para ello, vamos a la clase UserController y vamos a agregar un endpoint el cual se manejara a través del método Post. 

Dentro del paquete model, creamos el record LoginRequestDTO y también creamos el record LoginResponseDTO (min 4.19). Los records no tienen métodos set pero si los Get:

<img width="887" height="207" alt="imagen" src="https://github.com/user-attachments/assets/ca047637-aadd-4393-9275-e2cf981a858e" />

<img width="866" height="198" alt="imagen" src="https://github.com/user-attachments/assets/0410d86b-d7e5-45b7-afe0-8a7b82b8d250" />

Dado que desde el controller necesitamos hacer todo el proceso de autenticación para crear el token, vamos a la clase de configuración de seguridad del profile default y creamos el bean de tipo AuthenticationManager en el cual le decimos que no borre las credenciales después de la autenticación:

<img width="1252" height="756" alt="imagen" src="https://github.com/user-attachments/assets/4daa907d-759f-4f5f-aeae-a461c5744eff" />

Volvemos a la clase Controller e inyectamos la variable AuthenticationManager creada con el bean y luego inyectamos la variable final env de Environment que trabajamos en el filter de generador de Token:

<img width="777" height="387" alt="imagen" src="https://github.com/user-attachments/assets/7a9a3809-32e1-47d4-98db-46c7177542c7" />

Copiamos parte del código de ese filter y lo pegamos en el método que creamos en el controller. También modificamos el final para obtener la respuesta deseada:

<img width="1260" height="855" alt="imagen" src="https://github.com/user-attachments/assets/6cae6642-876f-416a-90d2-ed6ab5740296" />

Vamos a la clase de configuración de seguridad y en el método defaultSecurityFilterChain agregamos el endpoint al matcher para que sea publico:

<img width="1471" height="710" alt="imagen" src="https://github.com/user-attachments/assets/e5041e69-e2fe-48f5-978f-6e84736f8406" />

También lo agregamos en la configuración de CSRF para que no tenga ninguna restricción:

<img width="1397" height="412" alt="imagen" src="https://github.com/user-attachments/assets/83d7b26c-0bf8-44a5-8268-0e050d2dfb8b" />

# Test JWT in the Body with Post Request

Desde Postman vamos a hacer la prueba sobre un request con metodo Post y endpoint /apiLogin. Dentro del body enviamos como JSON el username happy@example.com y el password EazyBytes@54321 y en la Authorization le decimos que no hay Auth. Al enviar la petición, como respuesta tendremos en un JSON el status y el token de la solicitud:

<img width="1321" height="682" alt="imagen" src="https://github.com/user-attachments/assets/fd2a7a7d-4f5c-4e62-b5e9-435c76511f94" />

Veremos también que en Headers viene el token asociado con la variable authorization:

<img width="1330" height="711" alt="imagen" src="https://github.com/user-attachments/assets/59eb9bdb-cce6-4c42-bbf0-085dbebae84d" />

Tomamos el token y lo pegamos en el header de la peticion Get con endpoint /myAccount?id=1 y debería funcionar la petición:

<img width="1317" height="693" alt="imagen" src="https://github.com/user-attachments/assets/2a090b8b-c3ca-4761-ac8c-753115850235" />

Hacemos las mismas modificaciones sobre la clase de configuración del profile PRD. Creamos el Bean:

<img width="1265" height="768" alt="imagen" src="https://github.com/user-attachments/assets/017f5354-95c1-41ee-84f2-05a82f582169" />

Agregamos el endpoint para que sea permitido y para CSRF lo mismo:

<img width="1432" height="917" alt="imagen" src="https://github.com/user-attachments/assets/5c825b75-0d3e-4e77-a3c9-bbd80fc4127a" />

Este es el token analizado en la página de JWT.io:

<img width="1833" height="942" alt="imagen" src="https://github.com/user-attachments/assets/a7717891-7eaa-4789-96ee-7d93039c58c4" />
 
