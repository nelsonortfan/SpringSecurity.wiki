# Introducción

En Spring Security podemos asegurar no solo los endpoints sino también los métodos a nivel de las capas de Controller, Service o Repository. Esto es útil para aplicaciones donde la seguridad en producción es importante. Para poder usar estos métodos seguros, debemos usar la anotación @EnableMethodSecurity sobre la clase de main. También es bastante útil en aplicaciones que no sean Web donde no tenemos endpoints pero queremos proteger los métodos. 

Para aplicar las reglas de autorización, se puede usar la invocación por autorización donde se valida si un usuario puede acceder al método basado en su rol o autorities o se puede usar filtro de autorización donde se valida que parámetros recibe y que devuelve el método.

El método @EnableMethodSecurity usa 3 tipos de configuración diferentes para configurar la autorización, pero la mas usada es la que tiene que ver con el parámetro prePostEnabled el cual usa las anotaciones **@PreAuthorize** y **@PostAuthorize**. Agregamos la anotación en la clase main para un nuevo proyecto section12:

<img width="1657" height="580" alt="imagen" src="https://github.com/user-attachments/assets/e695b4b4-f0cb-46c7-83dd-c43c3bac9aa4" />


# Métodos:

En la opción de preauthorize se decide si el usuario es autorizado antes de que se ejecute el método  mientras que en la opción postauthorize se revisa si esta autorizado después de la ejecución. Para filtar los parámetros del método antes de hacer el llamado usamos Prefiltering (diferentes opciones se visualizan en la diapositiva, la idea es no usar todas al tiempo):

<img width="1488" height="700" alt="imagen" src="https://github.com/user-attachments/assets/12771a5e-92e0-47b1-8d11-c3f56d2c7574" />

Existen casos donde el postauthorize puede ser usado y es que después de la ejecución del método, se puede devolver un objeto con información del usuario, la cual podemos comparar con quien esta haciendo la invocación y si corresponden se le devuelve la data a retornar, en caso contrario no. El uso de métodos seguros ayuda a que sean mas seguras las aplicaciones criticas no solo a nivel de controllers sino también a nivel de entre capas,

# Pruebas @PreAuthorize y @PostAuthorize

En la clase de configuración de seguridad, tomamos el endpoint /myLoans y le quitamos el rol por la opción authenticated():

<img width="1291" height="406" alt="imagen" src="https://github.com/user-attachments/assets/7d018392-e7be-40f7-9812-8cf5b0206ab3" />

Y hacemos el mismo cambio en la clase de configuración de seguridad de PRD:

<img width="1286" height="518" alt="imagen" src="https://github.com/user-attachments/assets/d28dd8f2-dd99-42d4-9856-054e5ac9ed37" />

Vamos ahora a la interfaz LoanRepository y sobre el método agregamos la anotación preauthorize con el rol de User:

<img width="826" height="511" alt="imagen" src="https://github.com/user-attachments/assets/eb25bc8b-1d31-49e0-a8d6-b758101845e4" />

Subimos la App, invocamos el endpoint /user con un GET para obtener el token en los Headers desde Postman usando authentication Basic y enviando usuario y password:

<img width="1318" height="878" alt="imagen" src="https://github.com/user-attachments/assets/9e432ba6-75e0-4d3d-a985-d36673839b8c" />

Luego vamos al endpoint /myLoans?id=1 y en el Header copiamos la clave Authorization con el token copiado para hacer el request. No se elige ninguna opción de autenticación para este endpoint. Se envia la solicitud y debe funcionar:

<img width="1337" height="906" alt="imagen" src="https://github.com/user-attachments/assets/7c6d96b0-7673-4669-a5e6-84c75b936a06" />

Ahora volvemos a la interfaz de Repository y le cambios el rol de USER a ROOT:

<img width="815" height="400" alt="imagen" src="https://github.com/user-attachments/assets/f990ed62-0fea-47b5-9701-73dfa155f891" />

Repetimos el proceso para obtener el token desde postman y repetir la petición y debemos tener un error 403:

<img width="1305" height="947" alt="imagen" src="https://github.com/user-attachments/assets/5d1aca98-e233-4650-9727-83285d05903e" />

Veremos el error tambien en la consola del backend:

<img width="1752" height="480" alt="imagen" src="https://github.com/user-attachments/assets/0f986498-9550-4190-b90d-85abb8ae7e51" />

Quitamos ahora la anotación de la interfaz Repository y vamos al LoansController y la agregamos sobre el método getLoanDetails pero en vez de preauthorize usaremos postauthorize. Hacemos un break point sobre la primera linea del método:

<img width="967" height="650" alt="imagen" src="https://github.com/user-attachments/assets/18ea466b-2cf2-4e1e-ad25-022c2c5e5fbe" />

Ejecutamos la App en modo Debug, corremos postman para obtener el token, hacer de nuevo la petición y vemos que en el debug el método se ejecuta si lo vamos adelantando paso a paso:

<img width="1762" height="943" alt="imagen" src="https://github.com/user-attachments/assets/ad15e94f-f910-4922-b3d2-ad361868f8b3" />

Luego de ver el id=1 damos los siguientes pasos hasta ver que se tiene un array de tamaño 4 para los Loans:

<img width="1782" height="957" alt="imagen" src="https://github.com/user-attachments/assets/b9769692-79ed-45a6-a3f9-521c4cae0ef9" />

Continuamos paso a paso con el botón **Step Over**:

<img width="1776" height="693" alt="imagen" src="https://github.com/user-attachments/assets/f08b20ce-6135-417d-942d-741d825cc155" />

Finalizamos el programa con el botón **Resume Program**. Liberamos el breakpoint (con el botón **Mute Breakpoints**) y en postman debemos tener un error 403:

<img width="1312" height="883" alt="imagen" src="https://github.com/user-attachments/assets/d911e33a-b8ad-49c2-8629-90cf75c13b57" />

Y vemos la consola:

<img width="1757" height="586" alt="imagen" src="https://github.com/user-attachments/assets/a35355a9-9494-4ed1-8309-108bec5d3f84" />

Si hacemos el mismo ejercicio desde la GUI, veremos que cuando seleccionamos Loans no aparece data y en la consola de desarrollador veremos el error 403:

<img width="1681" height="957" alt="imagen" src="https://github.com/user-attachments/assets/1acf8aba-0a64-4d37-a3c2-c9ecc212339f" />

Volvemos a poner el Rol de USER en el controller:

<img width="935" height="495" alt="imagen" src="https://github.com/user-attachments/assets/f144811b-c0dc-474f-be99-eb534d93bfa5" />

Y si probamos de nuevo en la GUI esta vez si veremos la data:

<img width="1707" height="957" alt="imagen" src="https://github.com/user-attachments/assets/5e6e1caf-2a61-4d2b-a027-469423bab6c7" />

# Filtering Authorization en Métodos

Ahora veremos lo que es Filtering Authorization. Para filtrar los parámetros antes de llamar el método usamos la anotación PreFilter. En ella nos debemos asegurar que el objeto filterObject debe ser del tipo de la interfaz Collection:

<img width="1482" height="822" alt="imagen" src="https://github.com/user-attachments/assets/94bba47e-8f05-4538-99cc-6ae74d8dc6b1" />

También podemos tener la anotación @PostFilter para validar el parámetro que se devuelve por parte del método:

<img width="1487" height="822" alt="imagen" src="https://github.com/user-attachments/assets/7c4ee279-2ff8-4b90-a9de-28787e37361a" />

# Pruebas @PreFilter

Para ver una prueba de la anotación PreFilter, abrimos la clase ContactController y modificamos el endpoint /contact primero modificando el parámetro de entrada, creando un List<Contact>. Modificamos el resto del método para que obtenga el primer contacto de la lista y pueda al final guardarlo:

<img width="973" height="661" alt="imagen" src="https://github.com/user-attachments/assets/ee8c37c6-d7ca-45f5-a47d-a5df573794c8" />

Sobre el método agregamos la anotación @PreFilter y dentro de los parámetros invocamos el filterObject que accedera al campo contactName del Entity Contact que estamos trabajando y del cual es la lista de entrada y el tipo de dato que se retorna. Le hacemos un breakpoint a la primera linea del método:

<img width="977" height="520" alt="imagen" src="https://github.com/user-attachments/assets/6c330873-5a6f-49c1-908a-3b91eb3eb9fc" />

En la parte de UI, abrimos la clase dashboard.service.ts y vamos a modificar el método saveMessage ya que vamos a enviar una lista de Contacts, que en realidad es convertir el Contact que teníamos en un array:

<img width="1342" height="313" alt="imagen" src="https://github.com/user-attachments/assets/f2d9b4fb-8686-4166-8cdb-12eba1ca7b96" />

Subimos la App y la UI, y desde la UI en el endpoint /contact llenamos los datos colocando en el primer campo el valor de "Test":

<img width="1582" height="830" alt="imagen" src="https://github.com/user-attachments/assets/0f808ebe-7b2d-41fa-8ee0-b220a8795c93" />

Le damos click en enviar al formulario y veremos el breakpoint en el backend. Veremos que se ve en el debug que el size del array es 0 a pesar de que se envia la data y esto es por la condición que tiene el PreFilter. No veremos ningún cambio en la UI.

<img width="1917" height="828" alt="imagen" src="https://github.com/user-attachments/assets/0f9cfc9a-420d-4ccd-93ed-39e6e1de7486" />

Cambiamos el valor de Test en el form de la UI y volvemos a enviar la data, esta vez veremos que el size es igual a 1 en el backend y veremos un mensaje de confirmación en la UI:

<img width="1843" height="838" alt="imagen" src="https://github.com/user-attachments/assets/826b3fb0-7ba6-415f-8f35-e8e8f9dae5a7" />

<img width="1918" height="905" alt="imagen" src="https://github.com/user-attachments/assets/0c3bb01f-b3f4-445a-8551-c10b539b658b" />

**Nota:** Toca limpiar la consola de desarrollador al enviar la segunda peticion para que no queden errores y se tome la peticion desde el navegador con los datos enviados.

Abrimos Postman y con petición POST hacia el endpoint /contact con la data:

<img width="1317" height="923" alt="imagen" src="https://github.com/user-attachments/assets/1e4a81cd-2e67-4c4e-b669-3428f33adccb" />

Y veremos que el size es igual a 1 en el breakpoint:

<img width="1842" height="933" alt="imagen" src="https://github.com/user-attachments/assets/ef942369-09c4-4318-b5d4-50186a624ae8" />

Si liberamos el breakpoint (botón Resume Program) tendremos respuesta exitosa en nuestro request de Postman:

<img width="1316" height="782" alt="imagen" src="https://github.com/user-attachments/assets/aba4bf43-74e5-447d-9cdf-942c46c8ae7c" />

Si modificamos el request con el nombre "Test": 

<img width="1325" height="802" alt="imagen" src="https://github.com/user-attachments/assets/c55f5914-b488-4cbf-a88d-663449c158a5" />

Veremos que el size es 0:

<img width="1846" height="801" alt="imagen" src="https://github.com/user-attachments/assets/529b940b-ee70-42b6-8971-ff270ac9c0c8" />

Y si liberamos tendremos respuesta 200 pero sin data de respuesta:

<img width="1322" height="712" alt="imagen" src="https://github.com/user-attachments/assets/df603b83-825c-44f0-8e11-6be44b13d4ff" />

# Pruebas @PostFilter

Sobre la clase ContactController tomamos el método del @PreFilter y le copiamos la anotación @PostFilter con las mismas características. Comentamos el @PreFilter. Hacer los cambios para esta prueba que devolverá un Array:

<img width="1012" height="536" alt="imagen" src="https://github.com/user-attachments/assets/bdab2949-f5c1-4422-b468-6812a0d86059" />

Si desde Postman enviamos la petición Post /contact con un contactName valido funcionara:

<img width="1777" height="700" alt="imagen" src="https://github.com/user-attachments/assets/35aaebf8-0cb5-44f7-b673-50289f0b78f0" />

<img width="1317" height="813" alt="imagen" src="https://github.com/user-attachments/assets/d9eac4ca-2ec6-41f3-bc05-8d2d0d6c6f59" />

Si le colocamos solo la palabra "Test" dará código 200 pero devolverá vació:

<img width="1320" height="807" alt="imagen" src="https://github.com/user-attachments/assets/b5416013-bd5d-4667-ad3d-dd93424b4077" />

<img width="1848" height="870" alt="imagen" src="https://github.com/user-attachments/assets/7b81d07b-8363-46ce-9bb1-dd47f2885d19" />

<img width="1312" height="671" alt="imagen" src="https://github.com/user-attachments/assets/942a63ac-44e1-43fa-9cc2-14b16d3c8bbc" />
 
Para probarlo desde la UI, abrimos la clase contact.component.ts. Dado que ahora estamos trabajando con un Array de Contacts, creamos un array. Modificamos el resto del método para que del Array pasemos de nuevo al model de Contact para verlo en la GUI:

<img width="893" height="797" alt="imagen" src="https://github.com/user-attachments/assets/c340253f-0998-48b5-91c4-dd77dc2672b3" />

Enviamos desde la UI un test con el usuario "Test" y veremos que refresca pero no confirma nada:

<img width="1918" height="800" alt="imagen" src="https://github.com/user-attachments/assets/24ebfcdf-17f4-41ba-b3eb-07b930eed9bf" />

Vemos la petición enviada:

<img width="1918" height="800" alt="imagen" src="https://github.com/user-attachments/assets/7fcae620-7102-4ee0-8c44-e7823e7703a4" />

Vemos la respuesta vacía:

<img width="1918" height="821" alt="imagen" src="https://github.com/user-attachments/assets/8b237c92-be27-4d52-8768-9013909b15ee" />

Cambiamos luego a otro usuario con nombre diferente y veremos que guarda exitosamente:

<img width="1918" height="883" alt="imagen" src="https://github.com/user-attachments/assets/96a65fed-74fb-4418-aa6a-ad870e0562db" />

La respuesta no es vacía en este caso:

<img width="1566" height="700" alt="imagen" src="https://github.com/user-attachments/assets/2bcb0c10-87f5-46c1-a095-130e38212ad1" />

