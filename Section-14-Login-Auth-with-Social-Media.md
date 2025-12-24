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


