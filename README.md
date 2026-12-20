\# Sorteador de Supermercado



Aplicación de escritorio en Java Swing que genera los códigos ganadores del sorteo mensual de un supermercado entre sus clientes.



> Proyecto final del curso de Java de TodoCode. Está basado en el tutorial de la academia (\[ver video](https://youtu.be/GB2gbKMvdUk)); la sección "Qué agregué" detalla lo que sumé por mi cuenta.



\## Capturas



!\[Pantalla principal](capturas/principal.png)

!\[Sorteo realizado](capturas/sorteo.png)



\## Qué hace



El usuario elige el mes del sorteo, escribe cuántos ganadores quiere y presiona \*\*Sortear\*\*. El programa llena una tabla con la posición de cada ganador y su código.



Cada código tiene 8 dígitos y se arma con tres partes:



\- \*\*Día (2 dígitos):\*\* aleatorio, respetando el máximo real del mes (28 para febrero, 30 para abril, junio, septiembre y noviembre, 31 para el resto).

\- \*\*Mes (2 dígitos):\*\* el seleccionado en el desplegable.

\- \*\*Ticket (4 dígitos):\*\* aleatorio entre 1 y 9999, completado con ceros a la izquierda (ej. 5 pasa a ser 0005).



El botón \*\*Limpiar\*\* vacía la tabla y el campo de cantidad, y vuelve el mes al primer valor.



\## Qué agregué sobre el tutorial



Validación de códigos repetidos: antes de insertar cada ganador, el programa revisa los ya cargados en la tabla. Si el código ya salió, descarta ese resultado, se queda en el mismo puesto y vuelve a sortear hasta obtener uno distinto y válido.



\## Tecnologías



\- Java 24

\- Java Swing (JComboBox, JTextField, JTable con DefaultTableModel)

\- NetBeans (proyecto Ant)



\## Estructura



\- `igu`: ventana principal

\- `logica`: clase de arranque del programa

\- `persistencia`: sin implementar (el programa no guarda datos)

\- `img`: íconos de la interfaz



\## Cómo ejecutarlo



1\. Clonar el repositorio.

2\. Abrir NetBeans y elegir File > Open Project, seleccionando la carpeta `TPintegrador`.

3\. Ejecutar con Run Project (F6).



Requiere tener instalado un JDK 24 (con el que fue desarrollado).



\## Limitaciones conocidas



\- No guarda los resultados: al cerrar el programa, el sorteo se pierde.

\- No valida la cantidad de ganadores: si se ingresan letras o números negativos, el botón Sortear no hace nada y no se muestra ningún aviso al usuario.

\- Con cantidades muy grandes, el sorteo tarda bastante, porque cada código nuevo se compara contra todos los ya cargados.



\## Créditos



\- Proyecto base: tutorial de TodoCode.

\- Los íconos fueron tomados de internet y no son de mi autoría.



\## Autor



Sebastián Jamardo, \[GitHub](https://github.com/SebastianJamardo)

