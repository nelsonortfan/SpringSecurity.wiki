Para manejar usuarios y password, usaremos la interfaz **UserDetailsService** y la clase **InMemoryUserDetailsManager** que implementa esta interfaz para manejar la data en memoria por medio de Spring Security. 

En el código crearemos un método **userDetailsService** en la cual con la ayuda de la interfaz **UserDetails** y la clase **User** podemos definir el nombre del usuario, el password y las authorities o permisos específicos. En el password se agrega la opción **{noop}** para indicar que no va con Encoder y se pueda reconocer el password que se coloca en el código. 

Para evitar colocar passwords en texto plano y sin cifrar, crearemos en la clase de configuración de seguridad el método passwordEncoder el cual usa el **PasswordEncoderFactories** que devuelve una clase que pro default usa el método de cifrado Bcrypt el cual es un Hash en una sola dirección y que por el momento es el mas seguro. Al colocarlo, debemos colocar el password que usaremos cifrado con BCrypt:

<img width="1918" height="500" alt="Brcypt 0" src="https://github.com/user-attachments/assets/50bea2f2-b071-4f08-90b6-ef7aa01498e5" />

Lo pegamos en el código con la opción {bcrypt} y podemos dejar la otra sin cifrado usando el {noop}:

<img width="1918" height="500" alt="passwordEnconder 1" src="https://github.com/user-attachments/assets/07bb0f87-83c2-4bcf-9c89-be6fe1c15098" />

También agregamos un nuevo método para que valide si el password que estamos usando para nuestros usuarios son seguros o no. Creamos así el método que devuelve el Bean **compromisedPasswordChecker** y retorna una clase de esta interfaz llamada **HaveIBeenPwnedRestApiPasswordChecker** la cual es brindada por Spring Security:

<img width="1918" height="350" alt="validadorPassword 2" src="https://github.com/user-attachments/assets/eebe27b5-1456-4385-8ba9-42272c869baf" />

Si ingresamos con las credenciales de user o admin, veremos que las credenciales no son validas porque son inseguras:

<img width="1918" height="300" alt="validador password user 3" src="https://github.com/user-attachments/assets/a17a5836-99b0-412a-87f5-4d44fa0efca5" />

<img width="1918" height="300" alt="validador password admin 4" src="https://github.com/user-attachments/assets/a62422cc-3a43-4ce4-b8ab-380f4e2bb1d0" />

Cambiamos el password para que sea mas seguro y lo codificamos con el algoritmo de BCrypt:

<img width="1918" height="500" alt="cambio password valio bcrypt 5" src="https://github.com/user-attachments/assets/1e60e8f3-820f-40ab-94f2-0aba04cd125c" />

Actualizamos el password en el codigo:

<img width="1680" height="500" alt="actualizacion Password Bcrypt 6" src="https://github.com/user-attachments/assets/b3269713-61a2-42aa-99bb-2592ce870aed" />

En este contexto, se usa la interfaz **UserDetailsService** la cual tiene el método **loadUserByUsername** para autenticar al usuario. Por su parte esta la interfaz **UserDetailsManager** que implementa esta interfaz pero que también se encarga de crear, actualizar y eliminar usuarios al igual que cambiar el password y saber que el usuario existe. La separación de interfaces se hace porque hay organizaciones que no quieren administrar los usuarios sino solo la autenticación. Spring Security tiene clases que implementan estas interfaces para que podamos gestionar la autenticación ya sea a través de Memoria, base de datos, LDAP o incluso podemos implementar nuestras propias clases basados en el sistema de almacenamiento de información. 

Todo el conjunto se define en la interfaz **UserDetails** para tener todos los detalles del usuario y para ello Spring tiene varias implementaciones de las cuales la mas usada es **User**. Algo importante es que esta clase solo tiene métodos Get pero no Set, por lo cual para instanciarla y asignar sus valores iniciales solo usaremos los constructores que ofrece la clase.

Finalmente, tendremos la interfaz **Authentication** que extiende la interfaz **Principal** del JDK. Esta interfaz se usa solo para determinar si la autenticación es exitosa o no. Si es exitosa luego usa la **interfaz UserServiceDetails** para tener la información requerida. Se usa también para que en todo el flujo de Spring Security se use esta interfaz y no todos los detalles del usuario. 
