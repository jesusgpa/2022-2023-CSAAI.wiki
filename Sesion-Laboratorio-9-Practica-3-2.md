# Sesión Laboratorio 9: Práctica 3-2

* **Tiempo**: 2h
* **Fecha**: Martes, 28 de Marzo de 2023
* **Objetivos de la sesión**:
  * Posicionar el proyectil
  * Posicionar el objetivo
  * Añadir un botón de lanzar y de inicio
  * Obtener las ecuaciones de movimiento en el canvas.

## Contenido

* [Introducción](#introducci%C3%B3n)
* [¡A practicar!](#a-practicar)
* [Resumen de tareas a realizar](#resumen-de-tareas-a-realizar)  
* [Conclusiones](#conclusiones)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Como si fuese una receta de cocina, vamos a recordar los elementos básicos que vamos a necesitar y dónde encontrarlos.


Empezamos por el esqueleto del programa de animación, debe seguir esta estructura:

```javascript
//-- Declaración de variables y objetos

//-- Obtención del canvas y de los elementos HTML a usar

//-- Función principal de actualización
function update() 
{
  //-- Implementación del algoritmo de animación:

  //-- 1) Actualizar posición de los elementos

  //-- 2) Borrar el canvas

  //-- 3) Pintar los elementos en el canvas

  //-- 4) Repetir
  requestAnimationFrame(update);
}

//-- Otras funciones....

//-- Hay que llamar a update la primera vez
update();
```

Vamos a necesitar un canvas donde empezar colocar los elementos, y para eso necesitamos un documento html.

```html

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tiro parabólico</title>

    <!-- Hoja de estilo -->
    <link rel="stylesheet" href="tp1.css">

    <!-- Código javascript -->
    <script src="tp1.js" defer></script>

</head>
<body>


    <h1>Tiro parabólico</h1>
    <canvas id="ctiro"></canvas>

    <input type="button" id="btnLanzar" value="Lanzar">
    <input type="button" id="btnIniciar" value="Iniciar">

</body>
</html>

```

Y algo de CSS.


/* 
Estilos para el campo de tiro
*/  

#ctiro {
  background-color: lightblue;
  border-style: solid;
  border-width: 1px;
  border-color: black;
  border-radius: 5px;
}




## ¡A practicar!

Para guiarte en la práctica se proponen las siguientes actividades:

### Ejercicio 1: Teclas


[Sesión 6 Animaciones](https://github.com/jesusgpa/2022-2023-CSAAI/wiki/Sesion-6-Animaciones)


Prueba los ejemplos **4** y **5** de la [sesión 7: HTML (2)](https://github.com/jesusgpa/2021-2022-CSAAI/wiki/Sesion-7-HTML-Parte-2) sobre el manejo del teclado. 

Súbelos a tu repositorio en la carpeta P3/S7

### Ejercicio 2: Sonidos

Prueba el ejemplo **6** de la [Sesión 7: HTML (2)](https://github.com/jesusgpa/2021-2022-CSAAI/wiki/Sesion-7-HTML-Parte-2) sobre los sonidos. 


### Si has pensado en añadir sonidos 

Estos son los **sonidos del rebote** de la pelota en la raqueta y en las paredes en el juego original del **PONG** por si los quieres utilizar para hacer pruebas:

* [Pong-raqueta.mp3](https://github.com/Obijuan/2019-2020-CSAAI-Practicas/raw/master/P3/L9/pong-raqueta.mp3)
* [Pong-rebote.mp3](https://github.com/Obijuan/2019-2020-CSAAI-Practicas/raw/master/P3/L9/pong-rebote.mp3)
* [Pong-tanto.mp3](https://github.com/Obijuan/2019-2020-CSAAI-Practicas/raw/master/P3/L9/pong-tanto.mp3)



## Resumen de tareas a realizar

- [ ] Haz los ejercicios del 3 al 6 propuestos en esta sesión (L9). Súbelos con los nombres que quieras al directorio P3/L9
- [ ] Piensa cómo podrías implementar los ladrillos


## Conclusiones

Con esta sesión puedes empezar a posicionar los elementos básicos en el canvas y añadir un movimiento básico.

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