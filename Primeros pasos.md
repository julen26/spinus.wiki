Para empezar a utilizar **Spinus**, solo se necesita crear un fichero _HTML_ con el siguiente contenido:
```
<canvas id="canvas1" width="640" height="480"></canvas>
<script src="../release/spinus-graphics.js"></script>
<script>
    var context = new sp.Context("canvas1");
	
    context.clear(new sp.Color(192, 192, 192));
	
    var text = new sp.Text("Hello world", 200, 64, "arial", 36);
    text.setPosition(232, 222);
	
    context.draw(text);
</script>
```
Primero, se crea el `Context` pasando como parámetro el identificador del canvas sobre el que se dibujará todo el contenido gráfico. Este objeto principal es el que ofrece todos los métodos necesarios para el renderizado de componentes.

A continuación, se utiliza el método `clear` que limpia todo el _canvas_ con el color especificado. El parámetro requerido es un objeto `Color` que utiliza los componentes _RGB_ para trabajar con los colores.

Las próximas dos líneas crean un objeto `Text` con los parámetros necesarios (texto, ancho, alto, fuente, tamaño) y después, establece la posición mediante un método heredado de la clase base `setPosition(x, y)`.

Finalmente, se llama al método `draw`de la clase `Context`para dibujar el elemento que se le pasa como parámetro.

Este es un sencillo ejemplo que muestra que no es necesario nada especial para empezar a utilizar **Spinus**. Más adelante se verá de dónde provienen los métodos utilizados para el dibujado.

Siguiente tema: [[Ejecutar online]]
