1. ¿Qué es una rama (branch) en Git y para qué se utiliza?
Una rama (branch) en Git es una versión paralela del proyecto donde puedes trabajar de forma aislada sin afectar la versión principal (generalmente llamada main o master). Se utiliza para:
•	Desarrollar nuevas funciones o características.
•	Probar ideas sin romper el código original.
•	Corregir errores (bugs) de manera independiente.
Las ramas permiten que varios desarrolladores trabajen al mismo tiempo en diferentes partes de un proyecto sin interferencias.
2. Explica con tus palabras qué significa hacer un merge.
Hacer un merge significa unir dos ramas diferentes en Git. Por ejemplo, si has trabajado en una nueva funcionalidad en una rama llamada feature-x, al terminar puedes hacer un merge con la rama principal (main) para incorporar esos cambios al proyecto general.
En resumen, el merge combina los cambios de una rama con otra.
3. ¿Qué es un conflicto de fusión (merge conflict) y cómo se puede resolver?
Un conflicto de fusión ocurre cuando Git no puede combinar automáticamente los cambios de dos ramas porque han modificado la misma parte del código y no sabe cuál elegir.
Por ejemplo, si dos personas cambian la misma línea de un archivo y luego intentan hacer un merge, Git no sabrá cuál versión usar.
¿Cómo se resuelve?
•	Git te muestra el conflicto en el archivo.
•	Tú debes editar el archivo manualmente para decidir qué cambios conservar.
•	Luego marcas el conflicto como resuelto y haces un commit.
4. Diferencia entre fork y clone en GitHub
Concepto	Fork	Clone
¿Qué es?	Una copia del repositorio en tu cuenta de GitHub.	Una copia del repositorio en tu computadora.
¿Dónde se guarda?	En GitHub (online).	En tu equipo (local).
¿Para qué se usa?	Para proponer cambios en proyectos de otros (open source).	Para trabajar localmente en un proyecto.
¿Permite contribuir al original?	Sí, a través de pull requests.	No directamente, a menos que tengas permisos.

5. ¿Qué es un pull request y para qué se usa en proyectos colaborativos?
Un pull request (PR) es una solicitud para que los cambios que hiciste en una rama (por ejemplo, en tu fork) sean revisados e integrados en el proyecto original.
Se usa para:
•	Colaborar en proyectos.
•	Revisar y discutir los cambios antes de añadirlos al código principal.
•	Asegurar la calidad del código mediante revisión por otros miembros del equipo.
Es muy común en proyectos colaborativos y de código abierto.
6. Investiga y explica 3 buenas prácticas para colaborar en equipo usando GitHub
a) Trabajar con ramas
Cada desarrollador debe crear una rama para cada nueva tarea o funcionalidad. Esto mantiene el código organizado y evita conflictos en la rama principal.
b) Hacer commits claros y frecuentes
Es importante hacer commits con mensajes descriptivos, por ejemplo: "Arregla error en validación de formulario". También es mejor hacer commits pequeños y frecuentes para facilitar la revisión.
c) Revisar el código con pull requests
Antes de fusionar cambios a la rama principal, es buena práctica abrir un pull request para que otros del equipo revisen el código. Esto mejora la calidad y evita errores.
