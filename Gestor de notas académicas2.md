Gestor de notas académicas 
un gestor de notas académicas es necesario para organizar, registrar y analizar el desempeño de los estudia
de manera eficiente, permitiendo un seguimiento mas preciso del progreso académico y facilitando la toma 
de decisiones tanto para estudiantes, profesores como para institución educativa.

El objetivo de un gestor de notas digitales evita el desorden y la acumulación de cuadernos físicos,
además de contribuir a un entorno mas sostenible.

Un gestor de notas ayuda a la necesidad de un una mejor organización y búsqueda eficaz de notas, 
para que los estudiantes lleven una mejor gestión de su rendimiento y notas.

Requisitos 

funcionales
1.	Mostrar cursos y notas
2.	Actualizar cursos
3.	Registrar cursos
4.	Mostrar cursos reprobados y aprobados
5.	Calcular promedio
6.	Eliminar cursos

No funcionales
1.	El sistema debe desarrollarse utilizando Python puro, sin el uso de librerías externas
2.	Debe usar bucles y condicionales en pseudocódigo.
3.	Debe existir una versión en pseudocódigo que refleje claramente la lógica del programa mediante el uso de bucles y condiciones.


Menú principal

Inicio  Definir como entero
Mientras opción != 7 Hacer 
 IMPRIMIR "GESTOR DE CURSOS Y NOTAS"
 IMPRIMIR "1. Mostrar cursos y notas"
 IMPRIMIR "2. Actualizar cursos"
 IMPRIMIR "3. Registrar cursos"
 IMPRIMIR "4. Mostrar cursos reprobados y aprobados"
 IMPRIMIR "5. Calcular promedio"
 IMPRIMIR "6. Eliminar cursos"
 IMPRIMIR "7. Salir"
 IMPRIMIR "Seleccione una opción:"
LEER opción

        SI opción == 1 ENTONCES
            mostrar_cursos_y_notas

        SINO SI opción == 2 ENTONCES
             actualizar_curso

        SINO SI opción == 3 ENTONCES
            registrar_curso

        SINO SI opción == 4 ENTONCES
            mostrar_cursos_aprobados_y_reprobados

        SINO SI opción == 5 ENTONCES
            calcular_promedio

        SINO SI opción == 6 ENTONCES
            eliminar_curso

        SINO SI opción == 7 ENTONCES
            IMPRIMIR "Saliendo del sistema Gracias.."

        SINO
            IMPRIMIR "Opción inválida. Intente nuevamente por favor."

        FIN_SI

    FIN_MIENTRAS

FIN



