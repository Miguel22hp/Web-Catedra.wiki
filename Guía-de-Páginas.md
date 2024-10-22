En esta página se realiza una explicación de la funcionalidad de cada fichero, una descripción, y como se relaciona con otros ficheros. Estas explicaciones se deviden en función del tipo de fichero, como veremos a continuación:
- [Ficheros HTML](#ficheros-html)
- [Ficheros CSS](#ficheros-css)
- [Ficheros JavaScript](#ficheros-javascript)
- [Ficheros JSON](#ficheros-json)

## Ficheros HTML
### index.html
- **Funcionalidad**: Esta es la página principal de la web. En ella puedes encontrar información sobre las organizaciones que conforman la cátedra, el propósito, los miembros del equipo, eventos que se van a realizar en los siguientes meses, noticias acerca de la cátedra o donde encontrarla. 
- **Descripción**: Es un fichero html que contiene un *header*, un *footer*, y el resto del contenido se divide en *sections*. Estas sections son las siguientes:  
    - La section **WhoWeAre** muestra el logo y nombre de la cátedrá, las empresas colaboradoras y el lema. Esta *section* la puedes encontrar en el código utilizando su identificador, `id=WhoWeAre`. Detrás del nombre y logo de la cátedra se reproduce un pequeño vídeo. Este vídeo lo encontrarás en la etiqueta vídeo referida como `id=VideoWhoWeAre`. El logo de la cátedra se encuentra dentro de una lista cuyo identificador es `id=LogoAdaptCated` Según te desplazas hacia abajo, aparece el texto sobre las empresas colaboradoras, el cual se encuentra dentro de una *section* referida como `id=IntroductionContainer`. Por último, el lema de la cátedra se encuentra dentro de un *div* cuyo id es `id=SloganContainer`.
    - La section **OurPurpose**, cuyo identificador en el código es `id=OurPurpose` explica el propósito de la cátedra, dividiéndolo en cuatro propósitos diferentes.El primero es **I+D+I para la Sociedad**, el segundo es**Fometo de Talento**, el tercero es **Mentoring**, y el cuarto **Aplicación en el Mundo Real**. Cada uno de estos propósitos es un punto en una lista no ordenada. Cada punto consiste en una etiqueta *figure* con un icono, el título del propósito dentro del *figcaption* y un *div* con una descripción del proposito, que se muestra si el ratón se coloca encima de la imagen. Esta descripción va dentro de un *div*.
    - La section **Team**, cuyo identificador es `id=Team` esta dividida en dos secciones. La primera es la sección del equipo de la cátedra, identificada mediante `id=TeamSection` y carga el contenido del fichero **team.html**. Este fichero es un conjunto de *div* que se utilizan para realizar el carrusel de miembros del equipo. Cada miembro se encuentra dentro de un *div*, y se compone de una imagen, y un *div* donde se encuentran el nombre del miembro y su puesto. La segunda sección es la de exalumnos de la Universidad Politécnica de Madrid en Innova-tsn. Esta subclase se identifica mediante `id=Exalumni`, que carga los antiguos alumnos del fichero **exAlumnos.json** y escribe el código html para este apartado con el fichero **exAlumni.js**.
    - La section **Events** se identifica por `id=Events`, y su contenido se carga del fichero **events.json**. A la hora de mostrarlo, el fichero **evetsYearMonths.js** genera un calendario en que solo muestra un número de meses determinado a partir del mes actual, y la página **addEvents.js** recoge los datos del json con los eventos, crea el elemento html que los almacena y muestra aquellos que ocurran en alguno de los meses que se muestran en el calendario.
    - La section **News**, cuyo identifcador es `id=News`, es un contenedor de tipo *div* donde se encuentran las noticias. Estas noticias se almacenan en una lista no ordenada, identificada mediante `id=NewsList`. Las noticias se almacenan en el documento **news.json** y se crean sus elementos html en el fichero **createEvents.js**. 
    - La section **WhereToFindUs** se identifica mediante `id=WhereToFindUs`, indica en un parrafo la ubicación de la cátedra en la escuela, y a continuación muestra un mapa de dónde se encuentra el edificio de la cátedra y un vídeo que recorre desde el parking del centro hasta el despacho de la cátedra.
- **Contexto Global**:
### header.html
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### innova.html
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### makeit.html
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### minimakeit.html
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### team.html
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### tryit.html
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### UPM.html
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:

## Ficheros CSS
### style.css
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### header.css
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### innova.css
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### makeit.css
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### minimakeit.css
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### tryit.css
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### UPM.css
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:

## Ficheros JavaScript
### addEvents.js
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### addNews.js
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### createEvents.js 
- **Funcionalidad**: Se puede eliminar?
- **Descripción**:
- **Contexto Global**:
### eventsYearMonths.js
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### exAlumni.js
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### header.js
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### Innova.js  
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### people.js
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### UPM.js
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### WhereToFindUs.js
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### whoWeAre.js
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:

## Ficheros JSON
### events.json
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### exAlumnos.json
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### news.json
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**:
### team.json
- **Funcionalidad**:
- **Descripción**:
- **Contexto Global**: