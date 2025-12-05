# Filters

Spring Security cuenta con cerca de 20 filters que evalúan la petición y se envían entre ellas las peticiones en forma de cadena.

Podemos en la clase principal habilitar el **WebSecurity** y en el archivo properties el nivel de logs para ver los filtros usados, lo cual solo es recomendado para ambientes no productivos.

Copiamos el proyecto anterior, lo renombramos a section10. Lo iniciamos y desde Postman enviamos la petición /user con el método Get después de habilitar la anotación WebSecurity veremos en la consola los filtros usados.

# Video 94

Para crear los filtros personalizados, se puede hacer extendiendo una de las siguientes opciones:

1. La interfaz Filter de Jakarta
1. La clase GenericFilterBean, que hereda de Filter
1. La clase OncePerRequestFilter, en la que el filtro se ejecuta una sola vez.

En todas ellas se tiene el método doFilter, que recibe un request, un response y devuelve lo mismo a otro Filter a través del **Chain**.

Adicional, en la clase configuración de Seguridad se puede agregar los filters con ayuda de los métodos **addFilterBefore()**, **addFilterAfter()** y **addFilterAt()**.


