# Sesión Laboratorio 11: Práctica 4-2

* **Tiempo**: 2h
* **Fecha**: Martes, 13 de Abril de 2023
* **Objetivos de la sesión**:
  * Implementar la lógica de juego

## Contenido

* [The memory, el juego](#the-memory-el-juego)
* [Resumen de tareas a recomendadas](#resumen-de-tareas-recomendadas)  
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## The memory, el juego

Ahora que ya hemos calentado y hemos puesto las bases para nuestro juego, vamos a empezar a desarrollar la lógica.

### Elementos y estados

Como siempre empezaremos por encontrar los elementos dentro del documento, y definir cómo vamos a gestionar el estado en el que se encuentra el juego.

```js
const selectors = {
    gridContainer: document.querySelector('.grid-container'),
    tablero: document.querySelector('.tablero'),
    movimientos: document.querySelector('.movimientos'),
    timer: document.querySelector('.timer'),
    comenzar: document.querySelector('button'),
    win: document.querySelector('.win')
}

const state = {
    gameStarted: false,
    flippedCards: 0,
    totalFlips: 0,
    totalTime: 0,
    loop: null
}
```

Esto nos permitirá reutilizar los selectores tantas veces como necesitemos.

Y en el caso del estado, necesitamos gestionar 5 valores diferentes.

* gameStarted. Un booleano para controlar si hemos pulsado el botón de empezar o no, o también si hemos hecho pulsado para girar alguna carta.
* flippedCards. Lo utilizaremos para acumular el número de cartas que giramos. Solo podemos girar dos cartas en cada intento. Si hemos acertado, se quedan giradas, pero si hemos fallado se vuelven a ocultar.
* totalFlips y totalTime. Nos servirá para contar el número de giros total, y el tiempo que ha pasado desde que iniciamos el juego respectivamente.
* loop. Lo utilizaremos para llevar la cuenta del tiempo.

### El tablero de juego

```js
const generateGame = () => {
    const dimensions = selectors.tablero.getAttribute('grid-dimension')

    //-- Nos aseguramos de que el número de dimensiones es par
    // y si es impar lanzamos un error
    if (dimensions % 2 !== 0) {
        throw new Error("Las dimensiones del tablero deben ser un número par.")
    }

    //-- Creamos un array con los emojis que vamos a utilizar en nuestro juego
    const emojis = ['🥔', '🍒', '🥑', '🌽', '🥕', '🍇', '🍉', '🍌', '🥭', '🍍']
    
    //-- Elegimos un subconjunto de emojis al azar, así cada vez que comienza el juego
    // es diferente.
    // Es decir, si tenemos un array con 10 emojis, vamos a elegir el cuadrado de las
    // dimensiones entre dos, para asegurarnos de que cubrimos todas las cartas
    const picks = pickRandom(emojis, (dimensions * dimensions) / 2) 

    //-- Después descolocamos las posiciones para asegurarnos de que las parejas de cartas
    // están desordenadas.
    const items = shuffle([...picks, ...picks])
    
    //-- Vamos a utilizar una función de mapeo para generar 
    //  todas las cartas en función de las dimensiones
    const cards = `
        <div class="tablero" style="grid-template-columns: repeat(${dimensions}, auto)">
            ${items.map(item => `
                <div class="card">
                    <div class="card-front"></div>
                    <div class="card-back">${item}</div>
                </div>
            `).join('')}
       </div>
    `
    
    //-- Vamos a utilizar un parser para transformar la cadena que hemos generado
    // en código html.
    const parser = new DOMParser().parseFromString(cards, 'text/html')

    //-- Por último, vamos a inyectar el código html que hemos generado dentro de el contenedor
    // para el tablero de juego.
    selectors.tablero.replaceWith(parser.querySelector('.tablero'))
}
```
Vamos a ver paso a paso qué hace generateGame().

* Obtenemos las dimensiones del atributo que hemos definido en el div *tablero*.
* Lo primero es asegurarnos de que las dimensiones es un número par.
* Después creamos el array de emojis, para el ejemplo estamos utilizando frutas, pero puedes utilizar los emojis que quieras mientras sean diferentes.
* Procura el número de emojis sea suficiente para poder elegir un subconjunto diferente cada vez que se inicia el juego.

A continuación elegimos un conjunto de emojis al azar para formar las parejas con *pickRandom()*.

Que es la función que puedes ver a continuación:

```js
const pickRandom = (array, items) => {
    // La sintaxis de tres puntos nos sirve para hacer una copia del array
    const clonedArray = [...array]
    // Random picks va almacenar la selección al azar de emojis
    const randomPicks = [] 

    for (let index = 0; index < items; index++) {
        const randomIndex = Math.floor(Math.random() * clonedArray.length)
        // Utilizamos el índice generado al azar entre los elementos del array clonado
        // para seleccionar un emoji y añadirlo al array de randompicks.
        randomPicks.push(clonedArray[randomIndex])
        // Eliminamos el emoji seleccionado del array clonado para evitar que 
        // vuelva a salir elegido con splice.
        // 0 - Inserta en la posición que le indicamos.
        // 1 - Remplaza el elemento, y como no le damos un nuevo elemento se queda vacío.
        clonedArray.splice(randomIndex, 1)
    }

    return randomPicks
}
```
Después nos aseguramos de que las parejas están descolocadas utilizando la función *shuffle()*. 

Que está basado en un algoritmo clásico de intercambio de posiciones en un array.

```js
const shuffle = array => {
    const clonedArray = [...array]

    // Intercambiamos las posiciones de los emojis al azar para desorganizar el array
    // así nos aseguramos de que las parejas de emojis no están consecutivas.
    // Para conseguirlo utilizamos un algoritmo clásico de intercambio y nos apoyamos
    // en una variable auxiliar.
    for (let index = clonedArray.length - 1; index > 0; index--) {
        const randomIndex = Math.floor(Math.random() * (index + 1))
        const original = clonedArray[index]

        clonedArray[index] = clonedArray[randomIndex]
        clonedArray[randomIndex] = original
    }

    return clonedArray
}
```

Por último, ahora que hemos elegido el subconjunto de emojis que queremos utilizar, y hemos desordenado las parejas.

Vamos a generar el código para cada carta y a inyectarlo dentro del tablero.

Para eso utilizamos una función de mapeo que nos producirá una cadena con el código para el tablero.

Antes de inyectar el código lo tenemos que traducir a código html, así nos aseguramos de añadir nuevo código al documento sin problemas, para eso utilizaremos [DomParser](https://developer.mozilla.org/es/docs/Web/API/DOMParser).

Una vez listo, añadimos las cartas al documento.

Lo que veremos serán todas las cartas una a continuación de otra y volteadas.

Pero si miramos el código, veremos que son cartas diferentes y desorganizadas.

![](https://github.com/jesusgpa/2022-2023-CSAAI/raw/main/L11/Images/memory-01.png)

Ya tenemos listo el tablero de juego.

## Eventos

Ha llegado el momento de añadir la funcionalidad para empezar a jugar.

Y para eso vamos a necesitar enlazar algunas funciones a determinados eventos.

Como por ejemplo, hacer clic en un carta.

```js
const attachEventListeners = () => {
    document.addEventListener('click', event => {
        // Del evento disparado vamos a obtener alguna información útil
        // Como el elemento que ha disparado el evento y el contenedor que lo contiene
        const eventTarget = event.target
        const eventParent = eventTarget.parentElement

        // Cuando se trata de una carta que no está girada, le damos la vuelta para mostrarla
        if (eventTarget.className.includes('card') && !eventParent.className.includes('flipped')) {
            flipCard(eventParent)
        // Pero si lo que ha pasado es un clic en el botón de comenzar lo que hacemos es
        // empezar el juego
        } else if (eventTarget.nodeName === 'BUTTON' && !eventTarget.className.includes('disabled')) {
            startGame()
        }
    })
}

// Generamos el juego
generateGame()

// Asignamos las funciones de callback para determinados eventos
attachEventListeners()

```

Cuando generamos código de manera dinámica para inyectarlo en el documento, nos tenemos que asegurar de que enlazamos la funcionalidad a los eventos una vez hemos añadido los elementos y no antes.

Pero una vez que el juego está generado con *generateGame()*.

Es el momento de enlazar las funciones a los eventos, y para eso utilizamos una única función *attachEventListeners()*.

Dentro de *attachEventListeners()* llamaremos a diferentes funciones en función del origen del evento.

* flipCard. Para voltear la carta si está oculta.
* startGame. Para comenzar con el juego si el botón no está deshabilitado.

### Comenzamos el juego con *startGame()*

Necesitamos esta función para poner el juego en el estado de inicio y arrancar el cronómetro.

Una vez iniciado el bucle de juego con [setInterval()](https://developer.mozilla.org/es/docs/Web/API/setInterval), esto nos permite actualizar el display dentro del bucle a cada segundo.

```js
const startGame = () => {
    // Iniciamos el estado de juego
    state.gameStarted = true
    // Desactivamos el botón de comenzar
    selectors.comenzar.classList.add('disabled')

    // Comenzamos el bucle de juego
    // Cada segundo vamos actualizando el display de tiempo transcurrido
    // y movimientos
    state.loop = setInterval(() => {
        state.totalTime++

        selectors.movimientos.innerText = `${state.totalFlips} movimientos`
        selectors.timer.innerText = `tiempo: ${state.totalTime} sec`
    }, 1000)
}
```

### Girando cartas con *flipCard()*

```js
const flipCard = card => {
    state.flippedCards++
    state.totalFlips++

    if (!state.gameStarted) {
        startGame()
    }

    if (state.flippedCards <= 2) {
        card.classList.add('flipped')
    }

    if (state.flippedCards === 2) {
        const flippedCards = document.querySelectorAll('.flipped:not(.matched)')

        if (flippedCards[0].innerText === flippedCards[1].innerText) {
            flippedCards[0].classList.add('matched')
            flippedCards[1].classList.add('matched')
        }

        setTimeout(() => {
            flipBackCards()
        }, 1000)
    }
}
```


```js
const flipBackCards = () => {
    document.querySelectorAll('.card:not(.matched)').forEach(card => {
        card.classList.remove('flipped')
    })

    state.flippedCards = 0
}
```

### ¿He ganado?


```js
    // Cuando no quedan cartas por girar hemos ganado
    if (!document.querySelectorAll('.card:not(.flipped)').length) {
        setTimeout(() => {
            selectors.gridContainer.classList.add('flipped')
            selectors.win.innerHTML = `
                <span class="win-text">
                    ¡Has ganado!<br />
                    con <span class="highlight">${state.totalFlips}</span> movimientos<br />
                    en un tiempo de <span class="highlight">${state.totalTime}</span> segundos
                </span>
            `

            clearInterval(state.loop)
        }, 1000)
    }
```

Debemos añadir esta condición a *flipCard()* que quedará así.

```js

```


![](https://github.com/jesusgpa/2022-2023-CSAAI/raw/main/L11/Images/memory-02.png)


## ¡A practicar!

* Implementa paso a paso la lógica del juego.

## Resumen de tareas recomendadas

- [ ] Haz los ejercicios propuestos en esta sesión. 

No olvides subir todas las pruebas que hagas al repo, en la carpeta P4. 

Aunque sean pruebas temporales que luego no formen parte del juego, súbelas. 

Son una prueba objetiva de tu trabajo.


## Conclusiones

Con lo que se ha indicado en esta sesión deberías ser capaz de implementar la lógica de tu juego.

# Autor

 [Jesús Parrado Alameda](https://github.com/jesusgpa) (jesusgpa)

![](https://github.com/jesusgpa/2021-2022-CSAAI/blob/23bff53c666de0459fbda1577471627c595e996c/Portada/logos-urjc-gsyc-peloto-jderobot.png)
# Creditos
* Creado a partir del contenido generado por el profesor [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)
* Creado a partir del contenido generado por el profesor [Juan Gonzalez-Gomez](https://github.com/Obijuan)
# Licencia
![](https://github.com/jesusgpa/2021-2022-CSAAI/blob/23bff53c666de0459fbda1577471627c595e996c/Portada/attribution-share-alike-creative-commons-license.png)
# Enlaces
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)