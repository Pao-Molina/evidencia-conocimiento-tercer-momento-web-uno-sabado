# Cuestionario: Asincronismo y Consumo de APIs en JavaScript

*A continuación, responde cada una de las siguientes preguntas. Recuerda hacer un commit por cada pregunta principal que completes.*

### Pregunta 1: El Call Stack

* **1.1.** ¿Qué es el **Call Stack** en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.
* **1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

**[ESPACIO PARA TU RESPUESTA 1]**
/*
- 1.1 CALL STACK
También conocido como "Pila de Tareas", es una estructura de datos fundamental que utiliza el motor de JavaScript para rastrear la ejecución de las funciones en un código. La función principal del Call Stack es saber qué función se está ejecutando en este preciso momento y qué función debe reanudarse en cuanto la actual termine.

El mecanismo funciona así:
    -->Push (Empujar): Cuando tu código llama (invoca) a una función, JavaScript la "empuja" (añade) a la cima de la pila.
    -->Ejecución: El motor de JavaScript siempre ejecuta la función que se encuentra en la cima de la pila.
    -->Pop (Sacar): Cuando esa función termina (ya sea porque llega a su fin o porque encuentra una instrucción return), JavaScript la "saca" (elimina) de la cima de la pila.
    -->Reanudación: El control regresa a la función que estaba justo debajo en la pila, la cual se convierte en la nueva cima y continúa su ejecución.

**Analogía:** Eres un Chef que debe realizar sus tareas de manera ordenada

    Tarea 1: Lees la receta principal, que dice: "Preparar el Banquete". Pones la tarjeta "Preparar Banquete" en el atril.
        Call Stack: [prepararBanquete]

    Tarea 2: Para preparar el banquete, lo primero que necesitas es "Hacer la Salsa". Pausas la tarea del banquete y pones la tarjeta "Hacer Salsa" encima de la anterior.
        Call Stack: [prepararBanquete, hacerSalsa]

    Tarea 3: Te pones a hacer la salsa, pero la receta de la salsa te dice: "Primero, Picar las Verduras". Pausas la salsa y pones la tarjeta "Picar Verduras" encima de la pila.
        Call Stack: [prepararBanquete, hacerSalsa, picarVerduras]

En este momento, solo puedes concentrarte en la tarea que está arriba del todo: "Picar Verduras".
Terminas la Tarea 3: Acabas de picar. Tomas la tarjeta "Picar Verduras" y la sacas (pop) de la pila. ¡Tarea completada!
        Call Stack: [prepararBanquete, hacerSalsa]

Reanudas la Tarea 2: Miras el atril. La tarea de la cima ahora es "Hacer la Salsa". Reanudas esa tarea (usando las verduras que acabas de picar).
Terminas la Tarea 2: La salsa está lista. Sacas (pop) la tarjeta "Hacer Salsa".
        Call Stack: [prepararBanquete]

Reanudas la Tarea 1: Miras el atril. La única tarea que queda es "Preparar el Banquete". La reanudas y la terminas.
Terminas la Tarea 1: Sacas (pop) la última tarjeta.

El atril (el Call Stack) está vacío. ¡Tu programa ha terminado!


- 1.2 MAXUMUM CALL STACK SIZE EXCEEDED

Este error, también conocido popularmente como Stack Overflow, ocurre cuando el Call Stack (la Pila de Llamadas) se llena por completo y, literalmente, se desborda. El Call Stack es una estructura con memoria limitada y finita. No puedes apilar funciones indefinidamente.
El error se produce cuando sigues "empujando" (push) nuevas llamadas a funciones en la pila, una tras otra, sin que ninguna de las funciones anteriores termine y sea "sacada" (pop).

La causa más común, y la forma más fácil de provocarlo, es mediante una recursión infinita. Esto sucede cuando una función se llama a sí misma repetidamente, pero el programador olvidó incluir una "condición de salida" (o "caso base") que le diga a la función cuándo debe dejar de llamarse

**CÓDIGO**

Definimos una función que se llama a sí misma

function desbordarLaPila() {
  console.log("¡Llamando otra vez!");
  desbordarLaPila();
}
desbordarLaPila();

*/

---
### Pregunta 2: Los Callbacks

* **2.1.** ¿Qué es un **"callback"** en JavaScript? Explica con tus propias palabras para qué se utilizaban principalmente en el contexto asíncrono.
* **2.2.** Investiga en internet sobre el término **"Callback Hell"** o **"Pyramid of Doom"**. Pega un ejemplo de código que lo ilustre y explica por qué esa estructura es problemática para la legibilidad y el mantenimiento del código a largo plazo.

**[ESPACIO PARA TU RESPUESTA 2]**
/*
- 2.1 CALLBACK
Tambien conocido como función de retrollamada" es simplemente una función que se pasa como argumento a otra función.
La función que recibe este callback tiene la responsabilidad de ejecutarla (llamarla) en un momento posterior, cuando se cumpla una condición específica o cuando una tarea haya finalizado.

Cuando se pasa una función A como argumento a una función B, se le está dando a B la instrucción: "Ejecuta tu lógica, y cuando termines (o cuando pase algo que esperamos), por favor, llama de vuelta (call back) a la función A".


- 2.2 CALLBACK HELL - PIRAMY OF DOOM
Es un término coloquial para describir un patrón de código (o anti-patrón) que surge cuando se anidan múltiples callbacks uno dentro de otro, de forma secuencial.
Esto ocurre comúnmente cuando tienes una serie de operaciones asíncronas que dependen del resultado de la operación anterior.

- Por ejemplo:
Necesitas pedir los datos de un usuario (Tarea A).
    Solo cuando tengas los datos del usuario, puedes pedir sus publicaciones (Tarea B).
        Solo cuando tengas las publicaciones, puedes pedir los comentarios de su primera publicación (Tarea C).
            Solo cuando tengas los comentarios, puedes mostrar el primero (Tarea D).
Cada nueva tarea requiere un nuevo callback que se anida dentro del callback de la tarea anterior. Esto crea una estructura de código que se desplaza horizontalmente hacia la derecha, formando una "pirámide" de llaves de cierre (}) que es visualmente confusa y extremadamente difícil de leer y mantener.

**CÓDIGO**
Obtención de datos de un usuario, luego sus posts, y luego los comentarios de un post

function obtenerUsuario(id, callback) {
  console.log("1. Buscando usuario...");
  setTimeout(() => {
    const usuario = { id: id, nombre: "Juan" };
    callback(null, usuario); 
  }, 1000);
}

function obtenerPosts(usuario, callback) {
  console.log("2. Buscando posts de: " + usuario.nombre);
  setTimeout(() => {
    const posts = [{ id: 101, titulo: "Post sobre JS" }];
    callback(null, posts);
  }, 1000);
}

function obtenerComentarios(post, callback) {
  console.log("3. Buscando comentarios del post: " + post.titulo);
  setTimeout(() => {
    const comentarios = ["¡Increíble!", "No me gusta."];
    callback(null, comentarios);
  }, 1000);
}

**CALLBACK HELL**
obtenerUsuario(1, (errorUsuario, usuario) => {
  if (errorUsuario) {
    console.error("Error:", errorUsuario);
  } else {
    // Nivel 1 de anidación
    obtenerPosts(usuario, (errorPosts, posts) => {
      if (errorPosts) {
        console.error("Error:", errorPosts);
      } else {
        // Nivel 2 de anidación
        const primerPost = posts[0];
        obtenerComentarios(primerPost, (errorComentarios, comentarios) => {
          if (errorComentarios) {
            console.error("Error:", errorComentarios);
          } else {
            // Nivel 3 de anidación
            console.log("4. Comentarios encontrados:");
            console.log(comentarios);
            //
            // Si tuviéramos que buscar los 'likes' de los comentarios,
            // ANIDARÍAMOS OTRA VEZ AQUÍ... (Nivel 4)
            //
          }
        }); // <-- Cierre del Nivel 3
      }
    }); // <-- Cierre del Nivel 2
  }
}); // <-- Cierre del Nivel 1


**¿POR QUÉ ES PROBLEMÁTICO?**

1.Legibilidad (Readability): El código no se lee de arriba hacia abajo; se lee como una escalera diagonal. Es muy difícil seguir el flujo lógico de "qué pasa después". Tienes que saltar mentalmente dentro y fuera de las funciones anónimas para entender la secuencia. La "pirámide" de llaves }); al final es un indicador visual claro de este desastre.

2.Mantenimiento (Maintainability):
Manejo de Errores: Es terrible. Nota cómo tenemos que repetir la lógica de if (error...) en cada uno de los pasos. Si olvidas manejar un error en el Nivel 2, todo el código dentro de él fallará silenciosamente (o de forma ruidosa) y será muy difícil depurar (debuggear) dónde se originó el problema.

Modificación: ¿Qué pasa si ahora necesitas añadir un nuevo paso entre obtenerPosts y obtenerComentarios? (Por ejemplo, obtenerFotoDePerfilDelPost). Tendrías que "abrir" ese bloque de código con mucho cuidado e insertar otro nivel de anidación, haciendo la pirámide aún más profunda y frágil.

Reutilización: El código queda fuertemente "acoplado". La lógica para obtener comentarios está atrapada dentro de la lógica de obtener posts, que a su vez está atrapada dentro de la de obtener usuarios. Es casi imposible reutilizar la función obtenerComentarios en otra parte del código sin copiar y pegar.
*/

---

### Pregunta 3: El Mundo de las APIs 

* **3.1.** ¿Qué es una **API** ? Explícalo de forma sencilla, como si se lo estuvieras explicando a alguien que no es programador.
* **3.2.** ¿Qué es una **API REST**? Describe brevemente sus características principales o principios.
* **3.3.** ¿Qué es un **Endpoint**? En el contexto de la API de Rick and Morty (`https://rickandmortyapi.com/api/character/2`), ¿qué parte de la URL representa el endpoint y qué información específica esperarías obtener de él?
* **3.4.** ¿Para qué sirve una herramienta como **Postman** o **Thunder Client** (la extensión de VS Code)? Describe su función principal en el desarrollo de software.
* **3.5. Códigos de Estado HTTP:** Investiga y explica qué representa cada una de las siguientes familias de códigos de estado. Para cada familia, menciona al menos un ejemplo de código específico y lo que significa. 
    * **Codigos (100-199):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (200-299):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (300-399):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (400-499):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (500-599):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**[ESPACIO PARA TU RESPUESTA 3]**
/*
- 3.1 API
Imagina que estás en un restaurante. Tú eres el Cliente (el usuario en una app) y la Cocina es el sistema que tiene lo que necesitas (los datos o la funcionalidad).
No puedes simplemente entrar a la cocina y prepararte tu comida (acceder a la base de datos). Necesitas un intermediario.
El Mesero es la API (Application Programming Interface - Interfaz de Programación de Aplicaciones).
Tú (cliente) le das al mesero (API) un pedido específico desde un menú (la documentación de la API). El mesero va a la cocina (servidor), le da tu pedido, la cocina lo prepara, y el mesero te trae exactamente lo que pediste (la respuesta con los datos).

En resumen, una API es un "mesero" digital: un conjunto de reglas y definiciones que permite que dos aplicaciones de software diferentes se comuniquen entre sí, sin necesidad de saber cómo funciona la otra por dentro.

- 3.2 API REST
(Representational State Transfer) Es como un conjunto de "buenas prácticas" para que los "meseros" (APIs) sean eficientes, predecibles y fáciles de entender

Sus principios clave son:
**Separación Cliente-Servidor:** El cliente (tu app) y el servidor (donde están los datos) son independientes.

**Sin Estado (Stateless):** Este es el más importante. El servidor no guarda memoria de quién eres entre una petición y otra. Cada vez que le pides algo, tienes que enviarle toda la información necesaria (como tu "ticket" o token de autenticación).

**Analogía:** Es como una máquina expendedora. No te "recuerda". Cada vez que quieres un refresco, tienes que volver a meter dinero (autenticación) y presionar el botón (petición).

**Uso de Recursos:** Todo es un "recurso" (un usuario, un producto, un post).

**Uso de métodos HTTP:** Usa los verbos estándar de HTTP para manipular esos recursos:
GET: Para obtener datos (Ej: GET /usuarios/5 trae al usuario 5).
POST: Para crear un nuevo recurso (Ej: POST /usuarios para crear un usuario).
PUT / PATCH: Para actualizar un recurso existente.
DELETE: Para borrar un recurso (Ej: DELETE /usuarios/5).

- 3.3 ENDPOINT
Un Endpoint (o "punto final") es la dirección URL específica a la que tu aplicación llama para obtener o manipular un recurso en particular.
Si la API es el restaurante entero, el endpoint es la mesa específica o el plato específico en el menú que quieres pedir.

**En el ejemplo: https://rickandmortyapi.com/api/character/2**

URL Base de la API: https://rickandmortyapi.com/api/ (Esta es la "dirección del restaurante").

**El Endpoint:** /character/2 (Esta es tu "orden" específica).

Analicemos ese endpoint:

/character: Le estás diciendo a la API que quieres acceder al recurso "personaje".

/2: Le estás especificando que quieres el personaje que tiene el ID número 2.

¿Qué información esperarías obtener? Esperarías recibir una respuesta (generalmente en formato JSON) con todos los datos del personaje número 2 de la serie Rick and Morty, que, si revisas la serie, es Morty Smith.

CÓDIGO
Se espera lo siguiente:
{
  "id": 2,
  "name": "Morty Smith",
  "status": "Alive",
  "species": "Human",
  "gender": "Male",
  "origin": {
    "name": "Earth (C-137)",
    "url": "..."
  },
}

- 3.4 POSTMAN - THUNDER CLIENT
Son clientes de API (o herramientas de prueba de API).
Su función principal es permitir a los desarrolladores probar las APIs manualmente, sin tener que escribir una aplicación completa primero.

Volviendo a la analogía del restaurante:
En lugar de construir todo tu restaurante (tu aplicación web o móvil) solo para descubrir que el mesero (API) te trae la comida equivocada o que la cocina (servidor) está cerrada...

**...Postman** te permite ir directamente al mostrador de la cocina, darle órdenes de prueba al mesero (GET /character/2) y ver exactamente qué te trae de vuelta, cómo se ve y cuánto tarda.

**Te permite:**
Enviar peticiones (GET, POST, PUT, DELETE) fácilmente.
Ver la respuesta del servidor (los datos, los códigos de estado).
Probar la autenticación.
Depurar (debuggear) por qué una petición está fallando.

- 3.5 CÓDIGOS DE ESTADO HTTP
Los códigos de estado son la respuesta corta que el servidor le da al cliente antes de enviar los datos. Es un resumen rápido de "cómo fue tu petición".

**5.1. Códigos 100-199: Respuestas Informativas** 
Propósito General: "Espera un momento, estoy procesando tu petición".
¿Qué indican? Son respuestas provisionales. Le dicen al cliente "Recibí la primera parte de tu petición, todo va bien, por favor continúa enviando el resto" o "Estoy cambiando de protocolo". Rara vez los ves directamente en el desarrollo web frontend.
    Ejemplo: 100 Continue (Continúa): El servidor recibió los encabezados de la petición y le dice al cliente que proceda a enviar el cuerpo de la misma.

**5.2. Códigos 200-299: Respuestas Exitosas** 
Propósito General: "¡Todo salió perfecto!"
¿Qué indican? Que la petición fue recibida, entendida y aceptada exitosamente.
    Ejemplo: 200 OK: La respuesta estándar para una petición exitosa. Si pediste datos (GET), los datos vienen en la respuesta.
    Otro ejemplo: 201 Created: Se usó para peticiones POST (crear) exitosas. Significa "Recibí tus datos y he creado un nuevo recurso exitosamente".

**5.3. Códigos 300-399: Redirecciones** 
Propósito General: "Lo que buscas ya no está aquí; necesitas ir a otra parte".
¿Qué indican? Que el cliente necesita tomar una acción adicional (generalmente, seguir una nueva URL) para completar la petición.
    Ejemplo: 301 Moved Permanently (Movido Permanentemente): El recurso que buscas se ha mudado a una nueva dirección URL para siempre. El navegador (cliente) debería ir a esa nueva dirección automáticamente.

**5.4. Códigos 400-499: Errores del Cliente** 
Propósito General: "Tú (el cliente) hiciste algo mal".
¿Qué indican? Que la petición es incorrecta y el servidor no puede procesarla. El error está de tu lado (el lado del cliente).
    Ejemplo: 404 Not Found (No Encontrado): El error más famoso. Significa que intentaste acceder a un endpoint o recurso que no existe en el servidor.
    Otro ejemplo: 403 Forbidden (Prohibido): El servidor entendió tu petición, pero se niega a autorizarla. Sabe quién eres, pero no tienes permiso para ver ese recurso.
    Otro ejemplo: 401 Unauthorized (No Autorizado): No tienes credenciales (no has iniciado sesión) para acceder a ese recurso.

**5.5. Códigos 500-599: Errores del Servidor**
Propósito General: "Yo (el servidor) hice algo mal".
¿Qué indican? Que el cliente hizo una petición válida, pero el servidor falló al intentar procesarla. El error está del lado del servidor.
    Ejemplo: 500 Internal Server Error (Error Interno del Servidor): Es el error genérico. Significa que algo se rompió en el servidor (un bug en el código, la base de datos se cayó, etc.) y no supo cómo manejarlo.

*/

---

### Pregunta 4: Las Promesas (La solución elegante)

* **4.1.** ¿Qué es una **Promesa (`Promise`)** en JavaScript? Describe detalladamente sus tres estados posibles: `pending`, `fulfilled` y `rejected`.
* **4.2.** ¿Cómo resuelven las promesas el problema del "Callback Hell"? Explica el papel que juegan los métodos `.then()`, `.catch()` y `.finally()` en el manejo de una promesa.

**[ESPACIO PARA TU RESPUESTA 4]**
/*
- 4.1 PROMISE
Una Promesa es un Objeto de JavaScript que funciona como una garantía o un recibo de que la función que has llamado eventualmente te devolverá un valor o te informará que algo salió mal. La promesa en sí misma no es el dato, sino el contenedor del estado de la operación.

Una Promesa existe siempre en uno de estos tres estados:
*Pending:* Es el estado inicial. La operación asíncrona (como descargar un archivo) aún está en curso, y la promesa no ha retornado ni un valor ni un error.
*Fulfilled:* El estado de éxito. La operación asíncrona ha finalizado correctamente, y la promesa contiene el valor resultante (los datos).
*Rejected:* El estado de falla. La operación asíncrona falló, y la promesa contiene la razón del fallo (el objeto Error).

- 4.2 PROMISE EN UN CALLBACK HELL
Las Promesas resuelven el "Callback Hell" gracias a la cadena de métodos (chaining).
En lugar de anidar funciones (callbacks) unas dentro de otras, las Promesas permiten que cada paso asíncrono se conecte al siguiente de forma secuencial y legible, aplanando el código.

*El papel de .then(), .catch() y .finally()*
- A. .then(onFulfilled, onRejected)
El método .then() es el corazón de la cadena. Se utiliza para adjuntar callbacks que se ejecutarán cuando la promesa se cumpla (fulfilled).
Propósito: Encadenar el siguiente paso en la secuencia asíncrona.
    ¿Cómo soluciona el problema? Cuando una función dentro de un .then() retorna un valor, ese valor se envuelve automáticamente en una nueva promesa. Esto permite que la siguiente función .then() se adjunte al resultado de la anterior, creando una cadena vertical limpia

- B. .catch(onRejected)
El método .catch() es el gran salvador del manejo de errores que era tan repetitivo en el Callback Hell. Se utiliza para adjuntar un callback que se ejecutará si la promesa es rechazada (rejected).
Propósito: Manejar cualquier error que ocurra en cualquier punto de la cadena de .then() anteriores.
    ¿Cómo soluciona el problema? Centraliza el manejo de errores. En lugar de escribir un if (error) { ... } repetitivo en cada nivel de anidación, solo necesitas un .catch() al final de la cadena. Si cualquier paso falla, la ejecución salta inmediatamente a este único bloque de .catch().

- C. .finally(onSettled)
El método .finally() se ejecuta cuando la promesa ha sido establecida (settled), es decir, no importa si terminó con éxito (fulfilled) o con un error (rejected).
Propósito: Realizar operaciones de limpieza.
    Ejemplo: Se usa comúnmente para acciones que deben ejecutarse siempre, como: ocultar un spinner de carga, cerrar una conexión o liberar recursos, sin importar si los datos se obtuvieron o no.
*/
---

### Pregunta 5: Async/Await (Azúcar sintáctico)

* **5.1.** ¿Qué son las palabras clave **`async`** y **`await`**? ¿Qué problema vienen a solucionar o mejorar en comparación con el uso de `.then()` y `.catch()`?
* **5.2.** A menudo se dice que `async/await` es "azúcar sintáctico" sobre las Promesas. ¿Qué significa esta afirmación? Explícalo con tus palabras.
* **5.3.** Tomando como base el código que creaste para la pregunta 4.3, reescríbelo utilizando la sintaxis `async/await` y un bloque `try...catch` para manejar tanto el caso de éxito como el de error.

**[ESPACIO PARA TU RESPUESTA 5]**
/*
- 5.1 ASYNC - AWAIT
Son dos palabras clave que trabajan juntas para permitirte escribir código asíncrono que se ve y se lee como si fuera código síncrono (código que se ejecuta línea por línea, de arriba abajo).

*A. Palabra clave async*
Se coloca antes de la declaración de una función (ej: async function miFuncion() { ... }).
Su principal efecto es asegurar que la función siempre devolverá una Promesa. Si la función devuelve un valor simple (no una Promesa), JavaScript la envuelve automáticamente en una Promesa que se resuelve con ese valor.

*B. Palabra clave await*
Solo puede ser utilizada dentro de una función marcada como async.
Su trabajo es pausar temporalmente la ejecución de la función async hasta que la Promesa a su derecha se resuelva (fulfilled) o se rechace (rejected).
Una vez que la promesa se resuelve, await "desempaca" el valor de la promesa y lo asigna a una variable, permitiendo que la función async continúe.

*La mejora sobre .then() y .catch()*
async/await soluciona o mejora dos grandes problemas de las cadenas de .then() y .catch()
    *Legibilidad (Adiós a las Cadenas):* Las largas cadenas de .then().then().then() pueden ser difíciles de seguir visualmente. Con async/await, el código se lee de forma plana y secuencial, como si fuera una receta paso a paso
    *Manejo de Errores (El try...catch Clásico):* Con .then() y .catch(), el manejo de errores es una estructura separada. Con async/await, se puede usar la estructura de control de errores try...catch que ya conoces de la programación síncrona, envolviendo el código asíncrono. Esto es mucho más intuitivo y evita errores

- 5.2 AZUCAR SINTACTICO
La afirmación de que async/await es "azúcar sintáctico" sobre las Promesas significa que async/await es simplemente una manera más bonita y cómoda de escribir código que, en realidad, está ejecutándose como Promesas y .then() por debajo.

El Proceso Base (La Promesa): Tienes que moler el café, calentar el agua, preparar el café, calentar la leche, y combinarlos. Este es el proceso base, largo y laborioso (como escribir las cadenas de .then()).

El Azúcar Sintáctico (async/await): Es el botón de una cafetera automática que dice "Latte".

- 5.3 CÓDIGO ASYNC/ AWAIT
Manejo de errores con async/await

async function ejecutar() {
  try {
    const datos = await llamadaAsincrona();
    // Si hay un error en la línea anterior,
    // la ejecución salta DIRECTAMENTE al 'catch'.
  } catch (error) {
    console.error("Algo salió mal en la llamada:", error);
  }
}

*/