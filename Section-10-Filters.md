# Filters

Spring Security cuenta con cerca de 20 filters que evalúan la petición y se envían entre ellas las peticiones en forma de cadena.

Podemos en la clase principal habilitar el **@EnableWebSecurity** y en el archivo properties el nivel de logs para ver los filtros usados, lo cual solo es recomendado para ambientes no productivos:

<img width="1212" height="402" alt="imagen" src="https://github.com/user-attachments/assets/ff9f5d2b-deda-48ba-973e-a2991c54d0bf" />

<img width="1765" height="622" alt="imagen" src="https://github.com/user-attachments/assets/3ad16d9d-8210-41aa-98dc-50f424efb5e9" />

Copiamos el proyecto anterior, lo renombramos a section10. Lo iniciamos y desde Postman enviamos la petición /user con el método Get después de habilitar la anotación WebSecurity veremos en la consola los filtros usados.

<img width="1313" height="697" alt="imagen" src="https://github.com/user-attachments/assets/c3547667-31fb-4dc9-8f40-9f4b557b7133" />

<img width="782" height="892" alt="imagen" src="https://github.com/user-attachments/assets/b6611eab-04e1-4419-8072-0e09930452cb" />

<img width="1780" height="893" alt="imagen" src="https://github.com/user-attachments/assets/47f12b1a-7796-4747-8e7d-bf8a612a7bb3" />

# Implementación de Filters

Para crear los filtros personalizados, se puede hacer extendiendo una de las siguientes opciones:

1. La interfaz Filter de Jakarta
1. La clase GenericFilterBean, que hereda de Filter
1. La clase OncePerRequestFilter, en la que el filtro se ejecuta una sola vez.

En todas ellas se tiene el método doFilter, que recibe un request, un response y devuelve lo mismo a otro Filter a través del **Chain**.

Adicional, en la clase configuración de Seguridad se puede agregar los filters con ayuda de los métodos **addFilterBefore()**, **addFilterAfter()** y **addFilterAt()**.

# Filter addFilterBefore()

Vamos a agregar un filter antes de la autenticación para validar que el email no tenga la palabra **test**:

<img width="1468" height="590" alt="imagen" src="https://github.com/user-attachments/assets/a07f4ef7-e8e0-4809-9aa1-c902aa975fb1" />

Para eso usaremos la opción **addFilterBefore**. El orden mostrado en la consola es random pero va antes de la autenticacion.

En el paquete filter creamos la clase   e implementa la interfaz Filter. Sobreescribimos el método doFilter (Se usa substring(6) por la palabra "basic "). 

<img width="1457" height="920" alt="imagen" src="https://github.com/user-attachments/assets/0f42fff6-db3b-4b35-a943-4f70df53f5d4" />

En la clase ProjecySecurityConfig agregamos el filter: 

<img width="1482" height="580" alt="imagen" src="https://github.com/user-attachments/assets/3c19464b-6f54-49b5-8f20-5bbeabecc865" />

Ponemos un breakpoint en el método doFilter en la primera linea del método:

<img width="1317" height="252" alt="imagen" src="https://github.com/user-attachments/assets/b999ff85-206f-4a4a-b3b6-52d009a73f81" />

Desde Postman enviamos la petición Get al endpoint /user con el email happy@example.com. Vamos mirando paso a paso que funciona:

<img width="1802" height="641" alt="imagen" src="https://github.com/user-attachments/assets/431377d7-8e10-4ade-b389-5517dc10e4a4" />

<img width="1847" height="382" alt="imagen" src="https://github.com/user-attachments/assets/3738a480-b7c5-4663-9839-4c72d0bff35a" />

<img width="1317" height="711" alt="imagen" src="https://github.com/user-attachments/assets/e6722506-72ac-407e-b69b-9e312dd7011d" />

Luego enviamos otra petición con el usuario happytest@example.com y si liberamos el breakpoint tendremos un error 400 por el BADREQUEST en el método doFilter:

<img width="1332" height="567" alt="imagen" src="https://github.com/user-attachments/assets/1c2ebef2-d9d9-481d-90ec-cbcb837e31c8" />

# Filter addFilterAfter()

Tendremos otro caso donde en nuestro filtro agregamos un log si es exitoso. Esta vez usaremos addFilterAfter:

<img width="1483" height="593" alt="imagen" src="https://github.com/user-attachments/assets/409ecf5a-1100-44d0-b88d-1730e9fe92d1" />

Creamos la clase AuthoritiesLoggingAfterFilter que implemente la interfaz Filter. Implementamos el método doFilter. Le agregamos a la clase la anotación **@Slf4j**:

<img width="1325" height="698" alt="imagen" src="https://github.com/user-attachments/assets/9b8a360d-41c1-4954-a762-e34bb5270557" />

En la clase ProjectSecurityConfig agregamos el filter con addFilterAfter:

<img width="1315" height="438" alt="imagen" src="https://github.com/user-attachments/assets/68b667d2-b1f6-422d-87aa-0032d7e286e9" />

Subimos la App, hacemos la prueba desde Postman igual que el filtro anterior con happy@example.com y en la consola debemos ver el log. Si miramos el inicio de la consola, veremos los filters que aplican y el que creamos debe estar después del BasicAuthentication:

<img width="596" height="812" alt="imagen" src="https://github.com/user-attachments/assets/953a981d-dc77-4814-8a53-d57e7c6a5981" />

<img width="1787" height="386" alt="imagen" src="https://github.com/user-attachments/assets/8f3e10cb-057e-42ea-886b-682b65b5fbcb" />


# Filter addFilterAt()

El siguiente método que tenemos para añadir filters es addFilterAt() el cual se ejecuta al mismo tiempo que el filtro que vayamos a tomar de referencia. Sin embargo, hay que tener en cuenta que Spring Security no garantiza cual filtro se ejecuta primero, si el de referencia o el que creamos ya que son ejecutados aleatoriamente. Por esta razón casi no se recomienda su uso a menos que la lógica del negocio no le interese cual filter se ejecute primero:

<img width="1447" height="660" alt="imagen" src="https://github.com/user-attachments/assets/d0f7da9b-7b96-4eda-bc59-cf6be297704e" />

Vamos a crear una nueva clase como filter llamada AuthoritiesLoggingAtFilter que implemente Filter y escribimos la lógica para el método doFilter(). Le agregamos a la clase la anotación @Sfl4j. Este filter solo tendrá como lógica un logging ya que no queremos ninguna dependencia que nos pueda afectar la lógica, eso es solo para efectos mostrar como funciona este método:

<img width="1303" height="518" alt="imagen" src="https://github.com/user-attachments/assets/12ced4ae-c531-4099-b43a-70492b8a568a" />

Agregamos el filter a la clase de configuración de seguridad:

<img width="1300" height="405" alt="imagen" src="https://github.com/user-attachments/assets/aedec131-4403-42f7-b827-7c35651621da" />

Copiamos los cambios de los filters que hemos hecho en la clase de configuración de seguridad default y los pegamos en la clase de seguridad de PRD:

<img width="1283" height="538" alt="imagen" src="https://github.com/user-attachments/assets/324b4f90-2810-4012-affc-b13ae37ed9c0" />

Hacemos un breakpoint en el log() del método del filter que hemos creado. Hacemos debug a la App y desde Postman enviamos una petición al mismo endpoint que hemos venido trabajando:

<img width="1293" height="497" alt="imagen" src="https://github.com/user-attachments/assets/4e8f4808-485f-41f0-8900-2ba7ccbb5de1" />

Veremos que en la consola se ve el mensaje del log si ejecutamos el siguiente paso:

<img width="1773" height="507" alt="imagen" src="https://github.com/user-attachments/assets/c7657f5d-c95d-4f1b-aa3f-7125e04b2690" />

<img width="1307" height="630" alt="imagen" src="https://github.com/user-attachments/assets/6d4af5bb-64e3-4d44-87b1-9461456ca817" />

Liberamos el breakpoint y veremos que en la petición de Postman tenemos una respuesta exitosa pero no devuelve data:

<img width="686" height="852" alt="imagen" src="https://github.com/user-attachments/assets/3f1b1ed5-bb06-47d2-98ef-3eab452e1d98" />

<img width="1340" height="607" alt="imagen" src="https://github.com/user-attachments/assets/079b19fc-c833-4ff6-8e03-f808ffa362f2" />

Comentamos la adición del filtro:

<img width="1306" height="323" alt="imagen" src="https://github.com/user-attachments/assets/d0985ef5-2219-4604-a217-3f94ff216841" />

Veremos la respuesta con data exitosa:

<img width="1307" height="677" alt="imagen" src="https://github.com/user-attachments/assets/a09e8bc6-1d94-44ed-ae32-f17b9cea8540" />






