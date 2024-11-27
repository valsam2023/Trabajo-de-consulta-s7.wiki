## TRABAJO DE CONSULTA ## 
Utilizando los conceptos expuestos anteriormente debe:

**1.** **Crear una función con nombre (integración) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:**

```Scala
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  val x: Double = (a + b) / 2 // Punto medio entre a y b
  ((b - a) / 6) * (f(a) + 4 * f(x) + f(b)) // Fórmula del método de Simpson 1/3
}
```

1. El tipo de dato que devolverá la función integración

Es una función que recibe un Double y devuelve un Double.

2. ¿Cuáles son los parámetros que recibe la función?

La función recibe una función de tipo double, y dos doubles que son a y b

**2.** **Aproxima el valor de las siguientes integrales definidas usando la función**
**integración creada en el paso 1.**

![image](https://github.com/user-attachments/assets/83c4bbd5-6c8c-4ac3-b9d5-40ffa3305e97)
```Scala
val res: Double = integracion(x => -x * x + 8 * x - 12, 3, 5)
```
Imprime:7.333333333333333


![image](https://github.com/user-attachments/assets/a0b37b56-9aa2-4a67-a4cd-bea2e0e07ff7)

```Scala
val res2: Double = integracion(x => 3 * x * x, 0, 2)
```

Imprime:8.0


![image](https://github.com/user-attachments/assets/97654fae-483c-4a00-bfb7-20e284b715c0)

```Scala
val res3: Double = integracion(x => x + 2 * x * x - x * x * x + 5 * math.pow(x, 4), -1, 1)
```

Imprime: 4.666666666666666


![image](https://github.com/user-attachments/assets/cff07351-d315-4b85-8b01-9a4130c41073)

```Scala
val res4: Double = integracion(x => (2 * x + 1) / (x * x + x), 1, 2)
```

Imprime: 1.0999999999999999


![image](https://github.com/user-attachments/assets/05264a6a-7179-4010-bb7d-16ddcdbfea65)

```Scala
val res5: Double = integracion(x => math.exp(x), 0, 1)
```


Imprime: 1.7188611518765928

![image](https://github.com/user-attachments/assets/f739252e-1e70-433f-bc55-a3448a091bfc)

```Scala
val res6: Double = integracion(x => 1 / math.sqrt(x - 1), 2, 3)
```

Imprime: 0.8288488508162422


![image](https://github.com/user-attachments/assets/f51ce5d5-c1e1-4c11-b6b4-911a8701164f)

```Scala
val res7: Double = integracion(x => 1 / (1 + x * x), 0, 1)
```

Imprime: 0.7833333333333333


**3. Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, así:**

![image](https://github.com/user-attachments/assets/96e98760-42b2-49f5-8483-0b86aa82adbb)


Para calcular el error, debes elaborar una función que haga el cálculo respectivo

```Scala
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  math.abs(valorEsperado - valorObtenido) // calcula el valor absoluto de la diferencia
}
```


Colocamos nuestros valores esperados

```Scala
val valorEsperado1: Double = 7.33
val valorEsperado2: Double = 8.0
val valorEsperado3: Double = 3.333
val valorEsperado4: Double = 1.09861
val valorEsperado5: Double = 1.71828
val valorEsperado6: Double = 0.828427
val valorEsperado7: Double = 0.785398
```

Y procedemos a calcular el error de cada integral

1.

```Scala
val error1: Double = calcularError(valorEsperado1, res)
```

Imprime: 0.0033333333333329662

2.

```Scala
val error2: Double = calcularError(valorEsperado2, res2)
```

Imprime: 0.0

3.

```Scala
val error3: Double = calcularError(valorEsperado3, res3)
```

Imprime: 1.333666666666666

4.

```Scala
val error4: Double = calcularError(valorEsperado4, res4)
```

Imprime: 0.0013899999999997803

5.

```Scala
val error5: Double = calcularError(valorEsperado5, res5)
```

Imprime: 5.811518765928003E-4

6.

```Scala
val error6: Double = calcularError(valorEsperado6, res6)
```

Imprime: 4.2185081624213083E-4

7.

```Scala
val error7: Double = calcularError(valorEsperado7, res7)
```

Imprime: 0.0020646666666667146


Muchas gracias :)