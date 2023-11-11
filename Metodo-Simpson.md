### Descripción:
La integración numérica desempeña un papel fundamental en la aproximación de áreas bajo curvas, uno de los métodos de integración numérica se denomina como Simpson 1/3. 

El método Simpson se utiliza para aproximar el valor de una integral definida, destaca por su eficacia en el caso de funciones suaves y bien comportadas, además, gráficamente el método Simpson usa segmentos en forma de parábolas en lugar de líneas rectas para aproximar el área bajo la curva de una función. 

### Fórmula General:
Este método estable lo siguiente:


$$
\int_{a}^{b} f(x) dx ≅ (b − a) \frac{(a) + 4f(x̄) + f(b)}{6}
$$


En donde x̄ es el punto medio entre los limites a y b, se obtiene de la siguiente forma:  

$$ 
x̄ = \frac{a + b}{2} 
$$


### Ejemplo: 
Un ejemplo de aproximación es el siguiente:

$$
\int_{3}^{5} (-x^2 + 8x - 12) dx ≅ 7.33
$$

A pesar de que este método destaca por su simplicidad y eficacia, su rendimiento puede verse afectado por la naturaleza de la función y puede no ser la elección óptima en todos los casos.


***


## Solución en Scala:
Una vez comprendidos los conceptos básicos del método Simpson, crearemos una función en Scala con el nombre de "integración" en donde aplicaremos dicho método para calcular el aproximado de cualquier función f(x).

Si recordamos la fórmula general del método Simpson 





```scala
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  result
}

```
