# --CÓMIC & MANGA-- 
### **Hecho por: Noel de Tena, David Hernández y Manel García.**
### **Profesor: Danny Larrea**
### **02/06/2021 - SMX2**

# Introducción
Pensamos en hacer una página donde el cliente pueda ver los productos, que sea cómoda para ellos con una accesibilidad sencilla pero bien desarrollada. Ordenada y dividida por secciones utilizando HTML para el contenido, CSS para el estilo, JavaScript para la ergonomía de la página y PHP para la funcionalidad y la simplificación del contenido con bases de datos. También pensamos en tener una mayor variedad de productos y no solo limitarnos a la venta de comics y manga como ocurre en la mayoría de las otras tiendas para destacar entre la competencia.

# Introduction
We wanted to make a webpage where the client could see the products, that is comfortable for them with easy accessibility but well developed. Organized and divided by sections using HTML for the content, CSS for the styles, JavaScript for ergonomic and PHP for the functionality and simplicity of the content with databases. We also thought of having a variety of products and not only selling comics and manga like it happens in the most other shops between the competence.

(FOTO DEL GRÁFICO DE QUE HEMOS HECHO)

# Cómo lo vamos a hacer?
Empezamos haciendo varios iconos para la página y al final elegimos el que nos pareció mejor. Dividimos la tarea entre los tres, David y Noel construyeron y estilizaron la página inicial mientras Manel elegía los cómics y los manga que aparecerán en ella y construía las páginas individuales de estos.

David incorporó unos posters para ofrecer a los clientes algo gratuito como muestra de aprecio. 
Después tuvimos la idea de agregar camisetas a los productos para poder ofrecer una mayor variedad y artículos que se pudiesen utilizar en el dia a dia. 
También intentamos hacer las bases de datos con PHP que habíamos decidido, pero al final decidimos continuar con los lenguajes que conocemos mejor.

(FOTO DE LA PLANIFICACIÓN)

# Documentación del proyecto:
Nuestra página web está principalmente desarrollada en lenguaje HTML5, CSS y JavaScript, documentado en Github. Para esto hemos utilizado el software de programación Visual Studio Code y subido a la página Netlify.

(FOTO DE LOS LOGOS HTML5, CSS, JAVASCRITP, GITHUB, VISUAL STUDIO Y NETLIFY.)

## HEADER
Nuestra página está divida en secciones para su mejor maleabilidad. La primera de estas es el Header, que contiene el logo y el nombre de la empresa en un fondo personalizado. ↓

(FOTO DEL HEADER)

Cuando cambiamos al dispositivo móvil el header se ajusta automáticamente escondiendo el título y mostrando el logo principalmente. ↓

(FOTO DEL HEADER EN MÓVIL)

Esta es la sección de la barra de navegación que permite movernos por la página de forma más cómoda. ↓

(FOTO DE LA BARRA DE NAVEGACIÓN)

Si la página es vista desde un dispositivo móvil las secciones de la barra se comprimen en vertical. ↓

(FOTO DE LA BARRA DE NAVEGACIÓN DESDE MÓVIL)

## SECCIÓN 1
La siguiente sección es la sección 1, que contiene los cómics que vende la tienda dueña de la página. Estos cómics están situados uno al lado del otro en líneas de 5 para abarcar mejor el espacio. Debajo de la imagen de cada cómic se encuentra su nombre, precio, la valoración estimada por los clientes y un botón de “Ver producto”. Al pasar el ratón por delante de la imagen crece en tamaño automáticamente. Pulsando el botón, lleva a una página del cómic específico que explicaremos más adelante.

El div que recoge la section-1 tiene como clase relleno-lateral, que como el nombre indica le da relleno a ambos lados. Dentro del div existen otros que dividen los cómics entre ellos con la clase gallery pero el primero es para el título de la sección con la clase column-1 que hemos visto anteriormente y un h1. ↓

(FOTO DE LA SECCIÓN 1 CÓMICS)
(FOTO DEL HTML Y CSS)

## SECCIÓN 2
En la siguiente sección, que es la sección 2, disponemos de los mangas en stock de la tienda, están situados de la misma forma que los cómics y tiene la misma función, si pulsamos en “Ver producto” podemos ir a la página de información del cómic.

Aquí podemos ver el back end del primer producto de la sección manga: ↓

(FOTO DE LA SECCIÓN 2 MANGAS)
(FOTO DE LA SECCIÓN 2 MANGAS EN MÓVIL)
(FOTO DEL HTML Y CSS)

Seleccionamos “Ver producto” para ir a la página del cómic o manga y ver toda su información, el nombre, precio, autor, editorial, descripción y sus características correspondientes. En dispositivo móvil lo podemos ver de esta forma, colocando la foto arriba y el texto por debajo: ↓

(FOTO DE LA PÁGINA DEL CÓMIC)
(FOTO DE LA PÁGINA DEL CÓMIC EN MÓVIL)
(FOTO DEL HTML Y CSS)

## SECCIÓN 3
Si seguimos bajando encontraremos un apartado llamado Portadas , en el que dispone de imagen en alta resolución para que los cliente puedan descargarla e implementarla gratuitamente en su fondo de pantalla o para lo que prefieran. Consideramos que es una buena sección ya que si el cliente descarga una de las imagen y la implementa en su dispositivo se acordará de nuestra página web cada vez que mire la imagen.

Aquí podemos ver el html de esta sección con sus respectivas flechas funcionales gracias a este código JavaScript: ↓

(FOTO DE LA SECCIÓN PORTADAS)
(FOTO DE LA SECCIÓN PORTADAS EN MÓVIL)
(FOTO DEL HTML Y JAVASCRIPT)

## SECCIÓN 4
Seguidamente tenemos la sección 4 que contiene todo nuestro Merchandising de la tienda y su precio rebajado de precio un 15% en nuestras camisetas. El botón inferior del producto sirve para añadir al carrito y continuar con su compra de forma inmediata.

Aquí podemos ver el html del primer producto de la sección Merchandising: ↓

(FOTO DE LA SECCIÓN MERCHANDISING)
(FOTO DE LA SECCIÓN MERCHANDISING EN MÓVIL)
(FOTO DE HTML Y CSS)

También disponemos de un botón estático en la parte inferior derecha de la página para que el cliente pueda comunicarse con nosotros en cualquier momento, mediante la aplicación WhatsApp. Donde te redirige instantáneamente a la aplicación para una mayor comodidad de comunicación cliente-tienda.

Y el html de la sección correspondiente: ↓

(FOTO DEL BOTÓN WHATSAPP)
(FOTO DEL BOTÓN WHATSAPP EN MÓVIL)
(FOTO CSS Y HTML)

## PÁGINA CONTACTO
Si entramos en la sección Contacto podemos ver el mapa insertado de Google Maps donde sitúa la ubicación exacta de la tienda, un poco más abajo tenemos unas líneas donde el cliente puede escribir su nombre completo, el teléfono, el email y un mensaje para que el cliente pueda hacer una consulta al trabajador de la tienda. Este puede responder al mensaje enviado por el cliente mediante email o teléfono. Toda esta información personal es confidencial y se la compañía se hace responsable de los datos, explicamos todo en la misma página de contacto y visible para el cliente.

Y el html de la sección: ↓

(FOTO DE LA PÁGINA DE CONTACTO)
(FOTO DE LA PÁGINA DE CONTACTO EN MÓVIL)
(FOTO CSS Y HTML)

## BARRA LATERAL
Otros elementos que hemos modificado ha sido la barra lateral (scrollbar) de la página, cambiando el color de la barra, el color del fondo y su tamaño. 

Este elemento se desarrolla a partir de css, donde podemos ver el tamaño el color y las sombras totalmente personalizado: ↓

(FOTO DE UNA BARRA LATERAL NORMAL Y LUEGO LA NUESTRA YA MODIFICADA)
(FOTO DE CSS)

## FOOTER
Por último, el footer con todas nuestras redes sociales, email, teléfono, localización física de la tienda y los productos asociados que se han visto anteriormente. El html de la sección correspondiente donde vemos como hemos modificado el color, el tamaño y las columnas correspondientes: ↓

(FOTO DEL FOOTER)
(FOTO DEL FOOTER DESDE MÓVIL)
(FOTO DE HTML Y CSS)

## CONCLUSIONES TÉCNICAS
Nuestras principales conclusiones sobre este proyecto han sido que hemos perfilado nuestra página web de una forma muy ordenada y ergonómica para los clientes, perfecta para realizar una compra de un cómic, manga o incluso merchandising sobre nuestra tienda.

Hemos intentado crear un base de datos con ayuda de Danny mediante PHP pero al final, por falta de tiempo no lo hemos terminado y lo hemos dejado de lado para centrarnos en otras cosas importantes de la página.

## OPINIÓN PERSONAL
**David:** Ha sido una experiencia inolvidable, porque es la primera página web medio profesional que realizo y me ha gustado mucho trabajar en equipo y ya poder acostumbrarme poco a poco al trabajo de desarrollador web. He aprendido mucho por mi propia cuenta sobre HTML, CSS y JavaScript a partir de la base inicial que hemos aprendido en clase.

**Manel:** HTML ha sido una de las cosas que más me ha gustado este curso y si le sumas que el tema del que trata nuestra pagina es de mi agrado personal resulta en un trabajo que he disfrutado mucho realizar y estoy muy contento con el resultado. He podido experimentar con las herramientas que hemos utilizado durante este curso además de algunas cosas más avanzadas que me han condicionado a la hora de elegir mi trayectoria futura.


**Noel:**


## WEBGRAFÍA
Las páginas que hemos visitado y nos han ayudado ha realizar este proyecto son las siguientes:

https://www.w3schools.com/

https://www.lawebera.es/diseno-web-html-5

https://www.normacomics.com/

https://www.totcomic.com/

https://www.continuara-comics.com/

http://www.gigamesh.com/

