### **¿QUÉ ES LA RECURSIVIDAD?**

La recursividad es un principio fundamental en la computación y las matemáticas que permite resolver problemas complejos descomponiéndolos en versiones más pequeñas y manejables de sí mismos. En términos generales, se refiere a cualquier proceso que se define en términos de sí mismo. Desde un punto de vista formal, una función o procedimiento recursivo es aquel que se llama a sí mismo directa o indirectamente hasta alcanzar un caso base que detiene la recursión.

## **Componentes de la recursividad:**
Caso base:
Es la condición que detiene la recursión. Sin un caso base, la función se llamaría a sí misma indefinidamente, causando un desbordamiento de pila.

**Caso recursivo:**
Es la llamada a la función con un problema más pequeño o simplificado.

## **VENTAJAS DE LA RECURSIVIDAD**
* Código más limpio y fácil de entender: En problemas que tienen una estructura recursiva natural (como recorrer un árbol o calcular el factorial), la recursividad permite escribir código más legible y conciso.
* Útil en estructuras de datos complejas: Es especialmente eficaz para trabajar con estructuras como árboles, grafos y listas enlazadas, donde la recursividad se alinea naturalmente con la forma en que se organizan los datos.

## **DESVENTAJAS DE LA RECURSIVIDAD**
* Ineficiencia en algunos casos: En problemas donde se realizan muchas llamadas repetidas (como en el cálculo de la secuencia de Fibonacci sin optimización), la recursividad puede ser ineficiente en términos de tiempo y espacio.
* Desbordamiento de pila (stack overflow): Si no se maneja correctamente el caso base o si la recursión es demasiado profunda, puede agotarse la memoria de la pila, causando un error

## **REFERENCIAS BIBLIOGRÁFICAS**
- Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). Introduction to Algorithms (3rd ed.). MIT Press.
- Abelson, Harold, y Sussman, Gerald Jay. Estructura e interpretación de programas informáticos.
- Sedgewick, R., & Wayne, K. (2011). Algorithms (4th ed.). Addison-Wesley.

