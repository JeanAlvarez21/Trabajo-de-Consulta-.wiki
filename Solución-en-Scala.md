Una vez comprendidos los conceptos básicos del método Simpson, crearemos una función en Scala con el nombre de "integración" en donde aplicaremos dicho método para calcular el aproximado de cualquier función f(x).

Si recordamos la fórmula general del método Simpson 





```scala
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  result
}

```