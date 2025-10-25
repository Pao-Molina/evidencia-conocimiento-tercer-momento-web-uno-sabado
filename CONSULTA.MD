# Cuestionario: Asincronismo y Consumo de APIs en JavaScript

*A continuación, responde cada una de las siguientes preguntas. Recuerda hacer un commit por cada pregunta principal que completes.*

### Pregunta 1: El Call Stack

* **1.1.** ¿Qué es el **Call Stack** en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.
* **1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

**[ESPACIO PARA TU RESPUESTA 1]**
/*1.1 CALL STACK
También conocido como "Pila de Tareas", es una estructura de datos fundamental que utiliza el motor de JavaScript para rastrear la ejecución de las funciones en un código. La función principal del Call Stack es saber qué función se está ejecutando en este preciso momento y qué función debe reanudarse en cuanto la actual termine.

El mecanismo funciona así:
    -->Push (Empujar): Cuando tu código llama (invoca) a una función, JavaScript la "empuja" (añade) a la cima de la pila.
    -->Ejecución: El motor de JavaScript siempre ejecuta la función que se encuentra en la cima de la pila.
    -->Pop (Sacar): Cuando esa función termina (ya sea porque llega a su fin o porque encuentra una instrucción return), JavaScript la "saca" (elimina) de la cima de la pila.
    -->Reanudación: El control regresa a la función que estaba justo debajo en la pila, la cual se convierte en la nueva cima y continúa su ejecución.

Analogía: Eres un Chef que debe realizar sus tareas de manera ordenada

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


1.2 MAXUMUM CALL STACK SIZE EXCEEDED

Este error, también conocido popularmente como Stack Overflow, ocurre cuando el Call Stack (la Pila de Llamadas) se llena por completo y, literalmente, se desborda. El Call Stack es una estructura con memoria limitada y finita. No puedes apilar funciones indefinidamente.
El error se produce cuando sigues "empujando" (push) nuevas llamadas a funciones en la pila, una tras otra, sin que ninguna de las funciones anteriores termine y sea "sacada" (pop).

La causa más común, y la forma más fácil de provocarlo, es mediante una recursión infinita. Esto sucede cuando una función se llama a sí misma repetidamente, pero el programador olvidó incluir una "condición de salida" (o "caso base") que le diga a la función cuándo debe dejar de llamarse

CÓDIGO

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

---

### Pregunta 3: El Mundo de las APIs 

* **3.1.** ¿Qué es una **API** ? Explícalo de forma sencilla, como si se lo estuvieras explicando a alguien que no es programador.
* **3.2.** ¿Qué es una **API REST**? Describe brevemente sus características principales o principios.
* **3.3.** ¿Qué es un **Endpoint**? En el contexto de la API de Rick and Morty (`https://rickandmortyapi.com/api/character/2`), ¿qué parte de la URL representa el endpoint y qué información específica esperarías obtener de él?
* **3.4.** ¿Para qué sirve una herramienta como **Postman** o **Thunder Client** (la extensión de VS Code)? Describe su función principal en el desarrollo de software.
* **3.5. Códigos de Estado HTTP:** Investiga y explica qué representa cada una de las siguientes familias de códigos de estado. Para cada familia, menciona al menos un ejemplo de código específico y lo que significa. 🆕
    * **Codigos (100-199):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (200-299):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (300-399):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (400-499):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (500-599):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**[ESPACIO PARA TU RESPUESTA 3]**

---

### Pregunta 4: Las Promesas (La solución elegante)

* **4.1.** ¿Qué es una **Promesa (`Promise`)** en JavaScript? Describe detalladamente sus tres estados posibles: `pending`, `fulfilled` y `rejected`.
* **4.2.** ¿Cómo resuelven las promesas el problema del "Callback Hell"? Explica el papel que juegan los métodos `.then()`, `.catch()` y `.finally()` en el manejo de una promesa.

**[ESPACIO PARA TU RESPUESTA 4]**

---

### Pregunta 5: Async/Await (Azúcar sintáctico)

* **5.1.** ¿Qué son las palabras clave **`async`** y **`await`**? ¿Qué problema vienen a solucionar o mejorar en comparación con el uso de `.then()` y `.catch()`?
* **5.2.** A menudo se dice que `async/await` es "azúcar sintáctico" sobre las Promesas. ¿Qué significa esta afirmación? Explícalo con tus palabras.
* **5.3.** Tomando como base el código que creaste para la pregunta 4.3, reescríbelo utilizando la sintaxis `async/await` y un bloque `try...catch` para manejar tanto el caso de éxito como el de error.

**[ESPACIO PARA TU RESPUESTA 5]**