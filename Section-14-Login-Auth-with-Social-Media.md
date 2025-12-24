# Setup

Comenzamos creando un nuevo folder llamado **springsecsection14** y sobre el colocamos el siguiente proyecto creado en Spring Boot con las siguientes características y dependencias:

<img width="1762" height="700" alt="imagen" src="https://github.com/user-attachments/assets/41617440-0511-4bb9-bc69-224db4e55e86" />

Y lo abrimos desde Intellij:

<img width="1905" height="700" alt="imagen" src="https://github.com/user-attachments/assets/9c076c1a-3445-4e90-845a-8647ea348946" />

Creamos un paquete Controller y haremos un endpoint que se pueda consumir vía Web MVC, de ahí la anotación **@Controller**:

<img width="1136" height="511" alt="imagen" src="https://github.com/user-attachments/assets/ed90a400-fb88-4dff-b944-802f2d16097c" />

En el folder **static** del folder **resources**, creamos la siguiente página html:

<img width="1242" height="511" alt="imagen" src="https://github.com/user-attachments/assets/7af4d110-6d6e-4f67-9902-bc14a0735b4f" />

Agregamos las siguientes propiedades para podernos conectar a la App con un usuario y un password que no sean Random:

<img width="1553" height="233" alt="imagen" src="https://github.com/user-attachments/assets/7b6ea019-799d-4637-a611-b3612e133dd6" />

En caso de que no quisiéramos usar esos valores pode default que colocamos, podemos pasar otros a través de Variables de Ambiente con los valores mostrados en el archivo **application.properties**.

Arrancamos la App y vamos a buscar el endpoint para ingresar las credenciales que hemos definido:

<img width="1372" height="483" alt="imagen" src="https://github.com/user-attachments/assets/e7e7b05f-66c2-43e3-b023-e1d4b906d05e" />

Si el login es exitoso, veremos nuestra pagina creada:

<img width="988" height="340" alt="imagen" src="https://github.com/user-attachments/assets/232b8fe9-3322-46ac-b5f9-6a94c100ef0e" />

# Agregando Login con Red Social

Procedemos a crear un nuevo package **config** donde dejaremos nuestra clase de configuración de Seguridad llamada ProjectSecurityConfig donde le decimos que usen el Login que viene por default de Spring Security para autenticarse y le vamos a indicar que va a usar OAuth:

<img width="1301" height="666" alt="imagen" src="https://github.com/user-attachments/assets/9dfc3291-1239-4789-88db-ae44d1ceddef" />

Por ahora hemos habilitado la opción de OAuth pero no le hemos dicho que Servidor de Autenticación va a usar. Para ello debemos conocer que en Spring Security existe una interfaz llamada **ClientRegistrationRepository** usada para OAuth:

<img width="920" height="332" alt="imagen" src="https://github.com/user-attachments/assets/2f7481b7-11ed-4454-bc14-6fff084f0c35" />

Y veremos que una de sus implementaciones es **InMemoryClientRegistrationRepository** la cual se guardan todos los detalles del Servidor de Autenticación en modo del objeto **ClientRegistration** del cual es el atributo **registrations** como se puede apreciar

<img width="1410" height="788" alt="imagen" src="https://github.com/user-attachments/assets/fac4ec18-e6b9-446e-9e72-b44146e61507" />

Por esa razón, creamos por el momento un Bean de este tipo en nuestra clase de configuración de seguridad:

<img width="1286" height="588" alt="imagen" src="https://github.com/user-attachments/assets/174c8d2e-cab8-47c0-a783-ab4de99db6f7" />

Debido a que vamos a usar un Servidor de Red Social para autenticar, podemos buscar dentro de Spring Security la opción **CommonOAuth2Provider** el cual es un Enum con valores ya predefinidos para las diferentes redes sociales:

<img width="1410" height="931" alt="imagen" src="https://github.com/user-attachments/assets/6492127c-cd3f-44e2-8bf8-66d5822f8d1a" />

De cada una de las redes sociales, se ve que se tienen las propiedades necesarias para conectarnos a ellas para que sean nuestros Servidores de Autenticación. 

La idea es usar la que necesitemos, en este caso por ejemplo GitHub, y la invocamos con la ayuda de un método privado en nuestra clase de Seguridad. Para cada red social, definimos un registrationId que puede ser cualquier String que queramos usar para identificar nuestra red social,  vamos a necesitar un **clientId** y un **clientSecret** el cual se configura en cada una de las redes sociales. Por ahora la dejamos vació:

<img width="1277" height="777" alt="imagen" src="https://github.com/user-attachments/assets/a3607d78-e010-4480-a472-3c87ba47bd86" />

Y ahora lo relacionamos con el Bean del ClientRegistrationRepository:

<img width="1272" height="697" alt="imagen" src="https://github.com/user-attachments/assets/f7afd0ab-7ea9-461f-a5fa-0cf8bac085d5" />

Algo a tener en cuenta es que el constructor de InMemoryRegistrationRepository se pueden recibir multiples ClientRegistration de diferentes redes sociales. En este caso solo estamos usando Github, pero podemos agregar también con Google, Facebook, etc y separamos cada uno por coma:

<img width="1367" height="422" alt="imagen" src="https://github.com/user-attachments/assets/4228ddb2-2f9a-4de6-a09f-e72258e491cf" />

Vamos ahora a nuestra cuenta de GitHub para obtener los valores que necesitamos para autenticar con la red social. Vamos a la opción de **Settings** y escogemos la opción de **Developer Settings**:

<img width="1918" height="700" alt="imagen" src="https://github.com/user-attachments/assets/67956b2f-e87d-4909-afc7-88f79a0d6ac0" />

<img width="1917" height="300" alt="imagen" src="https://github.com/user-attachments/assets/0b5eb8ec-4cd0-42a6-a5e3-eaa33a367ba1" />

Seleccionamos la opción OAuth Apps y le damos crear un nuevo OAuth App:

<img width="1573" height="627" alt="imagen" src="https://github.com/user-attachments/assets/f857a690-79d3-4ded-abe3-d57bd24e285c" />

Ingresamos los datos correspondientes usando la url donde esta nuestra pagina de login:

<img width="1416" height="700" alt="imagen" src="https://github.com/user-attachments/assets/96e086f5-9fa8-4693-bd24-87a7ea6ab743" />

Una vez creados, veremos el ClientId el cual usaremos en nuestro código. Generamos el Client Secret (GitHub nos pedirá password de autenticación para confirmar) el cual debe copiarse ya que solo sera visible una vez. Si se pierde debe generarse uno nuevo:

<img width="1605" height="700" alt="imagen" src="https://github.com/user-attachments/assets/1327991f-3442-4a55-a399-dd9cab0b8346" />

Se copian los valores en el código (Hard Code) pero en la vida real estos valores deben ser usados con ayuda de variables de ambiente:

<img width="1283" height="687" alt="imagen" src="https://github.com/user-attachments/assets/de50e09a-8b38-4f81-996b-3e6f0358ec3b" />

Si queremos, actualizamos la información de la App en GitHub con logo y descripción y para que los cambios hechos sean tomados, actualizamos la App:

<img width="1503" height="700" alt="imagen" src="https://github.com/user-attachments/assets/ae4fee1e-14c5-4900-aa03-599e731fa6d7" />

El proceso de configuración para las otras redes sociales puede ser similar. Se debe tener en cuenta que en la red social se deben habilitar los Scopes si aplica que necesita la integración de acuerdo al Enum CommonOauth2Provider, por ejemplo en Facebook se requieren los Scopes de Public_profile y Email:

<img width="1407" height="510" alt="imagen" src="https://github.com/user-attachments/assets/80666b17-177b-4b48-bdc9-80fa0fac36ce" />

Iniciamos la Aplicación en Modo Debug:

<img width="1787" height="450" alt="imagen" src="https://github.com/user-attachments/assets/5dfc5142-94a6-46ba-93b2-b63735fa86dd" />

Vamos a la url de nuestro endpoint asegurado, la cual nos redirige a la pagina de Login y veremos que tenemos la opción de autenticar usando GitHub:

<img width="1573" height="450" alt="imagen" src="https://github.com/user-attachments/assets/b0671423-d0de-4a6b-8ef3-b5f5d1611b47" />

Pero antes de hacer la prueba, vemos que tenemos 2 formas de autenticar, una con la red social y la otra usando las credenciales que hemos creado localmente. Para ver la diferencia, modificamos el Controller de la siguiente manera:

<img width="1252" height="626" alt="imagen" src="https://github.com/user-attachments/assets/7bf64c43-632d-4001-a454-2adfae948f07" />

Iniciamos de nuevo la App en modo Debug y nos conectamos al endpoint. Nos logueamos con las credenciales locales no sin antes haber colocado un breakpoint en el controller:

<img width="1568" height="500" alt="imagen" src="https://github.com/user-attachments/assets/e097d009-b078-4685-8c13-3d9c10f2c86a" />

Al loguearnos, veremos el breakpoint:

<img width="1845" height="700" alt="imagen" src="https://github.com/user-attachments/assets/aff4029d-ff2b-4930-8c11-2631ea499cab" />

Liberamos el breakpoint para que se pueda ver la página:

<img width="992" height="335" alt="imagen" src="https://github.com/user-attachments/assets/fcd429da-8fcc-4efd-8498-c7f84cf1404d" />

Sobre la url, buscamos el endpoint /logout de Spring Security que nos terminara la sesión:

<img width="1187" height="397" alt="imagen" src="https://github.com/user-attachments/assets/8f3dc094-849b-4bc6-81f1-db329208bf2c" />

Confirmamos que si:

<img width="1572" height="500" alt="imagen" src="https://github.com/user-attachments/assets/4e24c711-d90f-4980-b6dd-aaada7b4979b" />

Vamos de nuevo al endpoint de /secure para ir a la pagina de Login y seleccionar esta vez GitHub Login. Nos envía a la pagina de GitHub:

<img width="1562" height="992" alt="imagen" src="https://github.com/user-attachments/assets/2011b283-0cef-4986-927f-7715e24d3f2f" />

Nos logueamos con las credenciales y confirmamos la autorización:

<img width="1550" height="700" alt="imagen" src="https://github.com/user-attachments/assets/9efc791d-5514-4a42-bf6d-9356adf35f42" />

Veremos que en el breakpoint se muestra el uso de OAuth2, junto con el Scope que ofrece GitHub y que esta definido en el Enum de Providers que trabajamos:

<img width="1845" height="700" alt="imagen" src="https://github.com/user-attachments/assets/89e54388-74e6-4eb6-84c6-758c9a335a40" />

Liberamos el breakpoint y debemos ver la pagina:

<img width="857" height="316" alt="imagen" src="https://github.com/user-attachments/assets/93461307-bc65-4d27-84a5-0bbe7b915600" />

# Uso de Red Social con propiedades

Otra forma de hacer la conexión es por medio de propiedades en vez de usar Beans del Client Registration. Sobre la clase de configuración de Seguridad comentamos estos Beans:

<img width="1331" height="895" alt="imagen" src="https://github.com/user-attachments/assets/e0378352-04d8-48da-8811-fd6a92f2ef06" />

Ahora agregamos las siguientes propiedades sobre el archivo **application.properties** donde podemos pasar los valores por variables de entorno o que tome los valores por default que le estamos indicando, los cuales son el clientId y el clientSecret:

<img width="1471" height="371" alt="imagen" src="https://github.com/user-attachments/assets/56d0bd8e-650d-40a3-95ca-3a1e328995ae" />

Iniciamos la App en modo Debug y vamos al endpoint que tenemos asegurado. Nos autenticamos usando GitHub y debe funcionar igual. Vemos en la consola que efectivamente hizo la autenticacion:

<img width="1795" height="485" alt="imagen" src="https://github.com/user-attachments/assets/8c313331-d554-4542-b108-9cf1e348311f" />

Vemos la pagina sin problemas:

<img width="771" height="343" alt="imagen" src="https://github.com/user-attachments/assets/e554317b-cfca-43bf-894e-c9a58cc9e085" />

En la vida real no se usa mucho la autenticación con redes sociales para aplicaciones empresariales ya que solo hacen Autenticación, pero la parte de Autorización no la maneja ya que no tiene los Roles. Es por eso que debemos usar Servidores de Autorización como Keycloak o los que use la empresa.

Finalmente, vamos a GitHub y nos ubicamos sobre la App creada. Seleccionamos la opción Advanced:

<img width="1640" height="500" alt="imagen" src="https://github.com/user-attachments/assets/f8e652ae-689a-445a-9678-c5fbc7bdcdd4" />

Damos click en la opción para eliminar la Aplicación:

<img width="1627" height="450" alt="imagen" src="https://github.com/user-attachments/assets/29a53908-0f89-4c3e-87c3-a503ba243281" />

Confirmamos la eliminación:

<img width="576" height="353" alt="imagen" src="https://github.com/user-attachments/assets/9da82ec9-e64d-4391-8101-a0343959d69e" />



