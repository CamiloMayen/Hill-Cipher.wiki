Bienvenido al Hill Cipher Wiki.
Antes de empezar quiero decir que no contiene toda la programación defensiva necesaria. Sin embargo, el programa funciona bajo el uso adecuado. Debido a esto lo subo, por si alguien necesita inspiración o una guía. Adicionalmente, no he tenido tiempo como para agregársela. Si en el futuro me recuerdo, lo haré. O si alguien se motiva a agregársela, bienvenido.

Si estás aquí es porque tienes conocimiento del Hill Cipher, así que no será difícil entender las instrucciones del programa. Está hecho en Python(x,y) debido a los paquetes matemáticos que trae. 
El programa tiene 3 opciones: Encriptar un mensaje, desencriptar un mensaje, y encontrar las matrices encriptadora/desencriptadora.

Para encriptar hay dos opciones: 
- Ingresar una matriz conocida y encriptar con ella el mensaje que se ingrese y
- Que el programa te asigne una matriz aleatoria y encriptar el mensaje con esa matriz.
                                           
Para desencriptar hay dos opciones:

- Utilizar la matriz con la que se encriptó el mensaje. El programa calculará la matriz inversa y luego encontrará el mensaje desencriptado de acuerdo al mensaje encriptado que se ingrese.
- Utilizar la matriz iversa (desencriptadora) para desencriptar el mensaje codificado. Aquí el programa solo multiplica la matriz por el mensaje para desencriptarlo.

Para encontrar la matriz:
- Solo se ingresa el tamaño del que se quiere sea la matriz, luego el mensaje encriptado como el desencriptado.

Para que el programa no falle:

*Se trabaja en módulo 29, por lo que al ingresar las matrices, se deben ingresar números del 0 al 28. Obviamente la matriz debe tener determinante no cero.

**Para ingresar la matriz, los números por líneas y se ingresan separados por un espacio. Ejemplo: la matriz ((1,2),(3,4))      
se ingresa primero 1 2 (enter) y luego 3 4.

***Debido a que se trabaja en mod(29), solo se encuentran los caracteres: a-z,!,?, y el espacio. En caso de agregar un caracter que no sea una letra, !, ?, o el espacio (" "), ese caracter se eliminará del mensaje. Osea, encriptará sólo lo que reconozca.

Espero que el programa les sea de ayuda, y se les ocurre mejoras sobre cómo simplificarlo o respecto a la programación defensiva, por favor no se limiten.
Atentamente: 
B.G.
