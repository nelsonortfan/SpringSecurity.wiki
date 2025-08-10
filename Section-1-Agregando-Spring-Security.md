Empezamos creando un proyecto en Spring Boot con las siguientes caracteristicas:

<img width="1918" height="500" alt="1" src="https://github.com/user-attachments/assets/b8c1e66c-07a5-49f6-b3af-be6ba37db126" />

Luego abrimos el archivo pom.xml y agregamos la dependencia de Spring Security:

<img width="1918" height="500" alt="2 agregando dependencia spring Security" src="https://github.com/user-attachments/assets/bb056c60-ad9e-4a8d-baea-c0ca6d5ce5f5" />

Al iniciar la aplicación, veremos que un password se muestra sobre la consola de salida:

<img width="1918" height="500" alt="3 password en consola" src="https://github.com/user-attachments/assets/54a3f69e-a5b9-4e0d-8edd-c3968958f274" />

Si quisieramos acceder a algun endpoint, estaria protegido por default, por lo que accedemos con el usuario **user** y el password mencionado:

<img width="1367" height="457" alt="4 ingreso user y password para API" src="https://github.com/user-attachments/assets/749ac584-6e10-467f-afee-5cf4d599f3bb" />

Si buscamos en todo el proyecto la palabra **SecurityProperti** veremos que es una clase de la libreria de Spring Security. En esta libreria define la clase User donde el password del usuario es creado de manera aleatoria y por eso lo vemos en la consola cuando comienza:

<img width="1918" height="500" alt="clase securityproperties 4a" src="https://github.com/user-attachments/assets/605228ae-e74d-40d8-a1d6-742bc3fa68be" />

<img width="1912" height="500" alt="clase securityproperties 4b" src="https://github.com/user-attachments/assets/084ce797-7139-49b3-8913-30f746bef9ae" />

Sin embargo, no es útil tener un password que cambia cada vez que se reinicie la App, por eso definiremos el password en el archivo application.properties por el momento. 

Para ello vamos a buscar la documentación oficial de la versión de Spring Boot que estamos usando:

<img width="1918" height="500" alt="documentacion 5" src="https://github.com/user-attachments/assets/f28cc23f-18d8-4e6b-abef-7f870f83fa93" />

Seleccionamos la opcion de **Common Application Properties**:

<img width="1918" height="500" alt="documentacion 6" src="https://github.com/user-attachments/assets/d11dc9d1-3087-4ca5-843c-ea69d3b7da53" />

Luego buscamos las propiedades de seguridad:

<img width="1912" height="500" alt="documentacion 7" src="https://github.com/user-attachments/assets/b00e20cd-1adb-4aed-b41a-bee1452d2849" />

Buscamos la opción del password:

<img width="1918" height="500" alt="documentacion 8" src="https://github.com/user-attachments/assets/4954550d-0129-4bac-bf8f-0093c6b193c4" />

Colocamos la propiedad en nuestra aplicacion y le damos el valor de password que queremos y también el usuario con el que queremos loguear:

<img width="1918" height="500" alt="properties 9" src="https://github.com/user-attachments/assets/ab606580-48ec-4f4c-8326-db897c5c8a8d" />

Iniciamos de nuevo la App y esta vez el password no sale en la consola:

<img width="1918" height="500" alt="inicio app 10 sin password autogenerado" src="https://github.com/user-attachments/assets/81525689-ebde-4ab9-8180-d2ebde468378" />

Ingresamos a la App con el usuario User y el password definido y vemos que podemos acceder al endpoint:

<img width="1371" height="436" alt="pantalla con nuestras credenciales 11" src="https://github.com/user-attachments/assets/90a02cad-664d-4846-97c2-deb74b0c2aea" />

<img width="975" height="258" alt="salida 12" src="https://github.com/user-attachments/assets/eab5e503-7288-4921-9d32-561b265d954a" />





