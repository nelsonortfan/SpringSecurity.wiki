# Video 109

En Spring Security podemos asegurar no solo los endpoints sino también los métodos a nivel de las capas de Controller, Service o Repository. Esto es útil para aplicaciones donde la seguridad en producción es importante. Para poder usar estos métodos seguros, debemos usar la anotación @EnableMethodSecurity sobre la clase de main. También es bastante útil en aplicaciones que no sean Web donde no tenemos endpoints pero queremos proteger los métodos. 

Para aplicar las reglas de autorización, se puede usar la invocación por autorización donde se valida si un usuario puede acceder al método basado en su rol o autorities o se puede usar filtro de autorización donde se valida que parámetros recibe y que devuelve el método.

El método @EnableMethodSecurity usa 3 tipos de configuración diferentes para configurar la autorización, pero la mas usada es la que tiene que ver con el parámetro prePostEnabled el cual usa las anotaciones @PreAuthorize y @PostAuthorize. Agregamos la anotación en la clase main para un nuevo proyecto section12 (min 7.49).

# Video 110

En la opción de preauthorize se decide si el usuario es autorizado antes de que se ejecute el método  mientras que en la opción postauthorize se revisa si esta autorizado después de la ejecución. Para filtar los parámetros del método antes de hacer el llamado usamos Prefiltering (diferentes opciones se visualizan en la diapositiva min 1.59, la idea es no usar todas al tiempo). Existen casos donde el postauthorize puede ser usado y es que después de la ejecución del método, se puede devolver un objeto con información del usuario, la cual podemos comparar con quien esta haciendo la invocación y si corresponden se le devuelve la data a retornar, en caso contrario no. El uso de métodos seguros ayuda a que sean mas seguras las aplicaciones criticas no solo a nivel de controllers sino tambien a nivel de entre capas,

# Video 111

En la clase de configuración de seguridad, tomamos el endpoint /myLoans y le quitamos el rol por la opción authenticated() (min 0.18) y hacemos el mismo cambio en la clase de configuración de seguridad de PRD. Vamos ahora a la interfaz LoanRepository y sobre el método agregamos la anotación preauthorize con el rol de User (min 2.05).

Subimos la App, invocamos el endpoint /user con un GET para obtener el token en los Headers desde Postman usando authentication Basic y enviando usuario y password. Luego vamos al endpoint /myLoans?id=1 y en el Header copiamos la clave Authorization con el token copiado para hacer el request. No se elige ninguna opción de autenticación para este endpoint. Se envia la solicitud y debe funcionar.

Ahora volvemos a la interfaz de Repository y le cambios el rol de USER a ROOT. Repetimos el proceso para obtener el token desde postman y repetir la petición y debemos tener un error 403. 

Quitamos ahora la anotación de la interfaz Repository y vamos al LoansController y la agregamos sobre el método getLoanDetails pero en vez de preauthorize usaremos postauthorize (min 5.15). Hacemos un break point sobre la primera linea del método. Ejecutamos la App, corremos postman para obtener el token, hacer de nuevo la petición y vemos que en el debug el método se ejecuta si lo vamos adelantando paso a paso. Liberamos el breakpoint y en postman debemos tener un error 403. 

Si hacemos el mismo ejercicio desde la GUI, veremos que cuando seleccionamos Loans no aparece data y en la consola de desarrollador veremos el error 403. Volvemos a poner el Rol de USER en el controller y si probamos de nuevo en la GUI esta vez si veremos la data.

 