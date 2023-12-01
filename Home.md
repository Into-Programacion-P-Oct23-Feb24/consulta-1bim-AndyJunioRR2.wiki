# Consulta 01
## Ingreso de datos por teclado en Python
### Entrada o lectura de datos en Python
_Leer datos por teclado en Python se hace usando la función input(). Esta función generará una interrupción en el programa, esperando por una entrada. Dicha entrada, se entiende completada una vez el usuario presiona "enter" para confirmar los datos ingresados._
### Lectura de datos en Python
_La función print() es una función incorporada que se utiliza para mostrar mensajes en la pantalla. Es muy útil cuando se desea mostrar el resultado de una operación o simplemente para imprimir un mensaje para el usuario._
### Lectura números en Python, usando input(), int() y float()
_Con el input() se piden por teclado los numeros que se quieren utilizar en ese momento los valores ingresados son String por lo cual utilizamos el int() y el float() para convertirlos._

_El int() es para convertirlos en números enteros._

_EL float() es para convertirlos en números reales._

***
# Consulta 02
## Condicionales y Ciclos en Python
### La condición IF en Python
_Para declarar la condición más básica en Python:_

* Debemos escribir “if” seguido de la condición más dos puntos.
* Una vez declarada la sentencia se debe presionar hacer una tabulación y escribir las instrucciones.
### La condición IF … ELSE en Python
_Si que queremos que se ejecute otra instrucción en caso que no se cumpla la condición se realiza lo siguiente:_

* En este caso debemos utilizar la sentencia ELSE de la siguiente manera.
* Primeramente, declaramos nuestra condición IF como se detalló en la sección anterior
* Seguidamente escribimos “else” más dos puntos
* Detallamos las instrucciones que deseamos ejecutar recordad presionar tabulación antes.

**Por recordar que el IF o ELSE son discriminantes, por lo que se ejecuta las instrucciones de IF o de ELSE, pero nunca se ejecutan de las 2.**
### La condición ELIF
_Si sea desea ejecutar más de una condición debemos ejecutar la sentencia ELIF._

_La sentencia ELIF es una contracción de ELSE IF la cual se ejecuta en el siguiente orden:_

* Primeramente, se evalúa la condición IF.
* Si la condición de IF es cierta se ejecutará su instrucción y para la condición.
* Pero en caso que la condición IF no se cumpla se evaluará la condición ELIF.
* En caso que las condiciones de IF y ELIF no se cumplan se ejecutará las instrucciones de ELSE.
### Operador ternario en Python
_La operación ternaria es una forma comprimida de una condición IF._

_Este operador en Python es muy similar al operador “?” de otros lenguajes, pero se representa así:_

**resultado = valor_si if (condición) else valor_no**
### Sentencia SWITCH en Python
_Si programaron en otros lenguajes generalmente siempre se habla la sentencia SWITCH, pero en Python no posee esta sentencia entonces se puede sustituir con de dos formas:_

* Usar ELIF con varias condiciones.
* Emular con un diccionario junto con diferentes funciones.
## Bucles en Python
### Ciclo WHILE
_El ciclo WHILE ejecuta un fragmente de código mientras una condición preestablecida se cumpla._

_Para ejecutar un ciclo WHILE se debe:_

* Escribir “while” primeramente
* Seguidamente se escribe la condición a evaluar
* Se cierra la sentencia con dos puntos

_Se hace uso de contadores para limitar el while_

**Observaciones de este ciclo While son:**

* Usamos la palabra “break” para salir del bucle infinito.
* Para mostrar caracteres especiales como la doble comilla utilizamos el prefijo “\” para evitar errores al momento de ejecutar el algoritmo.