# Descripción:
La integración numérica desempeña un papel fundamental en la aproximación de áreas bajo curvas, uno de los métodos de integración numérica se denomina como Simpson 1/3. 

El método Simpson se utiliza para aproximar el valor de una integral definida, destaca por su eficacia en el caso de funciones suaves y bien comportadas, además, gráficamente el método Simpson usa segmentos en forma de parábolas en lugar de líneas rectas para aproximar el área bajo la curva de una función. 

A pesar de que este método destaca por su simplicidad y eficacia, su rendimiento puede verse afectado por la naturaleza de la función y puede no ser la elección óptima en todos los casos.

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



***


# Solución en Scala:
Una vez comprendidos los conceptos básicos del método Simpson, crearemos una función en Scala con el nombre de `integracion `en donde aplicaremos dicho método para calcular el aproximado de cualquier función f(x).

### Tipo de dato que devolverá la función `integracion `
Como y pudimos corroborar en el ejemplo anterior, el resultado que nos arroja el método Simpson es un numero real, por lo tanto y para tener una mayor aproximación al resultado, debemos programar nuestra función `integracion ` para que regrese un valor de tipo Double (real), esto también para hacer posible que se pueda calcular de manera más precisa el margen de error que exista con nuestro resultado y el resultado deseado.


### ¿Cuáles son los parámetros que recibe la función? 

Si recordamos la fórmula general del método Simpson 

$$
\int_{a}^{b} f(x) dx ≅ (b − a) \frac{(a) + 4f(x̄) + f(b)}{6}
$$


Notaremos que son 3 los parámetros que necesitamos para poder realizar cualquier integral, los cuales son los siguientes:
- Limites: Dos de estos tres parámetros son los limites del intervalo sobre el cual se calculará la integral, estos vendrías a ser las variables a y b 
```scala
val a = 3
val b = 5
```
- Función f(x): Necesitamos contar con la función que deseamos integrar.
```scala
def f(x: Double): Double = -x * x + 8 * x - 12
```

Otros elementos que necesitaremos son la media aritmética (x̄), de la que recordemos necesitamos saber los limites de nuestra integral para poder calcularla, por ello podremos programar el calculo de esta variable dentro de nuestra función `integracion ` y guardar el resultado en una variable llamada "h" para poder colocar este valor en la formula general de Simpson

```scala
 val h = (a + b) / 2
```

Ahora solo nos quedaría programar la formula general de Simpson para que se realice la evaluación de la integral con los parámetros que estamos ingresando en esta la función `integracion ` y al resultado de la integración la guardaremos en la variable "result".
```scala
val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  result
```
Una vez teniendo claros estos aspectos ya podemos empezar a codificar nuestra función `integracion `, colocamos los parámetros a, b que son valores de tipo Double (real) y la función que deseamos integrar que recibe un parámetro de tipo Double (real) y nos retornara de igual manera un tipo de dato Double (real), por lo tanto, definiremos que nuestra función `integracion ` también nos debe retornar un dato de tipo Double (real), dentro del cuerpo de la función definimos el calculo de la media aritmética (x̄) y la fórmula general de Simpson.

Quedándonos de la siguiente manera:

```scala
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  result
}
```

Finalmente, podemos llamar la función `integracion ` de la siguiente manera: 
```scala
integracion(a,b,f)
```
### Calculo del error que se presenta en cada aproximación

Como previamente se describió,  el tipo de dato que retorna la función `integracion ` es de tipo Double (real) para poder calcular el error que existe, para ello crearemos una función llamada `margenError` que recibirá 2 parámetros,  como lo son el valor deseado, y el valor obtenido con nuestra función `integracion `.

El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, en Scala queda expresado de la siguiente forma:
```scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
```
Finalmente, para llamar esta función lo realizamos del siguiente modo:  
```scala
margenError(7.33, integracion(a,b,f))
```

***

# Resolucion de los ejercicios planteados 
Aproxima el valor de las siguientes integrales definidas usando la función
integracion


## Ejecicio 1: 

$$
\int_{3}^{5} (-x^2 + 8x - 12) dx ≅ 7.33
$$

```scala
val a = 3
val b = 5
def f(x: Double): Double = -x * x + 8 * x - 12
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  result
}
integracion(a,b,f)    // Retorna: 7.333333333333333
```
### Margen de error de la aproximación: 
```scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(7.33, integracion(a,b,f))  // Retorna: 0.0033333333333329662
```

## Ejecicio 2: 

$$
\int_{0}^{2} 3x^2 dx ≅ 8
$$

```scala
val a = 0
val b = 2
def f(x: Double): Double = 3 * Math.pow(x,2)
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  result
}
integracion(a,b,f)  // Retorna: 8.0
```
### Margen de error de la aproximación: 
```scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(8, integracion(a,b,f))  // Retorna: 0.0
```

## Ejecicio 3: 
$$
\int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4)dx ≅ 3.333
$$

```scala
val a = -1
val b = 1
def f(x: Double): Double = x + (2 * Math.pow(x,2)) - (Math.pow(x,3)) + (5 * Math.pow(x,4))
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  result
}
integracion(a,b,f)  // Retorna: 4.666666666666667
```
### Margen de error de la aproximación: 
```scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(3.333, integracion(a,b,f))  //Retorna: 1.3336666666666668
```
## Ejecicio 4:
$$
\int_{1}^{2} \frac{2x + 1}{x^2 + x}dx ≅ 1.09861
$$

```scala
val a = 1
val b = 2
def f(x: Double): Double = (2 * x + 1)/(Math.pow(x,2) + x)
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  result
}
integracion(a,b,f)  // Retorna: 1.0999999999999999
```
### Margen de error de la aproximación: 
```scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(1.09861, integracion(a,b,f))  //Retorna: 0.0013899999999997803
```

## Ejecicio 5:
$$
\int_{0}^{1} e^xdx ≅ 1.71828
$$
```scala
val a = 0
val b = 1
def f(x: Double): Double = Math.pow(2.71828,x)
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  result
}
integracion(a,b,f)  // Retorna: 1.7188604774611995
```
### Margen de error de la aproximación: 
```scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(1.71828, integracion(a,b,f))  // Retorna: 5.804774611994912E-4
```
## Ejecicio 6:
$$
\int_{2}^{3} \frac{1}{\sqrt{x - 1}}dx ≅ 0.828427
$$
```scala
val a = 2
val b = 3
def f(x: Double): Double = 1/sqrt(x-1)
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  result
}
integracion(a,b,f)  // Retorna: 0.8288488508162422
```
### Margen de error de la aproximación: 
```scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(0.828427, integracion(a,b,f))  // Retorna: 4.2185081624213083E-4
```
## Ejecicio 7:
$$
\int_{0}^{1} \frac{1}{1 + x^2}dx ≅ 0.785398
$$
```scala
val a = 0
val b = 1
def f(x: Double): Double = 1/(1 + Math.pow(x,2))
def integracion(a: Double, b: Double, f: Double => Double): Double = {
  val h = (a + b) / 2
  val result = (b - a) * (f(a) + 4 * f(h) + f(b)) / 6
  result
}
integracion(a,b,f)   // Retorna: 0.7833333333333333
```
### Margen de error de la aproximación: 
```scala
def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)
margenError(0.785398, integracion(a,b,f))  // Retorna: 0.0020646666666667146
```