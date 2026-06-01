Parte 1: Investigación (Teoría)
1. ¿Qué es React?
React es una biblioteca (library) de JavaScript de código abierto, desarrollada por Meta (Facebook), que se utiliza principalmente para construir interfaces de usuario (UI).

A diferencia de los frameworks completos, React se enfoca exclusivamente en la capa de la vista de la aplicación, permitiendo crear páginas web interactivas y aplicaciones de una sola página (SPA - Single Page Applications) de manera eficiente.

2. ¿Por qué usar React?
Componentización: Permite dividir la interfaz en piezas pequeñas, independientes y reutilizables (como botones, barras de navegación o tarjetas).

Virtual DOM: React crea una copia en memoria del DOM real de la página. Cuando algo cambia, solo actualiza la parte específica que mutó, lo que hace que las aplicaciones sean increíblemente rápidas.

Gran comunidad y ecosistema: Al ser la librería de frontend más popular, hay miles de paquetes disponibles, tutoriales y ofertas de trabajo.

Flujo de datos unidireccional: Los datos fluyen en una sola dirección (de padres a hijos), lo que hace que el código sea más predecible y fácil de depurar.

3. ¿Qué necesito saber antes?
Para que no te rompas la cabeza con React, es fundamental tener bases sólidas en:

HTML5 y CSS3: Estructura semántica de la web y diseño (especialmente Flexbox o CSS Grid).

JavaScript Moderno (ES6+): Esto es lo más importante. Necesitas dominar:

Variables (const y let).

Funciones flecha (const miFuncion = () => {}).

Desestructuración de objetos y arrays (const [estado, setEstado] = useState()).

Métodos de arrays como .map() y .filter().

Importar y exportar módulos (import / export).

------------------------------------------------------------------------
Parte 4: Investigación Guiada — Respuestas y Ejemplos
1. ¿Qué es JSX?
JSX significa JavaScript XML. Es una extensión de la sintaxis de JavaScript que permite escribir una estructura idéntica a HTML directamente dentro de tus archivos de JavaScript.

Aunque los navegadores no entienden JSX de forma nativa, herramientas como Babel lo traducen por detrás a funciones puras de JavaScript (React.createElement). Hace que el código sea mucho más visual, limpio y fácil de mantener.

Código de ejemplo:

<!-- // Usando JSX podemos mezclar lógica de JavaScript dentro de las etiquetas usando llaves {}
function TarjetaPerfil() {
  const nombre Usuario = "Santiago";
  const esPremium = true;

  return (
    <div className="tarjeta-contenedor">
      <h1>Perfil de {nombreUsuario}</h1>
      <p>Estado de cuenta: {esPremium ? "Miembro Premium ✨" : "Cuenta Gratis"}</p>
    </div>
  );
}

export default TarjetaPerfil; -->

2. ¿Qué es un componente funcional?
En el React moderno, un componente funcional es literalmente una función de JavaScript que retorna elementos en formato JSX (la interfaz de usuario). Reemplazaron casi por completo a los antiguos componentes de clase porque son mucho más cortos, fáciles de leer y permiten el uso de Hooks para manejar lógica compleja.

Código de ejemplo:

<!-- // Un componente funcional puede declararse con una función tradicional o una función flecha
const BotonEstilizado = () => {
  return (
    <button className="btn-primario">
      ¡Hazme clic aquí!
    </button>
  );
};

export default BotonEstilizado; -->

3. ¿Qué son los props en React?
Las Props (propiedades) son el mecanismo que utiliza React para pasar datos de un componente padre a un componente hijo. Funcionan de manera similar a los argumentos o parámetros de una función normal.

Una regla de oro en React es que las props son inmutables (de solo lectura). El componente hijo que las recibe no puede modificarlas; solo las usa para pintar la información.

Código de ejemplo:

<!-- // Componente Hijo: Recibe el objeto 'props' y extrae los datos
function JugadorFutbol(props) {
  return (
    <div className="ficha-jugador">
      <h3>Nombre: {props.nombre}</h3>
      <p>Posición: {props.posicion}</p>
    </div>
  );
}

// Componente Padre: Envía datos personalizados a cada hijo
function Equipo() {
  return (
    <div>
      <h2>Alineación del Equipo</h2>
      <JugadorFutbol nombre="Neymar" posicion="Extremo Izquierdo" />
      <JugadorFutbol nombre="Ronaldinho" posicion="Mediapunta" />
    </div>
  );
} -->

4. ¿Cómo se actualiza la pantalla automáticamente al cambiar datos?
React logra esto mediante el uso del Estado (State) y el Virtual DOM.

Cuando los datos de una variable de estado cambian (usando su función modificadora), React se entera inmediatamente.

React genera un nuevo "Virtual DOM" (una copia ligera de la interfaz en memoria) y lo compara con la versión anterior para detectar exactamente qué cambió.

Al encontrar la diferencia, React realiza un proceso llamado reconciliación, actualizando de forma automática y aislada únicamente los nodos del DOM real del navegador que sufrieron modificaciones, sin recargar toda la página.

5. ¿Qué hace el useState?
useState es un Hook (una función especial de React). Sirve para crear y añadir una "variable de estado" dentro de un componente funcional.

Nos devuelve un array con exactamente dos elementos:

El valor actual del estado.

Una función modificadora que nos permite actualizar ese valor y avisarle a React que debe volver a renderizar (pintar) el componente en la pantalla.

Código de ejemplo:

<!-- import { useState } from 'react';

function InterruptorLuz() {
  // Declaramos el estado 'encendido' con un valor inicial de false (apagado)
  const [encendido, setEncendido] = useState(false);

  return (
    <div style={{ textAlign: 'center', marginTop: '20px' }}>
      <p>La habitación está: {encendido ? "💡 ENCIENDIDA" : "🌙 A OSCURAS"}</p>
      
      {/* Al hacer clic, invertimos el valor booleano usando setEncendido */}
      <button onClick={() => setEncendido(!encendido)}>
        {encendido ? "Apagar" : "Encender"}
      </button>
    </div>
  );
}

export default InterruptorLuz; -->
--------------------------------------------------------
Mis Entregables y Evaluación
1. ¿Pudiste correr npm start?
Sí. El entorno de desarrollo local se inició correctamente corriendo en la terminal con Node.js y npm. La aplicación se desplegó en el navegador de forma automática a través de la dirección local http://localhost:3000, mostrando inicialmente la página de plantilla de React sin generar errores en la consola.

2. ¿Modificaste el App.js?
Sí. Se limpió la estructura inicial que trae por defecto la plantilla de create-react-app. En su lugar, modifiqué el archivo para transformarlo en el componente principal de la aplicación, utilizándolo como contenedor para renderizar los nuevos componentes personalizados (Saludo y Contador).

3. ¿Creaste tu primer componente?
Sí, creé dos. * El primero fue Saludo.js, desarrollado como un componente funcional modular para aprender la sintaxis básica.

El segundo fue Contador.jsx, creado específicamente para aislar la lógica del mini-proyecto propuesto.

4. ¿Implementaste props? — Investiga qué son los props
Sí, se implementaron con éxito. Aprendí que las Props (propiedades) son un objeto de datos que se pasa de un componente padre a un componente hijo (un flujo unidireccional). Son de solo lectura (inmutables), lo que permite que el componente hijo sea dinámico y reutilizable.

En la práctica, modifiqué Saludo.js para recibir props y en App.js lo llamé dos veces pasando atributos distintos:

<Saludo nombre="Santiago" />

<Saludo nombre="Laura" />

5. ¿Hiciste el mini-proyecto del contador?
Sí, se completó por completo. Creé el archivo funcional Contador.jsx e importé el Hook useState desde la librería central de React. Definí una variable de estado inicializada en 0 (contador) y su función modificadora (setContador). Configuré un evento onClick en el botón para que incremente el valor de uno en uno en cada clic, logrando que React actualice la pantalla de forma automática.

6. ¿Investigaste los 5 puntos clave?
Sí, la investigación teórica quedó completada. Se cubrieron y documentaron los siguientes conceptos fundamentales con sus respectivos ejemplos de código:

JSX: La sintaxis especial que permite fusionar HTML y JavaScript.

Componentes Funcionales: Estructuras basadas en funciones de JS que retornan interfaz de usuario.

Props: Parámetros de entrada inmutables para comunicar componentes.

Actualización Automática (Renderizado): El proceso donde React detecta cambios en el estado y actualiza eficientemente el DOM real mediante el Virtual DOM.

useState: El Hook básico que permite inyectar y manipular estados internos en componentes funcionales.