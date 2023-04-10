# Sesión Laboratorio 10: Práctica 4-1

* **Tiempo**: 2h
* **Fecha**: Martes, 11 de Abril de 2023
* **Objetivos de la sesión**:
  * Presentar la práctica memory

## Contenido

* [Introducción](#introducci%C3%B3n)
* [Elementos básicos de la práctica](#Elementos-básicos-de-la-practica)
* [Resumen de tareas a recomendadas](#resumen-de-tareas-recomendadas)  
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Con esta práctica aumentaremos nuestros conocimientos de javascript y también mejoraremos la memoria.

El juego consiste en dar vuelta a cada una de las cartas para tratar de encontrar la pareja correspondiente.

Cuando encontramos la pareja correcta las cartas se quedan visibles.

Pero si fallamos se vuelven a ocultar.

El tiempo seguirá corriendo hasta que encontremos todas las parejas.

En esta **animación** puedes ver cómo quedaría el juego terminado.

 ![](https://github.com/jesusgpa/2022-2023-CSAAI/raw/main/L10/Images/emparejando-cartas.gif)


Si no te gusta la fruta no hay problema, puedes utilizar las imágenes que tú quieras.

## Elementos básicos de la práctica

Comenzaremos por montar la estructura en nuestro documento html.

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title> Memory </title>

        <link rel="stylesheet" href="memory.css" />
        <script src="memory-game.js" defer></script>
    </head>
    <body>
        <div class="game">
            <div class="controles">
                <button>Comenzar</button>
                <div class="display">
                    <div class="movimientos">0 movimientos</div>
                    <div class="timer">tiempo: 0 sec</div>
                </div>
            </div>
            <div class="grid-container">
                <div class="tablero" grid-dimension="4"></div>
                <div class="win">¡Has Ganado!</div>
            </div>
        </div>
    </body>
</html>

```

* Fíjate como separamos html, css y javascript. Necesitarás otros dos ficheros que puedes guardar en la misma carpeta o en una carpeta de recursos.
* Tendremos un contenedor para el juego el div "game". Que tiene dos partes bien diferenciadas, los controles y el tablero.
* Cada click para descubrir una carta cuenta como un movimiento, que se acumulará en el contador de movimientos.
* Si te fijas, el div "tablero" tiene una atributo "grid-dimension" que tiene un valor inicial de 4. Esto nos permitirá definir las dimensiones mediante código javascript.


## ¡A practicar!



## Resumen de tareas recomendadas

- [ ] Haz los ejercicios propuestos en esta sesión. 

No olvides subir todas las pruebas que hagas al repo, en la carpeta P3. 

Aunque sean pruebas temporales que luego no formen parte del juego, súbelas. 

Son una prueba objetiva de tu trabajo y de tus "horas de vuelo".


## Conclusiones

Con lo que se ha indicado en esta sesión deberías ser capaz de empezar a plantear tu juego.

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