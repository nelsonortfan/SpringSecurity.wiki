
<img width="1415" height="550" alt="imagen" src="https://github.com/user-attachments/assets/ac5cd8ed-26ee-4729-b33d-4fccdebf1d00" />


<img width="1482" height="550" alt="imagen" src="https://github.com/user-attachments/assets/66bea219-b26c-4ef6-9297-56db74bb483c" />


<img width="1342" height="550" alt="imagen" src="https://github.com/user-attachments/assets/539d70ba-3bf1-4099-b117-d08931489c09" />

# Setup

Copiamos el proyecto section8 y lo renombramos a section9. En este proyecto en el script sql copiamos los queries usados para crear la tabla authorities y la data ingresada.

# Authorities

En la BD copiamos el script para crear la tabla authorities. Esta tabla tendrá una foreign key con customer tabla. Ahora insertaremos data en esa tabla:

<img width="1918" height="650" alt="imagen" src="https://github.com/user-attachments/assets/897705dc-e09d-4253-b4d9-bb904292bd2d" />

Ingresamos varios roles para el usuario con id 1. Si un usuario no tiene roles tendrá un error 403:

<img width="1918" height="450" alt="imagen" src="https://github.com/user-attachments/assets/3dc35194-98dc-4f50-a11f-85234cd5942a" />

En el paquete model creamos una nueva clase Authority:

<img width="1237" height="600" alt="imagen" src="https://github.com/user-attachments/assets/05b742e6-76f7-423e-a1d5-9f83a8514a5d" />

En la clase Customer tenemos que hacer un cambio para la relación con la tabla Authority. Creamos un campo con un conjunto de authorities. Usamos el tipo EAGER ya que necesitamos que este cargado antes de que la aplicación arranque y no cuando se invoque como es el caso de EAZY:

<img width="1312" height="600" alt="imagen" src="https://github.com/user-attachments/assets/a464d0e3-a4b3-4735-a823-14c1d6973a38" />

Ahora vamos a la clase EazyBankUserDetailsService y modificamos para usar nuestros authorities:

<img width="1642" height="500" alt="imagen" src="https://github.com/user-attachments/assets/5ed50a3d-1aa5-45ce-bb95-1c3289ec784a" />

Iniciamos la App y desde la UI nos logueamos con happy@example.com y password EazyBytes@54321 si hicieramos debug, veríamos que este usuario carga los 4 roles que hemos creado con anterioridad. Sin embargo, a nivel UI no se muestra nada diferente a la pantalla login y si vemos la consola de desarrollo, vemos que hay un error de JSON con los campos authorities:

<img width="1918" height="700" alt="imagen" src="https://github.com/user-attachments/assets/5fc4ccd3-7f3c-49cc-9943-fa5983ab1114" />

Para solucionarlo, vamos a la clase Customer y al campo authorities creado le agregamos la anotación @JsonIgnore:

<img width="1257" height="400" alt="imagen" src="https://github.com/user-attachments/assets/eb16fd34-a6f9-40da-884a-b3249560a43f" />

Probamos de nuevo la UI y debería funcionar:

<img width="1918" height="650" alt="imagen" src="https://github.com/user-attachments/assets/b22a6dde-9266-491c-abb9-b32b03a966d0" />

Desde postman también podemos probar enviando la petición GET a /user y con basic authentication:

<img width="1767" height="500" alt="imagen" src="https://github.com/user-attachments/assets/f310c38d-10a5-411e-a35d-8448618e5c58" />

# Using Authorities for Endpoints 

Modificamos la clase de configuración para el profile default para que se puedan ver los endpoints no con el authenticated sino basado en el rol que tenga. La opción hasAnyAuthority permite asignar mas de un rol a un endpoint especifico:

<img width="1456" height="550" alt="imagen" src="https://github.com/user-attachments/assets/c77f5885-b58e-4bf1-a0f7-1e42bfda73f5" />

Copiamos los mismos cambios en el profile PRD:

<img width="1387" height="550" alt="imagen" src="https://github.com/user-attachments/assets/dd541322-0ad6-4a41-8400-886428317653" />
 
De igual manera en el profile prd modicamos la linea de CORS para que sea con una url de HTTPS que se nos olvido la vez pasada:

<img width="1376" height="400" alt="imagen" src="https://github.com/user-attachments/assets/006828e8-7be7-4377-86c9-0521b36d979a" />

Modificamos el archivo application.properties para que siempre arranque con el profile default. Para nuestros tests locales de la App usamos este profile.

Guardamos y subimos la App. Si desde la UI ingresamos con el usuario de id=1 veremos que podemos acceder a cada uno de los módulos y ver su data:

<img width="1918" height="550" alt="imagen" src="https://github.com/user-attachments/assets/a1b5a763-98ce-4f40-9739-b3b46437f70d" />

<img width="1918" height="550" alt="imagen" src="https://github.com/user-attachments/assets/bd349c48-5eb2-4580-98ed-02e981b428a6" />

Si cerramos sesión e ingresamos con el usuario de id=2 (cualquier contraseña ya que es profile default y no las valida) veremos que podemos ver el dashboard inicial pero en cada uno de los módulos no se ve data. Incluso si abrimos la consola de desarrollador veremos que tenemos el error 403:

<img width="1918" height="700" alt="imagen" src="https://github.com/user-attachments/assets/31d86faf-1ce3-4b82-b92c-b73f1c57cd11" />

<img width="1918" height="700" alt="imagen" src="https://github.com/user-attachments/assets/23cb0e98-9c4c-49ad-bb4a-34eb6dbec962" />

Ahora abrimos Postman e intentamos hacer al endpoint /myAccount?id=1 con el usuario de id=2 en la base de datos en la autenticación y cualquier contraseña. Como resultado tendremos una respuesta con code error 403:

<img width="1341" height="500" alt="imagen" src="https://github.com/user-attachments/assets/631106a0-eef8-40b2-bd53-3ec9f827cec5" />

Si lo hacemos con el usuario id=1 veremos la data exitosamente. Lo mismo podemos probar con los otros endpoints /mybalance?id=1 o /myCards?id=1.

<img width="1321" height="500" alt="imagen" src="https://github.com/user-attachments/assets/40fe835c-5751-4eed-8355-4221444db9e7" />
 
<img width="1316" height="700" alt="imagen" src="https://github.com/user-attachments/assets/09357116-f42b-44de-8efc-8eda39586b7e" />

<img width="1312" height="700" alt="imagen" src="https://github.com/user-attachments/assets/77add7d1-d559-4ba6-8df9-9d60fa38e984" />

También en la clase de configuración de seguridad podríamos usar el método access() el cual permite pasar expresion language de Spring Boot. Algunos ejemplos se muestra en la diapositiva. 

<img width="1406" height="500" alt="imagen" src="https://github.com/user-attachments/assets/ffa75f24-0492-4e71-9771-71ff2b536a5d" />

# Roles

En Spring Boot solemos usar los términos Authority y Role como si fueran uno solo pero existen diferencia entre ambos.

Para el Authority tenemos las características:

* Es un privilegio individual o una accion.
* Restringe el acceso de manera granular.
* Los nombres de Authorities son arbitrarios y pueden ser customizados basados en los requerimientos de negocio.

Para los Roles tenemos las características:

* Es un grupo de privilegios o acciones.
* Restringe el acceso de manera mas general.
* El nombre debe empezar por **ROLE_ prefijo**. Esto ayuda a diferenciar a un rol de un Authority.

Si quisiéramos usar otro prefijo, tendríamos que crear un Bean del tipo GrantedAuthorityDefaults donde indicamos cual seria el prefijo:

<img width="1388" height="450" alt="imagen" src="https://github.com/user-attachments/assets/3adeaa70-eaf8-413a-8116-f16bb8cbf95d" />

Se publica como un método static para que Spring lo publique antes de inicializar Spring Security de las clases de configuración. 

# Using Roles for Security

Borramos los registros de la tabla authorities y creamos unos nuevos roles para el usuario con id = 1. Tener en cuenta que los roles deben llevar el prefijo de ROLE_ para que funcione de acuerdo a lo que se reviso en Spring Security:

<img width="1918" height="450" alt="imagen" src="https://github.com/user-attachments/assets/8721be81-943c-4546-8e5d-c47163c1dc36" />

<img width="1917" height="450" alt="imagen" src="https://github.com/user-attachments/assets/289bf16e-cb1a-4ad3-92e4-bb7f3942116e" />

En la vida real, cuando se crean nuevos usuarios, estos deben crearse con el role que posea menos privilegios. Si se requiere un role avanzado debe contar con las aprobaciones de las respectivas áreas de seguridad y demás. 

Copiamos los queries ejecutados en el script sql que hemos venido trabajando para nuestro proyecto. 

En la clase de configuración de seguridad para el profile default, comentamos las lineas que usamos para los authorities y agregamos ahora las que manejaremos para los roles usando los métodos hasRole() y hasAnyRole() para los respectivos endpoints:

<img width="1402" height="550" alt="imagen" src="https://github.com/user-attachments/assets/5101b48b-3f90-409b-a0b6-aeb0dbad58dc" />

Algo a tener en cuenta, es que el valor String que se pasa en los roles debe ser el de la base de datos sin el prefijo ROLE_ ya que este lo agrega Spring automáticamente, en caso contrario nos genera error. 

Hacemos los mismos cambios para la clase de configuracion del profile PRD:

<img width="1390" height="700" alt="imagen" src="https://github.com/user-attachments/assets/8d78ddaf-9ab1-4607-b1d2-cac648fd1806" />

Subimos la App y desde Postman hacemos un request al endpoint /myCards?id=1 con el usuario john@example.com y cualquier password al trabajar con el profile default y veremos que tenemos como respuesta un error code 403:

<img width="1331" height="500" alt="imagen" src="https://github.com/user-attachments/assets/f49d6553-d004-4f03-80cc-9b29692afdf4" />

Si lo enviamos con el usuario happy@example.com que es el que tiene roles veremos que como respuesta podemos ver la data esperada:

<img width="1313" height="650" alt="imagen" src="https://github.com/user-attachments/assets/d264ffb0-b712-4a80-a61f-4423af6b6681" />
 
Veremos em la consola de Spring Boot los roles del usuario con id = 1:

<img width="1752" height="337" alt="imagen" src="https://github.com/user-attachments/assets/597ec184-71fb-429f-880c-21f6b7be3fa6" />

En general los roles se manejan con los métodos hasRole(), hasAnyRole() y también con el método access() como se manejo con los Authorities.

# Events for Authorization Failed

En ocasiones queremos ver los eventos que nos indican que la autorización ha fallado de manera similar a como lo hicimos con los eventos de autenticación. Para ello, en el paquete events copiamos la clase AuthenticationEvents y la renombramos como AuthorizationEvents. Hacemos los cambios necesarios para el método de esta clase y hacemos un debug a la App colocando un break point en el log.error del método:

<img width="1802" height="430" alt="imagen" src="https://github.com/user-attachments/assets/6cd08db1-e152-4885-9cca-72ae07f1aace" />

Enviamos una petición desde Postman al endpoint /myCards?id=1 con el usuario john@example.com  y debemos ver el error en la consola de salida:

<img width="1855" height="700" alt="imagen" src="https://github.com/user-attachments/assets/0f3081f9-131d-4214-be6b-27bb50f66099" />

Si se quisiera, también se podría colocar un método para mostrar las autorizaciones exitosas pero es poco común hacerlo ya que se llenarían los logs de la aplicación y generarían muchos ruido.

Eso se podría ver en la documentación de Spring Boot en la pagina **spring.io**:

<img width="1912" height="500" alt="imagen" src="https://github.com/user-attachments/assets/d16cd34c-b527-493a-a122-7e6b6a20e4c6" />

Y seleccionando de **projects** la opción de **Spring Security**. En la opción de **Resources** click sobre **Getting Spring Security** y allí seleccionamos la opción **Servlets Applications**:

<img width="1575" height="700" alt="imagen" src="https://github.com/user-attachments/assets/c43d5fae-dbb0-4466-abbd-a2f7bd97f0f9" />

Para luego elegir **Authorization** y finalmente **Authorization Events**. Allí podremos ver la opción que buscamos que es el código para Authorization Granted Events. En este caso, solo aplicaría para el rol de ADMIN. 

<img width="1918" height="700" alt="imagen" src="https://github.com/user-attachments/assets/60dd7cc3-41f4-4c45-bd8b-de6387296ca7" />

<img width="1903" height="700" alt="imagen" src="https://github.com/user-attachments/assets/c4bed5b5-5d1f-445b-afa9-749b172ed4f6" />




