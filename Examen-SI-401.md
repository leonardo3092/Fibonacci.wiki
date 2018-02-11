Recursividad Fibonacci

Objetivo:
Comprender el concepto de recursividad.
Escribir y utilizar métodos recursivos.
Determinar el caso base y el paso de recursividad en un
algoritmo recursivo.
Conocer cómo el sistema maneja las llamadas a métodos
recursivos.
Conocer las diferencias entre recursividad e iteración, y cuándo
es apropiado utilizar cada una.
Conocer las fi guras geométricas llamadas fractales, y cómo se
dibujan mediante la recursividad.
Conocer el concepto de “vuelta atrás” recursiva (backtracking),
y por qué es una técnica efectiva para solucionar problemas.

TEMA 1 Fibonacci en Java

La serie de Fibonacci,
0, 1, 1, 2, 3, 5, 8, 13, 21, …
empieza con 0 y 1, y tiene la propiedad de que cada número subsiguiente de Fibonacci es la suma de los dos
números Fibonacci anteriores. Esta serie ocurre en la naturaleza y describe una forma de espiral. La proporción
de números de Fibonacci sucesivos converge en un valor constante de 1.618…, un número denominado proporción
dorada, o media dorada. Los humanos tienden a descubrir que la media dorada es estéticamente placentera.
A menudo, los arquitectos diseñan ventanas, cuartos y edifi cios con una proporción de longitud-anchura en la
que se utiliza la media dorada.


![](https://drive.google.com/open?id=16Pclo3CdEi7AnADS0kxb0fjKNDC6Xbzz)

Codigo EN JAVA

package calculofibonacci;

public class CalculoFibonacci{
public long fibonacci( long numero ){
    if ( ( numero == 0 ) || ( numero == 1 ) ) // casos base
return numero;
else // paso recursivo
 return fibonacci( numero - 1 ) + fibonacci( numero - 2 );
 } // fin del método fibonacci

 public void mostrarFibonacci()
 {
for ( int contador = 0; contador <= 10; contador++ )
 System.out.printf( "Fibonacci de %d es: %d\n", contador,
 fibonacci( contador ) );
 } // fin del método mostrarFibonacci
 } // fin de la clase CalculoFibonacci

package calculofibonacci;

 public class PruebaFibonacci
{
 public static void main( String args[] )
{
CalculoFibonacci calculoFibonacci = new CalculoFibonacci();
 calculoFibonacci.mostrarFibonacci();
 } // fin de main
} //

Codigo en python

![](https://drive.google.com/open?id=1qkHNj-YRYGNsqA2VBC86dJfRdRKoD4aR)

def fib(n):
    a, b = 0,1
    while a < n:
        print(a, end=' ')
        a, b = b, a+b
    print()
fib(1000)

0 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987

TEMA 2 RECURSIVIDAD EN FACTORIAL

Escribimos un programa recursivo, para realizar un popular cálculo matemático. Considere el factorial de un
entero positivo n, escrito como n! (y se pronuncia como “factorial de n”), que viene siendo el producto n · (n – 1) · (n – 2) · … · 1
en donde 1! es igual a 1 y 0! se defi ne como 1. Por ejemplo, 5! es el producto 5 · 4 · 3 · 2 · 1, que es igual a 120.

![](https://drive.google.com/open?id=1ebcS7wdU1-Df_w2TKa24npbl5Ecw9jMu)

CODIGO EN JAVA
package calculofactorial;

public class CalculoFactorial
{
 // declaración recursiva del método factorial
 public long factorial( long numero )
 {
 if ( numero <= 1 ) // evalúa el caso base
 return 1; // casos base: 0! = 1 y 1! = 1
 else // paso recursivo
 return numero * factorial( numero - 1 );
 } // fin del método factorial

 // imprime factoriales para los valores del 0 al 10
 public void mostrarFactoriales()
 {
 // calcula los factoriales del 0 al 10
 for ( int contador = 0; contador <= 10; contador++ )
 System.out.printf( "%d! = %d\n", contador, factorial( contador ) );
 }
 }

package calculofactorial;

public class PruebaFactorial{

public static void main( String args[] )
{
CalculoFactorial calculoFactorial = new CalculoFactorial();
calculoFactorial.mostrarFactoriales();
} // fin del método main
}package calculofactorial;

public class PruebaFactorial{

public static void main( String args[] )
{
CalculoFactorial calculoFactorial = new CalculoFactorial();
calculoFactorial.mostrarFactoriales();
} // fin del método main
}

CODIGO EN PYTHON

![](https://drive.google.com/open?id=1ciYTy5XdgUDo80FyMKsF2Bms_kHy2e9n)

def factorial(x,n):
 if(n>0):
  x=factorial(x,n-1)
  x=x*n
 else:
  x=1
 return x
n=int(input("ingresa un numero  \n"))
x=1
x=factorial(x,n)
print (x)

ingresa un numero  
5
120

TEMA 3 ARREGLOS
Un arreglo es un tipo de datos que contiene varios elementos de un mismo tipo.

Cada elemento tiene asociado un índice, y puede ser tratado como si fuera una variable. La cantidad de elementos que tiene un arreglo es fija, y no puede cambiar durante la ejecución del programa.

MUNIDIMENSIONAL

CONCEPTO
Un arreglo multidimensional es un arreglo cuyos elementos tienen más de un índice.

El caso más simple son los arreglos bidimensionales, que tienen dos índices, y son útiles para representar datos con formato tabular, como tablas y matrices.

Cidigo
public class PruebaApp {
 
    public static void main(String[] args) {
 
        //Definimos un array de 3 filas x 5 columnas
        int array[][]={{1,2,3,4,5},{6,7,8,9,10},{11,12,13,14,15}};
 
        //Recorremos la primera columna de todas las filas
        for(int i=0;i<array.length;i++){
            System.out.println(array[i][0]);
        }
 
        //Recorremos todas las columnas de la segunda fila
        for(int i=0;i<array[0].length;i++){
            System.out.println(array[1][i]);
        }
 
    }
 
}
