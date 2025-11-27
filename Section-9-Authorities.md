Video 87

En la BD copiamos el script para crear la tabla authorities (min 0.47). Esta tabla tendrá una foreign key con customer tabla.

Ahora insertaremos data en esa tabla (min 2.18). Ingresamos varios roles para el usuario con id 1. Si un usuario no tiene roles tendrá un error 403.

Copiamos el proyecto section8 y lo renombramos a section9. En este proyecto en el script sql copiamos los queries usados para crear la tabla authorities y la data ingresada (min 3.44).

Video 88

En el paquete model creamos una nueva clase Authority. Los cambios necesarios se ven (min 3.20).

En la clase Customer tenemos que hacer un cambio para la relación con la tabla Authority. Creamos un campo con un conjunto de authorities (min 5.15). Usamos el tipo EAGER ya que necesitamos que este cargado antes de que la aplicación arranque y no cuando se invoque como es el caso de EAZY.

Ahora vamos a la clase EazyBankUserDetailsService y modificamos para usar nuestros authorities (min 7.30).

Iniciamos la App y desde la UI nos logueamos con happy@example.com y password EazyBytes@54321 si hicieramos debug, veríamos que este usuario carga los 4 roles que hemos creado con anterioridad. Sin embargo, a nivel UI no se muestra nada diferente a la pantalla login y si vemos la consola de desarrollo, vemos que hay un error de JSON con los campos authorities.

Para solucionarlo, vamos a la clase Customer y al campo authorities creado le agregamos la anotación @JsonIgnore (min 10.09). Probamos de nuevo la UI y debería funcionar.

Desde postman también podemos probar enviando la petición GET a /user y con basic authentication.

Video 89

Modificamos la clase de configuración para el profile default para que se puedan ver los endpoints no con el authenticated sino basado en el rol que tenga (min 3.16). La opción hasAnyAuthority permite asignar mas de un rol a un endpoint especifico. Copiamos los mismos cambios en el profile PRD (min 4.07). 

De igual manera en el profile prd modicamos la linea de CORS para que sea con una url de HTTPS que se nos olvido la vez pasada (min 4.58). 

Modificamos el archivo application.properties para que siempre arranque con el profile default (min 5.30). Para nuestros tests locales de la App usamos este profile.

Guardamos y subimos la App. Si desde la UI ingresamos con el usuario de id=1 veremos que podemos acceder a cada uno de los módulos y ver su data. Si cerramos sesión e ingresamos con el usuario de id=2 (cualquier contraseña ya que es profile default y no las valida) veremos que podemos ver el dashboard inicial pero en cada uno de los módulos no se ve data. Incluso si abrimos la consola de desarrollador veremos que tenemos el error 403.

Ahora abrimos Postman e intentamos hacer al endpoint /myAccount?id=1 con el usuario de id=2 en la base de datos en la autenticación y cualquier contraseña. Como resultado tendremos una respuesta con code error 403. Si lo hacemos con el usuario id=1 veremos la data exitosamente. Lo mismo podemos probar con los otros endpoints /mybalance?id=1 o /mycard=id=1. 

También en la clase de configuración de seguridad podríamos usar el método access() el cual permite pasar expresion language de Spring Boot. Algunos ejemplos se muestra en la diapositiva (min 10.27). 

Video 90

En Spring Boot solemos usar los términos Authority y Role como si fueran uno solo pero existen diferencia entre ambos.

Para el Authority tenemos las características:

* Es un privilegio individual o una accion.
* Restringe el acceso de manera granular.
* Los nombres de Authorities son arbitrarios y pueden ser customizados basados en los requerimientos de negocio.

Para los Roles tenemos las características:

* Es un grupo de privilegios o acciones.
* Restringe el acceso de manera mas general.
* El nombre debe empezar por **ROLE_ prefijo**. Esto ayuda a diferenciar a un rol de un Authority.

Si quisiéramos usar otro prefijo, tendríamos que crear un Bean del tipo GrantedAuthorityDefaults donde indicamos cual seria el prefijo (min 5.45). Se publica como un método static para que Spring lo publique antes de inicializar Spring Security de las clases de configuración. 






