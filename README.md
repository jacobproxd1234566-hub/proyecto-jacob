# Operadores en JavaScript

## ¿Qué son los operadores en JavaScript?
Los operadores son símbolos que permiten realizar operaciones con valores y variables, como sumar, comparar, asignar valores o evaluar condiciones.

---

## 1. Operadores aritméticos
Se usan para hacer cálculos matemáticos.

+  → suma (5 + 2 = 7)  
-  → resta (5 - 2 = 3)  
*  → multiplicación (5 * 2 = 10)  
/  → división (10 / 2 = 5)  
%  → módulo o resto (5 % 2 = 1)  
** → potencia (2 ** 3 = 8)  
++ → incremento (aumenta 1)  
-- → decremento (disminuye 1)

---

## 2. Operadores de asignación
Sirven para dar valores a las variables.

=   → x = 5  
+=  → x += 3   (x = x + 3)  
-=  → x -= 3   (x = x - 3)  
*=  → x *= 3   (x = x * 3)  
/=  → x /= 3   (x = x / 3)

---

## 3. Operadores de comparación
Comparan valores y devuelven true o false.

==   igual en valor  
===  igual estricto (valor y tipo)  
!=   diferente  
!==  diferente estricto  
>    mayor que  
<    menor que  
>=   mayor o igual  
<=   menor o igual  

Ejemplo:
5 == "5" → true  
5 === "5" → false  

Se recomienda usar === para mayor seguridad.

---

## 4. Operadores lógicos
Permiten combinar condiciones.

&& → AND (y)  
|| → OR (o)  
!  → NOT (negación)

Ejemplo:

let edad = 18;
let tieneID = true;

if (edad >= 18 && tieneID) {
  console.log("Puede entrar");
}

---

## 5. Operadores de cadena (texto)
El operador + también sirve para unir textos.

Ejemplo:

let nombre = "Juan";
let saludo = "Hola " + nombre;

Resultado: Hola Juan

---

## 6. Operador ternario
Es una forma corta de escribir un if.

Sintaxis:
condicion ? valorSiVerdadero : valorSiFalso;

Ejemplo:

let edad = 20;
let mensaje = edad >= 18 ? "Mayor de edad" : "Menor de edad";

---

## Conclusión
Los operadores en JavaScript son fundamentales para realizar cálculos, asignar valores, comparar datos y controlar la lógica del programa. Su uso correcto permite escribir código más claro y eficiente.