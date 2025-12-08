# Resumen Teoria JWT

# Video 101

Creamos un nuevo proyecto section11 para JWT. Copiamos en el archivo pom.xml las librerías que necesitamos para manejar JWT en nuestro proyecto (min 1.21).

Vamos ahora a la clase de configuración de seguridad del profile default. El primer cambio que hacemos es decirle que no genere siempre la cookie JSESSIONID con el parámetro ALWAYS si no que ahora sea STATELESS (min 2.33) ya que queremos que la  sesión se guarde en el token. 

Ya que no vamos a trabajar con JSESSIONID (dado que el uso de Token es mas seguro), removemos la linea de SecurityContext (linea 37 min 3.27). La otra modificación que debemos hacer es en la parte de CORS, ya que desde nuestro backend debemos enviar el token a través del Header hacia nuestro cliente UI. Agregamos entonces la linea para enviar en el Header de Response el token como "Authorization" (linea 47 min 4.59). 

La idea es que se genere el token una vez el proceso de autenticación haya sido exitoso, y para eso usaremos los Filters. En el paquete Filter creamos una nueva clase llamada JWTTokenGeneratorFilter. Dado que solo queremos que se genere el token una sola vez y no multiples veces, la clase extendera la clase OncePerRequestFilter y sobreescribimos el método doFilterInternal (min 6.18). 

Algo a tener en cuenta es que dado el requerimiento de negocio, necesitamos que el token se genere la primera vez que se haga el login pero en los próximos request debemos evitar que se generen mas tokens y por el contrario que se valide el token que viene. Para hacer eso, en la misma clase del Filter que hemos creado debemos sobreescribir el método shouldNotFilter y por ahora le dejamos la implementación (min 8.27) para que no se aplique con ese endpoint que le pasamos.

Necesitamos otro Filter que se encargue de validar el Token que se recibe, para ello creamos otra clase en el paquete Filter llamada JWTTokenValidatorFilter. Esta clase también extenderá la clase OncePerRequestFilter y sobreescribimos los métodos doFilterInternal y shouldNotFilter pero esta vez le quitamos la negación que pusimos en el otro (min 9.34). 

En la clase de configuración de seguridad, agregamos estos filters para que puedan ser ejecutados (min 11:02 líneas 56 y 57). Copiamos estos filters y los pegamos en la clase de configuración de seguridad para el profile PRD. Cambiamos también lo de STATELESS y removemos lo de SecurityContext como hicimos anteriormente. Lo mismo con lo de CORS para el Header.


# Video 102

Ahora nos enfocaremos en la lógica para crear el Token una vez el login sea exitoso. Primero obtenemos del SecurityContextHolder la authenticacion para validar que no sea null (min 1:02). Si no es null, lo primero que haremos es leer una SecretKey que tendremos almacenada como variable de ambiente. Para eso primero traemos en una variable todo el tema de las variables de environment. Si esa variable no es null, obtenemos la variable de entorno JWT_SECRET y en caso de que no exista le decimos que tome un valor por default que en este caso será un valor ramdon agregado (min 3.55 linea 31).

Para tener un mejor diseño, creamos el paquete constants y en el la clase final ApplicationConstants. Creamos las constantes que usaremos como valores de ambientes (min 5.37). Luego podemos hacer el cambio en el método que estábamos definiendo (min 5.52). Luego pasamos ese valor String como bytes (linea 35 min 6.13).

Ahora procederemos a construir el token con la ayuda de Jwts.builder. El issuer es el nombre de nuestra App como información y el subject para indicar que queremos generar un JWT Token. Luego usaremos el método claim() para construir los valores de nuestro token, los cuales los tomara de la información que obtuvo de la authentication (min 9.07). Luego le agregamos el método issuedAt para pasarle la fecha actual y con eso indicar cuando se creo el token. Luego el método expiration toma la fecha actual en milisegundos y le agregamos un valor en milisegundos de 30000000 (8 horas) que será el tiempo que durara sin expirar el token (min 10.11). Le pasamos el método signWith donde pasamos el secretKey para firmar digitalmente el token, y lo agregamos el metodo compact() para que se genere un String y podamos asignar todo a una variable String  jwt (min 10.48). 

En la clase ApplicationConstants creamos una nueva constante llamada JWT_HEADER (min 11.16) y en nuestro metodo en la variable response devolvemos el Header con este valor y con el valor String del token creado (min 11.25).   

No olvida agregar el método chain para pasar al siguiente filter (linea 52 min 11.29).

# Video 103

Ahora vamos a construir la lógica para validar los tokens JWT. Vamos a la clase JWTTokenValidatorFilter. No olvidar agregar la linea doFilter del chain en el método doFilterInternal (min 0.37). Primero obtendremos del request el Header y mas específicamente el valor de la constante JWT_HEADER que es Authorization, asignando el valor a un String jwt. Si este valor no es null agregamos el código dentro de un try-catch (min 1.57). Obtenemos el valor del environment similar a como lo hicimos anteriormente y si el secretKey no es null entonces recuperamos los claims del valor jwt obtenido del Header. Obtenemos el username y los authorities (min 4.50).

Creamos un objeto de tipo Authentication con ayuda de la clase UsernamePasswordAuthenticationToken en la cual pasamos el username, los authorities y el password como null. Por debajo, esta clase indicara que ya esta autenticado lo cual evita que tengamos que loguearnos de nuevo. Guardamos esta autenticación en el SecurityContextHolder (min 6.37). En caso de que algo falle la excepción dira que el token es invalido.

# Video 104

Ahora nos vamos al cliente de Angular. Abrimos el archivo login.component.ts y en el método validateUser después de responseData agregamos la linea que nos permite obtener el token del Header y guardarlo en la sesión para que este disponible para toda la App a nivel de UI (linea 29 y 30 min 1.08). 

Vamos ahora al archivo app.request.interceptor.ts y agregamos la condición de else relacionada con JWT (min 2.24 líneas 21-24). Abrimos ahora el archivo logout.component.ts y en el método ngOnInit agregamos la linea para borrar la información de la llave Authorization (linea 19 min 3.21).

Subimos la App de UI.

Por el lado del Backend, antes de subirlo vamos a las variables de ambiente en el edit y pasamos un valor aleatorio a la variable JWT_SECRET (min 4.08). Vamos a la clase principal y en la anotación @EnableWebSecurity y removemos el valor entre parentesis para no llenar la consola de informacion innecesaria (min 5.23). Iniciamos la App desde el backend. 