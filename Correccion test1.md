A1. Un parámetro es la variable que define una función en su declaración, son los datos que va a recibir. Un argumento es el valor específico que se le da a la función cuando se la ejecuta. // BIEN





\#include <iostream>

using namespace std;

int suma(int a, int b);

int main() {

&#x20;   int a = 3;

&#x20;   int b = 2;

&#x20;   suma(3, 2);

}

int suma(int a, int b) {

&#x20;   return a + b;

}



// En este ejemplo, a y b en int suma(int a, int b) son parámetros, y 3 y 2 en suma(3,2) son argumentos. // BIEN



A2. Paso por valor sería cuando no deseo modificar la variable original. Paso por referencia lo uso cuando quiero cambiar el valor de la variable original. Paso por valor: quiero sumar 2 enteros. Paso por referencia: quiero que se sumen varias veces dos valores pero que el resultado no sea solo a+b, sino que sea suma+b. // BIEN



A3. Una función recursiva es aquella que se llama a ella misma. Partes: caso base y caso recursivo. En el caso de que falte el caso base, la función no sabrá dónde detenerse y puede ser infinita; si falta la parte del caso recursivo, la función solo podrá retornar un solo valor y no realizará lo que se necesita. // BIEN



B1. B // BIEN

B2. D // BIEN

B3. A // MAL

Debería ser: B, porque return; dentro de una función void termina la función inmediatamente y devuelve el control al código que la llamó.

B4. F // BIEN

B5. F // BIEN

B6. B // BIEN

B7. C // BIEN

B8. B // BIEN

B9. C // BIEN

B10. V // BIEN



C1. a) Antes 8, Después 16, Después 8. // MAL

Debería ser:



Antes: 8

Dentro: 16

Despues: 8



b) Porque x se pasa por valor, es decir, se crea una copia exacta de la variable a en un espacio de memoria distinto. // BIEN

c) void duplicar(int \&x) // BIEN



C2. a) mostrar(5) usa void mostrar(int n), porque se ingresa un entero. // BIEN

&#x09;mostrar(3.14) usa void mostrar(double d), porque se ingresa un decimal. // BIEN

&#x09;mostrar(2, 7) usa void mostrar(int a, int b), porque se ingresan 2 números. // BIEN

&#x09;mostrar('A') usa void mostrar(int n), porque actúa como si este char fuera un entero. // BIEN



b) Imprime el valor que se haya quedado en A en algún otro programa. Porque, pese a que no existe un entero, la función toma A como si fuese uno. // MAL

Imprime 65 porque el carácter 'A' tiene un valor numérico en ASCII y el compilador lo convierte a int, por eso escoge void mostrar(int n).



C3. a) La suma de los números de arriba hacia abajo, por ejemplo 9 + 8 + 7 + 6 + ... + 0. // BIEN

b) Caso base: if (n == 0) return 0. 

Caso recursivo: return n + misterio(n - 1). // BIEN



c)

&#x20;     misterio(4) = 4 + misterio(3)

&#x20;     misterio(3) = 4 + 3 + misterio(2) 

&#x20;     misterio(2) = 4 + 3 + 2 + misterio (1)

&#x20;     misterio(1) = 4 + 3 + 2 + 1 + misterio(0)

&#x20;     misterio(0) = 4 + 3 + 2 + 1 + 0

&#x09;	(resuelve de vuelta)

&#x20;     misterio(1) = 4 + 3 + 2 + 1 + 0 + 1

&#x20;     misterio(2) = 4 + 3 + 2 + 1 + 0 + 1 + 2

&#x20;     misterio(3) = 4 + 3 + 2 + 1 + 0 + 1 + 2 + 3

&#x20;     misterio(4) = 4 + 3 + 2 + 1 + 0 + 1 + 2 + 3 + 4

&#x09;Resultado: 20// MAL, porque pensé que me pedía la suma del 10 de la primera vuelta y e 10 de la solución devuelta



misterio(4) = 4 + misterio(3)

misterio(3) = 3 + misterio(2)

misterio(2) = 2 + misterio(1)

misterio(1) = 1 + misterio(0)

misterio(0) = 0

misterio(1) = 1 + 0 = 1

misterio(2) = 2 + 1 = 3

misterio(3) = 3 + 3 = 6

misterio(4) = 4 + 6 = 10



Resultado: 10



D1.: Error: no sabe qué hacer si a < b. 

Es un error porque se debe ser específico al usar C++, ya que es un lenguaje que no sabe qué hacer si el programador no es concreto. // BIEN



\#include <iostream>

using namespace std;

int mayor(int a, int b) {

&#x20;   if (a > b) {

&#x20;       return a;

&#x20;   } else {

&#x20;       return b;

&#x20;   }

}

int main() {

&#x20;   cout << mayor(3, 7) << endl;

&#x20;   return 0;

}



// BIEN



D2. Error: no se corrige/cambia el valor de p. 

Porque se necesita poder cambiar el valor del precio para que sea correcto. // BIEN



\#include <iostream>

using namespace std;

void agregarImpuesto(double \&precio, double porcentaje) {

&#x20;   precio = precio + (precio \* porcentaje / 100.0);

}

int main() {

&#x20;   double p = 100.0;

&#x20;   agregarImpuesto(p, 12.0);

&#x20;   cout << "Precio con impuesto: " << p << endl;

&#x20;   return 0;

}



// BIEN



D3. No tiene caso base. 

Va a irse al infinito porque no sabe cuándo parar. // BIEN



Código corregido:



\#include <iostream>

using namespace std;

int sumar(int n) {

&#x20;   if (n <= 0) return 0;

&#x20;   return n + sumar(n - 1);

}

int main() {

&#x20;   cout << sumar(5) << endl;

&#x20;   return 0;

}



// BIEN



SECCIÓN E



E1: No respondí esta parte. // MAL



El código debía ser:



{

&#x20;   mayor = a;

&#x20;   if (b > mayor) {

&#x20;       mayor = b;

&#x20;   }

&#x20;   if (c > mayor) {

&#x20;       mayor = c;

&#x20;   }

&#x20;   menor = a;

&#x20;   if (b < menor) {

&#x20;       menor = b;

&#x20;   }

&#x20;   if (c < menor) {

&#x20;       menor = c;

&#x20;   }

&#x20;   promedio = (a + b + c) / 3.0;

}



E2: No respondí esta parte. // MAL





¿Cuánto vale cualquier número elevado a la 0? → 1



Si ya sabes calcular potencia(base, n-1), ¿cómo calculas potencia(base, n)? → base \* potencia(base, n-1)



El código debía ser:



\#include <iostream>

using namespace std;

int potencia(int base, int exponente) {

&#x20;   if (exponente == 0) {

&#x20;       return 1;

&#x20;   }

&#x20;   return base \* potencia(base, exponente - 1);

}

int main() {

&#x20;   int base, exponente;

&#x20;   cin >> base >> exponente;

&#x20;   cout << base << " elevado a la " << exponente << " = "

&#x20;        << potencia(base, exponente) << endl;

&#x20;   return 0;

}



Puntaje aproximado:



Sección A: 15/15

Sección B: 18/20

Sección C: 14/18

Sección D: 18/18

Sección E: 0/29



Total aproximado: 65/100 (F)

