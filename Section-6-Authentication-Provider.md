Hasta este momento hemos usado la clase DaoAuthProvider para autenticar a los usuarios. Sin embargo, existirán escenarios donde la autenticación no se hace solo con usuario y password, puede ser con la OAUTH2, JAAS entre otros, por lo que necesitamos crear nuestro propio Authentication Provider. 
Dado que podemos tener varios Authentication Providers, será el Provider Manager quien decida cual usar basado en los Spring Security Filters. El Provider Manager es una implementación del Authentication Manager.

<img width="1581" height="890" alt="imagen" src="https://github.com/user-attachments/assets/a8d82d9d-2552-4a00-9ceb-a3bce1fc860c" />

Hasta el momento hemos visto que DaoAuthProvider se basa en clases o interfaces como UserDetailsService o en nuestras propias implementaciones como EazybankUserDetailsService para cargar los detalles del usuario. Es el DaoAuthProvider quien compara la información para autenticar o no.
Pueden existir restricciones de autenticación que sea para personas > 18 o para personas de ciertos países y en estos casos el DaoAuthProvider no serviría por default. Tenemos que implementar el nuestro para estos requerimientos.

En Spring Security se tiene la interfaz AuthenticationProvider con 2 metodos: authenticate y supports. El primero es para la lógica de la autenticación, el cual recibe un objeto del tipo Authentication que contiene usuario, password, etc. En nuestro caso la clase por default que usamos para ello es DaoAuthenticationProvider quien extiende a su vez la clase AbstractUserDetailsAuthenticationProvider. El segundo método, supports, nos define que tipo ded Authentication vamos a usar o soportar. El que estamos usando en el DAO es del tipo UsernamePasswordAuthenticationToken. Para ver los diferentes tipos, podemos ir a la interfaz Authentication se Spring Security y veremos los diferentes tipos de clases que implementan los distintos tipos como la clase UsernamePasswordAuthenticationToken con base en el tipo serán llamadas estas clases por el Provider Manager.

En general el método supports es el que nos conectara con la clase que manejara el tipo de Authentication a usar. 

## Proyecto

Copiamos el proyecto anterior y lo renombramos a section6. Dentro del paquete config, creamos la clase EazyBankUsernamePwdAuthenticationProvider con la anotacion @Component que nos permitirá crear nuestro propio Bean para usarlo como Authentication Provider:

<img width="1916" height="500" alt="imagen" src="https://github.com/user-attachments/assets/512f2405-b2ac-46df-9e40-df56800fe3d6" />

En la lógica del método supports usaremos la misma que tiene la clase AbstractUserDetailsAuthenticationProvider ya que usaremos usuario y password. En otros casos puede cambiar la lógica para necesidades como OAuth2.

Para el método **authenticate**, podríamos usar por recomendación de Spring Security la clase que hemos implementado EazyBankUserDetailsService, pero por simplicidad no lo haremos y en su lugar lo haremos con **UserDetailsService**. Para ello lo inyectaremos en el constructor y por ende usaremos la anotación **@RequiredArgsConstructor** sobre la clase:

<img width="1910" height="700" alt="imagen" src="https://github.com/user-attachments/assets/94a946e4-5d7a-4aff-b8fe-2c42523f0d5a" />

Subir la base de datos y ejecutar la aplicación, hacer la autenticación para ver uno de los endpoints y debe funcionar.

## Configuraciones de seguridad en los ambientes basadas en Spring Profile

En la vida real, los proyectos se manejan por ambientes, como PRD para usuarios finales y los ambientes QAT, IST, DEV (lower environments) para los QAs, Developers, Business Analists. En los ambientes bajos se requieren condiciones de autenticación menos exigentes que en PRD por lo que aprovecharemos los Profiles que brinda Spring Boot para manejar este tema. 

Para ello, creamos el siguiente archivo de properties con el nombre de prod para que maneje ese profile:

<img width="1907" height="500" alt="imagen" src="https://github.com/user-attachments/assets/a9946aaf-f156-4695-83f9-dec0c0474d1f" />

Y en el archivo que teniamos inicialmente hacemos las siguientes modificaciones en el manejo del perfil:

<img width="1907" height="500" alt="imagen" src="https://github.com/user-attachments/assets/5c39014e-46fc-4865-8025-7ca71b08ea1a" />

En el paquete config, copiamos la clase que hemos creado y la renombramos agregando la palabra Prd. Adicional le agregamos la anotación para manejar del profile de PRD:

<img width="1913" height="450" alt="imagen" src="https://github.com/user-attachments/assets/e280959f-50e3-4c4f-b950-5d73fed7068d" />

De manera similar agregamos la misma anotación de profile para la clase inicial que teníamos pero le colocamos la condición para que sea para ambientes diferentes de PRD y le cambiamos la forma de autenticación para que pueda ingresar con cualquier password:

<img width="1912" height="450" alt="imagen" src="https://github.com/user-attachments/assets/7dc68875-dc0e-403f-8f54-18138828da1e" />

Activamos el profile por medio de una variable de ambiente:

<img width="1605" height="600" alt="imagen" src="https://github.com/user-attachments/assets/f4a36780-f1b0-4ec3-80e4-171563d4bdc6" />

Iniciamos la aplicacion y al arrancar con el perfil default, vemos que si colocamos el usuario pero un password que no sea el de la BD, nos deja pasar a ver el endpoint:

<img width="1420" height="400" alt="imagen" src="https://github.com/user-attachments/assets/b3b31aab-8f68-4691-8c1b-d30f9d3a48f4" />


<img width="1602" height="250" alt="imagen" src="https://github.com/user-attachments/assets/72627198-2c81-415f-9799-840792f077e7" />

De esta manera vemos que para ambientes bajos no pone restricciones con el password que sea igual al de la BD.

Reiniciamos la App pero esta vez colocamos el profile de PRD:

<img width="1597" height="500" alt="imagen" src="https://github.com/user-attachments/assets/df697891-59e5-4d03-b19f-da52cd746d3d" />

Y modificamos el archivo application.properties:

<img width="1918" height="400" alt="imagen" src="https://github.com/user-attachments/assets/892c0dbe-c2d0-4a8d-a2ab-b3a461de9624" />

Iniciamos la aplicacion para ver el profile:

<img width="1850" height="400" alt="imagen" src="https://github.com/user-attachments/assets/95eab5ec-0230-4277-ab6f-fd60a0f2682b" />

Si intentamos esta vez mirar el endpoint e ingresamos un password erroneo nos mostrara error:

<img width="1572" height="450" alt="imagen" src="https://github.com/user-attachments/assets/aff0e562-55fb-4e39-9aac-df9158661d85" />

Debemos ingresar el password correcto:

<img width="1595" height="250" alt="imagen" src="https://github.com/user-attachments/assets/38c6e020-62db-4bda-807c-109cdb85ac08" />






