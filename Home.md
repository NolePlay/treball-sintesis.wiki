# --CÓMIC & MANGA-- 
### **Hecho por: Noel de Tena, David Hernández y Manel García.**
### **Profesor: Danny Larrea**
### **02/06/2021 - SMX2**
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/51132-606ae6bc24374b968a4756cc0b7e2dae.png)
# Introducción
Pensamos en hacer una página donde el cliente pueda ver los productos, que sea cómoda para ellos con una accesibilidad sencilla pero bien desarrollada. Ordenada y dividida por secciones utilizando HTML para el contenido, CSS para el estilo, JavaScript para la ergonomía de la página y PHP para la funcionalidad y la simplificación del contenido con bases de datos. También pensamos en tener una mayor variedad de productos y no solo limitarnos a la venta de comics y manga como ocurre en la mayoría de las otras tiendas para destacar entre la competencia.

# Introduction
We wanted to make a webpage where the client could see the products, that is comfortable for them with easy accessibility but well developed. Organized and divided by sections using HTML for the content, CSS for the styles, JavaScript for ergonomic and PHP for the functionality and simplicity of the content with databases. We also thought of having a variety of products and not only selling comics and manga like it happens in the most other shops between the competence.

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/grafico1.PNG)

# Cómo lo vamos a hacer?
Empezamos haciendo varios iconos para la página y al final elegimos el que nos pareció mejor. Dividimos la tarea entre los tres, David y Noel construyeron y estilizaron la página inicial mientras Manel elegía los cómics y los manga que aparecerán en ella y construía las páginas individuales de estos.

David incorporó unos posters para ofrecer a los clientes algo gratuito como muestra de aprecio. 
Después tuvimos la idea de agregar camisetas a los productos para poder ofrecer una mayor variedad y artículos que se pudiesen utilizar en el dia a dia. 
También intentamos hacer las bases de datos con PHP que habíamos decidido, pero al final decidimos continuar con los lenguajes que conocemos mejor.

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/planificaci%C3%B3n.PNG)

# Documentación del proyecto:
Nuestra página web está principalmente desarrollada en lenguaje HTML5, CSS y JavaScript, documentado en Github. Para esto hemos utilizado el software de programación Visual Studio Code y subido a la página Netlify.
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/html_js_css.png)
## HEADER
Nuestra página está divida en secciones para su mejor maleabilidad. La primera de estas es el Header, que contiene el logo y el nombre de la empresa en un fondo personalizado. ↓

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/header.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/headercss.PNG)

Cuando cambiamos al dispositivo móvil el header se ajusta automáticamente escondiendo el título y mostrando el logo principalmente. ↓

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/header2.PNG)

Esta es la sección de la barra de navegación que permite movernos por la página de forma más cómoda. ↓

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/barra_navegaci%C3%B3n.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/barra_navegaci%C3%B3ncss.PNG)

Si la página es vista desde un dispositivo móvil las secciones de la barra se comprimen en vertical. ↓

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/barra_navegaci%C3%B3n2.PNG)

## SECCIÓN 1
La siguiente sección es la sección 1, que contiene los cómics que vende la tienda dueña de la página. Estos cómics están situados uno al lado del otro en líneas de 5 para abarcar mejor el espacio. Debajo de la imagen de cada cómic se encuentra su nombre, precio, la valoración estimada por los clientes y un botón de “Ver producto”. Al pasar el ratón por delante de la imagen crece en tamaño automáticamente. Pulsando el botón, lleva a una página del cómic específico que explicaremos más adelante.

El div que recoge la section-1 tiene como clase relleno-lateral, que como el nombre indica le da relleno a ambos lados. Dentro del div existen otros que dividen los cómics entre ellos con la clase gallery pero el primero es para el título de la sección con la clase column-1 que hemos visto anteriormente y un h1. ↓

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/Comics.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/Comics2.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/Comicshtml.PNG)

## SECCIÓN 2
En la siguiente sección, que es la sección 2, disponemos de los mangas en stock de la tienda, están situados de la misma forma que los cómics y tiene la misma función, si pulsamos en “Ver producto” podemos ir a la página de información del cómic.

Aquí podemos ver el HTML del primer producto de la sección manga: ↓

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/Manga.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/manga2.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/mangahtml.PNG)

Seleccionamos “Ver producto” para ir a la página del cómic o manga y ver toda su información, el nombre, precio, autor, editorial, descripción y sus características correspondientes. En dispositivo móvil lo podemos ver de esta forma, colocando la foto arriba y el texto por debajo: ↓

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/P%C3%A1ginac%C3%B3mic.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/P%C3%A1ginaComic2.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/paginaproducto1.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/paginaproducto2.PNG)

## SECCIÓN 3
Si seguimos bajando encontraremos un apartado llamado Portadas , en el que dispone de imagen en alta resolución para que los cliente puedan descargarla e implementarla gratuitamente en su fondo de pantalla o para lo que prefieran. Consideramos que es una buena sección ya que si el cliente descarga una de las imagen y la implementa en su dispositivo se acordará de nuestra página web cada vez que mire la imagen.

Aquí podemos ver el html de esta sección con sus respectivas flechas funcionales gracias a este código JavaScript: ↓

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/portadas.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/portadas2.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/portadascss.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/portadashtml.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/barranavegaci%C3%B3njs.PNG)

## SECCIÓN 4
Seguidamente tenemos la sección 4 que contiene todo nuestro Merchandising de la tienda y su precio rebajado de precio un 15% en nuestras camisetas. El botón inferior del producto sirve para añadir al carrito y continuar con su compra de forma inmediata.

Aquí podemos ver el html del primer producto de la sección Merchandising: ↓

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/merchandising.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/merchandisingcss.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/merchandising2.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/merchandisingcss2.PNG)

## WIDGET WHATSAPP
También disponemos de un botón estático en la parte inferior derecha de la página para que el cliente pueda comunicarse con nosotros en cualquier momento, mediante la aplicación WhatsApp. Donde te redirige instantáneamente a la aplicación para una mayor comodidad de comunicación cliente-tienda.

Y el html de la sección correspondiente: ↓

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/widget.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/widgethtml.PNG)

## PÁGINA CONTACTO
Si entramos en la sección Contacto podemos ver el mapa insertado de Google Maps donde sitúa la ubicación exacta de la tienda, un poco más abajo tenemos unas líneas donde el cliente puede escribir su nombre completo, el teléfono, el email y un mensaje para que el cliente pueda hacer una consulta al trabajador de la tienda. Este puede responder al mensaje enviado por el cliente mediante email o teléfono. Toda esta información personal es confidencial y se la compañía se hace responsable de los datos, explicamos todo en la misma página de contacto y visible para el cliente.

Y el html de la sección: ↓

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/contacto.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/contacto2.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/contacto3.PNG)

## BARRA LATERAL
Otros elementos que hemos modificado ha sido la barra lateral (scrollbar) de la página, cambiando el color de la barra, el color del fondo y su tamaño. 

Este elemento se desarrolla a partir de css, donde podemos ver el tamaño el color y las sombras totalmente personalizado: ↓

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/barrab%C3%BAsqueda.PNG)------------------>
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/barrab%C3%BAsqueda2.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/barranavegaci%C3%B3nhtml.PNG)

## FOOTER
Por último, el footer con todas nuestras redes sociales, donde si seleccionas una, te redirige en una nueva página para que puedas ver nuestras novedades. Email, teléfono, localización física de la tienda y los productos asociados que se han visto anteriormente. El html de la sección correspondiente donde vemos como hemos modificado el color, el tamaño y las columnas correspondientes: ↓

![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/footer.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/footer2.PNG)
![](https://github.com/NolePlay/treball-sintesis/blob/main/documentaci%C3%B3n/footerhtml.PNG)

## CONCLUSIONES TÉCNICAS
Nuestras principales conclusiones sobre este proyecto han sido que hemos perfilado nuestra página web de una forma muy ordenada y ergonómica para los clientes, perfecta para realizar una compra de un cómic, manga o incluso merchandising sobre nuestra tienda.

Hemos intentado crear un base de datos mediante PHP pero al final, por falta de tiempo no lo hemos terminado y lo hemos dejado de lado para centrarnos en otras cosas importantes de la página.

## OPINIÓN PERSONAL
**David:** Ha sido una experiencia inolvidable, porque es la primera página web medio profesional que realizo y me ha gustado mucho trabajar en equipo y ya poder acostumbrarme poco a poco al trabajo de desarrollador web. He aprendido mucho por mi propia cuenta sobre HTML, CSS y JavaScript a partir de la base inicial que hemos aprendido en clase.

**Manel:** HTML ha sido una de las cosas que más me ha gustado este curso y si le sumas que el tema del que trata nuestra pagina es de mi agrado personal resulta en un trabajo que he disfrutado mucho realizar y estoy muy contento con el resultado. He podido experimentar con las herramientas que hemos utilizado durante este curso además de algunas cosas más avanzadas que me han condicionado a la hora de elegir mi trayectoria futura.


**Noel:** Empecé el proyecto un poco desanimado se podría decir, cansado ya de todo el curso pero a la vez motivado por ser el último trabajo del curso. A mi personalmente me gusta bastante HTML más que nada por que lo entiendo y creo que se me da bastante bien. Este proyecto me ha servido para seguir mejorando tanto en trabajo en equipo como en HTML y CSS. Ha sido una experiencia inolvidable.


## WEBGRAFÍA
Las páginas que hemos visitado y nos han ayudado ha realizar este proyecto son las siguientes:

https://www.w3schools.com/

https://www.lawebera.es/diseno-web-html-5

https://www.normacomics.com/

https://www.totcomic.com/

https://www.continuara-comics.com/

http://www.gigamesh.com/

