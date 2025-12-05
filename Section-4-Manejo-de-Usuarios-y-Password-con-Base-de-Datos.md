# Setup

Comenzaremos la ejecución del siguiente comando Docker:

`docker run -p 3306:3306 --name springsecurity -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=eazybank -d mysql`

<img width="1518" height="215" alt="imagen" src="https://github.com/user-attachments/assets/1861584a-3214-44bb-9a5f-eb3e5f8ac23f" />

el nombre del contenedor es springsecurity y la base de datos es eazybank y MySQL es el nombre de la imagen de Docker.

Hacemos la conexión hacia la BD:

<img width="1118" height="848" alt="imagen" src="https://github.com/user-attachments/assets/3c1385f0-46ce-410b-844b-5d3c9b1de512" />

Veremos la base de datos creada:

<img width="1918" height="500" alt="imagen" src="https://github.com/user-attachments/assets/0d75a3ad-8a86-42ea-a84a-d956d974c488" />

Al analizar el codigo de Spring Security veremos que existe la clase JdbcUserDetailsManager extiende la clase JdbcDaoImpl la cual si miramos tiene el método loadUserByUsername:

<img width="1430" height="600" alt="imagen" src="https://github.com/user-attachments/assets/1fda4216-57af-493c-81a4-9320ee60a2be" />

Veremos que tiene el query y la localizacion del archivo ddl:

<img width="1630" height="600" alt="imagen" src="https://github.com/user-attachments/assets/b99abf9c-e894-4d4f-8c37-aa1989a3c2b9" />

Y vemos los queries predefinidos en el archivo ddl:

<img width="1781" height="217" alt="imagen" src="https://github.com/user-attachments/assets/15eff1a0-c192-47bc-b6d7-e485b0328020" />

Copiamos esos queries sobre la base de datos cambiando el campo varchar_ignorecase por varchar:

<img width="1915" height="500" alt="imagen" src="https://github.com/user-attachments/assets/ecd33fa6-8e0d-4c58-b368-01e5cd92c283" />

Agregamos las siguientes lineas para agregar los usuarios con los password cifrados en la base de datos:

INSERT IGNORE INTO `users` VALUES ('user', '{noop}EazyBytes@12345', '1');
INSERT IGNORE INTO `authorities` VALUES ('user', 'read');

INSERT IGNORE INTO `users` VALUES ('admin', '{bcrypt}$2a$12$TGmoOtaaV3NE1XrZj7xPlec1shIkBc/1UxzUSJVrYmwjHdZLjy.qa', '1');
INSERT IGNORE INTO `authorities` VALUES ('admin', 'admin');

<img width="1621" height="477" alt="imagen" src="https://github.com/user-attachments/assets/efe955ef-ead7-4002-aa92-c42fe8f35469" />

En la página de Spring Boot buscamos la dependencia de **JDCB API** y la copiamos en nuestro archivo pom.xml, actualizamos Maven si es el caso:

<img width="1180" height="401" alt="imagen" src="https://github.com/user-attachments/assets/d8ea8580-0083-4bdf-b0b3-476cd47be7b0" />

Hacemos lo mismo con la dependencia de **MySQL Driver** y la de **Spring Data JPA**:

<img width="1593" height="638" alt="imagen" src="https://github.com/user-attachments/assets/60db75a1-db7a-48ae-aa38-928bebc2b755" />

Agregamos las propiedades de conexión a la base de datos:

<img width="1861" height="400" alt="imagen" src="https://github.com/user-attachments/assets/ae37f555-7ccd-4faf-95fc-744a7f58e4ff" />

En el código de la clase de seguridad, quitamos el método para manejar por memoria y agregamos el siguiente método para la base de datos:

<img width="1412" height="488" alt="imagen" src="https://github.com/user-attachments/assets/2a8ea3e7-87be-4eda-a380-ac57033e2e14" />

Ejecutamos la aplicación y podemos loguearnos con las credenciales almacenadas en la base de datos:

<img width="1621" height="348" alt="imagen" src="https://github.com/user-attachments/assets/1164cbae-2c4f-4390-acd7-897001ceabc8" />

## Tablas personalizadas

En algunas aplicaciones se requiere que las tablas que almacenan la información vengan con más campos dependiendo de las necesidades. Para nuestro caso crearemos una tabla llamada customer donde guardaremos los campos necesarios para almacenar correos, passwords, roles, etc. Este sera el script para crear la tabla en la BD:

CREATE TABLE `customer` (
  `id` int NOT NULL AUTO_INCREMENT,
  `email` varchar(45) NOT NULL,
  `pwd` varchar(200) NOT NULL,
  `role` varchar(45) NOT NULL,
  PRIMARY KEY (`id`)
);

INSERT  INTO `customer` (`email`, `pwd`, `role`) VALUES ('happy@example.com', '{noop}EazyBytes@12345', 'read');
INSERT  INTO `customer` (`email`, `pwd`, `role`) VALUES ('admin@example.com', '{bcrypt}$2a$12$88.f6upbBvy0okEa7OfHFuorV29qeK.sVbB9VQ6J6dWM1bW6Qef8m', 'admin');

<img width="1623" height="493" alt="imagen" src="https://github.com/user-attachments/assets/03594c32-aafc-42dc-afea-30465424fac5" />

Agregamos la dependencia de Lombok, creamos el paquete model y creamos la clase entity que haga el mapeo con la tabla customer que definimos en la base de datos:

<img width="1486" height="500" alt="lombok 7" src="https://github.com/user-attachments/assets/026d75a1-e41c-4bef-824c-652d87528e0e" />

Creamos también un paquete repository y agregamos la interfaz que hereda de CrudRepository que nos ayudara con el CRUD de nuestra Entity. También definimos el método abstracto findByEmail que nos ayudara a buscar en la tabla un objeto filtrando por email.

En general en una App de Spring Boot, la clase principal hace el escaneo automático de donde encontrar las entidades y repositorios. En nuestro caso ya que la estructura del proyecto es estándar no se requiere, pero si estuviera en otra estructura de carpetas, podemos usar las anotaciones **@EnableJpaRepositories("com.eazybytes.repository")** y **@EntityScan("com.eazybytes.model)** pero en este caso son opcionales.

En algunos tutoriales o códigos, se suele ver la anotación **@EnableWebSecurity** en la clase principal o de configuración para habilitar Spring Security, pero **Spring Boot** ahora la puede habilitar identificando las dependencias en el archivo **pom.xml** por lo que ya no es necesario agregarla obligatoriamente. Si la aplicación que se esta usando es de Spring Framework pero no posee dentro de sus dependencias Spring Boot en esos casos si se hace necesario agregar la anotación. 

En la mayoría de proyectos para evitar tanto código con el CRUD de la creación de usuarios, se suele usar la interfaz **UserDetailsSerice** en vez de la **UserDetailsManager**, además que lo único que se debe sobrescribir es solo el método **loadUserByUserName**. En el paquete de config creamos una nueva clase llamada **EazyBankUserDetailsService** que implemente UserDetailsService y le decimos que implemente el método a sobreescribir pero sin generar Copy JavaDoc pero si Generate missed JavaDoc. Debemos agregar a la clase la anotación **@Service**:

<img width="930" height="600" alt="EazyBankUserDetailsService 8" src="https://github.com/user-attachments/assets/0d5449e3-fd07-40a9-8f8d-b2afe4c0ee7a" />

En la clase agregamos un atributo privado y final de tipo Customer Repository y lo inyectamos a través del constructor de la clase usando la anotación de lombok **@RequiredArgsConstructor**. Modificamos el método a sobrescribir para que consulte el usuario con el **email** usando el repository que creamos anteriormente y por el momento vamos a definir unos authorities solo para devolver el objeto que necesitamos retornar:

<img width="1728" height="500" alt="clase service propia 9" src="https://github.com/user-attachments/assets/0e93c8fc-7f9d-4354-ae89-7e6cf1e42b3c" />

Vamos a la clase config de seguridad y retiramos el método userDetailsService que nos ayudaba a traer la información de los usuarios de la base de datos:

<img width="1642" height="448" alt="retirar clase bd 10" src="https://github.com/user-attachments/assets/c684a76d-35f0-4a06-aff2-b4cd3dd5afc4" />

Iniciamos la App y por debajo la clase DaoAuthenticationProvider usara la clase que hemos creado para hacer la authentication y funcionara igual:

<img width="1468" height="500" alt="imagen" src="https://github.com/user-attachments/assets/2714c857-d0c0-4957-95a3-8a5b51ff04e7" />

Ahora ya podemos ver los endpoints que necesitábamos.

# Registro de usuarios en la Base de Datos

No usaremos la creación por default de Spring Security de UserDetailsManager ya que tiene limitaciones y en ocasiones las organizaciones necesitan algo mas particular.  Creamos entonces un nuevo controller llamado UserController con la anotación @RestController y con un método llamado registerUser que recibe como cuerpo un objeto Customer (aunque en la vida real usamos mas DAOs que Entidades pero por ahora se deja como ejemplo).  Como campo de la clase creamos uno privado y final de CustomerRepository. Creamos otro similar de tipo PasswordEncoder. En la clase Controller agregamos la anotación @RequiredArgsConstructor para poder inyectar estos campos. 

El contenido de este método lo que hace es tomar el password que viene, lo convierte en un Hash y lo actualiza en el objeto recibido para que no se guarde plano. Luego lo guarda en la base de datos y si el id generado es mayor a 0 entonces podemos decir que se guardo exitosamente el usuario. Le añadimos al método la anotación @PostMapping("/register"):

<img width="1918" height="500" alt="UserController 1" src="https://github.com/user-attachments/assets/faa021b1-0f09-44d0-a8d2-af5e52804aff" />

Iniciamos la aplicación y abrimos Postman para crear una petición y debe ir sin No Auth en tipo de autorización:

<img width="1863" height="450" alt="postman 2" src="https://github.com/user-attachments/assets/ad4ae316-9f18-407a-be47-72005ad85432" />

<img width="1863" height="450" alt="postman 3" src="https://github.com/user-attachments/assets/57f1da0b-cbac-412a-9b1a-a27054481ead" />

Si lo enviamos de primerazo tendremos un error de tipo 403:

<img width="1327" height="500" alt="postman error 403 4" src="https://github.com/user-attachments/assets/aca5185a-d0db-4a2a-b57a-31f08fdf35d3" />

Eso se debe a que debemos ir a la clase de configuración de seguridad y en el requestMatchers agregar el nuevo endpoint para que sea permitido por todo el mundo:

<img width="1840" height="450" alt="matchendpoint 5" src="https://github.com/user-attachments/assets/09aa3fc2-5268-4c0e-abc3-90cd0abf7b99" />

Si lo volvemos a enviar, tendremos de nuevo error 403 y es porque a diferencia de los métodos que traen data con GET, estamos enviando data a través de un POST y va a existir una protección CSRF. Para solucionarlo rápidamente, deshabilitaremos CSRF pero la idea es que en futuro veamos como se maneja el tema de CSRF. Vamos a la clase de configuración de seguridad y en el método de defaultSecurityFilterChain a la petición http le agregamos la opción CSRF con una expresión lambda para deshabilitarlo:

<img width="1852" height="450" alt="csrf disable 6" src="https://github.com/user-attachments/assets/a96783e9-a67d-4af5-ac8d-327bb099ba9e" />
 
Arrancamos la App y esta vez debe ser exitosa (no olvidar el /register) mostrándonos que fue exitosa la creación. 

<img width="1862" height="450" alt="postman Ok 7" src="https://github.com/user-attachments/assets/0cafc423-0c38-48d1-969e-0862d9dea30c" />

Validamos tambien la base de datos:

<img width="1918" height="450" alt="bd validar usuario 8" src="https://github.com/user-attachments/assets/33824981-4341-4bc0-b0b3-baeed218dc79" />

Vemos que en la base de datos es guardado el password con el Hash de BCrypt por lo que el uso de {noop} es parte de la contraseña al momento que la vayamos a usar. Usamos el nuevo usuario y el password para acceder a un endpoint restringido y vemos que funciona:

<img width="1918" height="456" alt="validar endpoint front end 9" src="https://github.com/user-attachments/assets/087d0258-eb02-49b9-b481-71818d271514" />

<img width="1205" height="380" alt="frontemnd 10" src="https://github.com/user-attachments/assets/4afe996c-b0ee-4482-abcc-5b2bb05bf852" />

