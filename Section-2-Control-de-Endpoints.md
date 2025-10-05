En Spring x default se maneja para seguridad la clase **SpringBootWebSecurityConfiguration** y en ella el método **defaultSecurityFilterChain** en la cual por medio de una expresión lambda que todo request que vaya a la App sea autenticada, con la pagina de Login y con la autenticación básica de usuario y password. Sobreescribimos exta para nuestra App y nuestras necesidades. 

Crearemos unos endpoints básicos, de los cuales unos tendrán permiso para todo el mundo y otros requieren que el usuario este autenticado. En la clase que creamos en el paquete configuración, sobrescribimos el método mencionado de la siguiente forma:

 
<img width="1918" height="500" alt="base_0" src="https://github.com/user-attachments/assets/05fc4d4e-a790-4f81-a3ef-22162903601e" />

Ejemplos de estos endpoints creados son:

<img width="1918" height="500" alt="base_1" src="https://github.com/user-attachments/assets/e4640942-b053-497f-9b4c-742b10cb1867" />

<img width="1918" height="500" alt="base_2" src="https://github.com/user-attachments/assets/341a0b3d-f31a-4263-8531-8d59dbce2249" />

Si arrancamos la App, Spring Boot por default nos pedirá credenciales para los endpoints que necesitan autenticación:

<img width="1918" height="400" alt="base_3" src="https://github.com/user-attachments/assets/7931dd22-78ce-4223-a0b9-69ba180187c2" />

Después de ingresar las credenciales, tendremos:

<img width="1918" height="300" alt="base_4" src="https://github.com/user-attachments/assets/a3aab150-3935-49c0-9da5-5885745b3687" />

También podemos acceder a estos endpoints por medio de Postman. Abrimos y creamos una Collection para la prueba y en un request podemos por medio de Script, definir el protocolo, el server y el puerto:

<img width="1918" height="500" alt="Postman 1" src="https://github.com/user-attachments/assets/e9e54f1e-469b-4d4e-9759-13830b413374" />

Dado que se necesita autenticación, para este caso iremos a la pestaña **Authorization** donde seleccionamos la opción de **Basic Auth** y colocamos las credenciales:

<img width="1918" height="500" alt="Postman 2" src="https://github.com/user-attachments/assets/ca406c41-7f1b-486f-93e4-fa665f8b6a93" />

Al enviar la petición, tendremos la respuesta:

<img width="1918" height="500" alt="Postman 3" src="https://github.com/user-attachments/assets/eb23d92d-6499-41c0-ad9e-a82f1e92b16e" />

Otra forma de crear la petición, es tomando la url como una variable que aplique a toda la collection:

<img width="1918" height="500" alt="Postman 4" src="https://github.com/user-attachments/assets/b5cdcaed-32e0-49da-af85-567367cfacea" />

<img width="1918" height="500" alt="Postman 5" src="https://github.com/user-attachments/assets/687f2838-0de6-4632-b160-389aaac412e7" />

Al enviar la petición de esta manera, veremos que tendremos acceso:

<img width="1918" height="500" alt="Postman 6" src="https://github.com/user-attachments/assets/64b27db9-1263-470e-8d9a-7bd7eaefdf65" />

También podemos ver que para los endpoints que son libres, no se requiere autenticación:

<img width="1918" height="500" alt="Postman 7" src="https://github.com/user-attachments/assets/4c4976f1-f085-49ab-8006-274d47c974c2" />

Veremos la respuesta:

<img width="1918" height="500" alt="Postman 8" src="https://github.com/user-attachments/assets/62fb4c39-2cea-4971-9ab3-c89da4e16e53" />
