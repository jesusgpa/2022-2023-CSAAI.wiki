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
    movimientos: document.querySelector('.moviemientos'),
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
    const dimensions = selectors.board.getAttribute('data-dimension')

    if (dimensions % 2 !== 0) {
        throw new Error("The dimension of the board must be an even number.")
    }

    const emojis = ['🥔', '🍒', '🥑', '🌽', '🥕', '🍇', '🍉', '🍌', '🥭', '🍍']
    const picks = pickRandom(emojis, (dimensions * dimensions) / 2) 
    const items = shuffle([...picks, ...picks])
    const cards = `
        <div class="board" style="grid-template-columns: repeat(${dimensions}, auto)">
            ${items.map(item => `
                <div class="card">
                    <div class="card-front"></div>
                    <div class="card-back">${item}</div>
                </div>
            `).join('')}
       </div>
    `
    
    const parser = new DOMParser().parseFromString(cards, 'text/html')

    selectors.board.replaceWith(parser.querySelector('.board'))
}

```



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