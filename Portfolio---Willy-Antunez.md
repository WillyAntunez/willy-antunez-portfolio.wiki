# Portfolio - By Willy Antunez

En este documento voy a intentar dar una breve introduccion sobre de qué se trata este proyecto y sus características.


### Tecnologías utilizadas:
* React con Vite: Como framework de JavaScript, permitiéndome el uso de herramientas como los hooks, React context, custom Hooks, portal, etc.
* Preprocesador SCSS: Para escribir SCSS de una forma más eficiente utilizando le metodología BEM.
* formspree.io: Servicio en línea para el manejo de envió de formularios por email desde el Frontend.

### ¿Qué necesito para ejecutar este proyecto?
Para correr este proyecto solo necesitas tener instalado **Node** en tu computadora y una conexión a internet para poder ejecutar los comandos necesarios para correr el proyecto.

### Cómo ejecutar este proyecto:
1. Clonar el repositorio o descargar los archivos del proyecto.
2. Utilizar el comando: `npm install` para descargar todas las dependencias
2. Correr el servidor de desarrollo con el comando: `npm run dev`

## Componentes (Explicación breve)

En esta sección detallare un poco la funcionalidad de cada componente y sus dependencias, cabe resaltar que todos los componentes son completamente adaptables a cualquier tamaño de pantalla desde celulares pequeños hasta computadoras de pantalla grande. Todos los componentes están exportados por un archivo de barril en la carpeta components.

### Start
En este componente cometí un error a propósito simplemente para poner mis habilidades a prueba, darle dos funciones diferentes a el componente (violando el principio de responsabilidad única):
* que funcionara como pantalla de desbloqueo en pantallas móviles
* y como Hero en pantallas grandes. 

### Props:
* id: para el smoth scroll y el scroll spy del navbar

**Custom hooks utilizados:**
* useMotion
* useUnlock

### Navbar
El navbar posee las siguientes características:
* Scroll spy: se ve una pequeña sombra en los elementos a medida se va bajando en el sitio
* Smooth scroll: cuando tocas cualquiera de sus elementos te lleva de forma suave a el componente que estas buscando
* Se transforma en un menu desplegable (aside) cuando se está en dispositivos móviles

**Custom hooks utilizados**
* useIdScrollSpy

### AboutMe
Este componente contiene mi foto y descripción, no posee muchas interacciones, solo el botón de descargar CV que consume el enlace de el Context.
No utiliza ningún custom hook.

**Props:**
* id: para el smoth scroll y el scroll spy del navbar

### Skills
Este componente tampoco contiene grandes interacciones solo consume las tech skills y soft skills de el context.

**Props:**
* id: para el smoth scroll y el scroll spy del navbar

### Projects
Este compone consume los datos del context para mostrar los diferentes proyectos de la data. 

**Props:**
* id: para el smoth scroll y el scroll spy del navbar

**Componentes que utiliza:**
* ProjectCard

### ProjectCard
Es la card del proyecto que va en nuestro componente Projects. 
Ojo: utiliza el BASE_URL de las variables de entorno de vite para posibles despliegues a producción y consume las imágenes de la carpeta public.

**Props:**
**Recibe un objeto con las siguientes propiedades:**
* title 
* id: OJO: este id debe ser el mismo que el nombre del .png que está en la carpeta projects de la carpeta public para mostrar una vista previa, este id tambien es parte del src de esa imagen
* description
* repoUrl
* previewUrl (opcional)

### Contact
Este componente contiene las vías para poder contactarme. Incluye un botón de whatsapp, mis redes sociales y un formulario para enviarme un email funcional.

**Hooks que utiliza**
* useForm
* useFormSpree 

**Otras dependencias**
* configucarion del formulario: el archivo config.js que contiene un objeto con los nombres de los inputs, y sus expresiones regulares con mensajes de error que utiliza para validar el formulario.

**Componentes que utiliza**
* Modal: utiliza el modal para mostrar mensajes de confirmación para envió de email.

### Modal:
El modal utiliza un portal para renderizarse en el div con el id "modal", esta envuelto por un HOC llamado ModalPortal que es el que hace el uso de la función createPortal de React.

### Footer:
Es un componente completamente estático que solo muestra mi nombre y un mensaje de derechos de autor.

## Hooks




