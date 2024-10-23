# Portada

* Tecnológico de Costa Rica

* Escuela de Ingeniería en Computación

* Curso: Programación Orientada a Objetos 

* Grupo: 02

* Estudiante: Isaac Herrera Monge
Conclusiones
* Carné: 2019160455

# Definición del proyecto

### Se tienen 3 usuarios
    • Admin
    • Customer
    • Inspector

### Admin:
    • CRUD: Se debe hacer un CRUD de los administradores, lo cuales tienen las siguientes características:
        ◦ Nombre ( String ) → 2 a 20 caracteres
        ◦ Apellidos (String ) → 1 a 40 caracteres
        ◦ Teléfono (String) → 8 números exacto
        ◦ Email (String) → Mínimo 10 caracteres
        ◦ Billing Address (String) → 5 to 60 caracteres
        ◦ Hire Date (LocalDate) → La fecha debe ser igual o anterior
        ◦ ID (String) → 2 to 25 caracteres
        ◦ PIN (String) → 4 caracteres exactos, esta info no debe ser visible en la aplicación, en caso de querer cambiar el PIN se le enviará uno nuevo por medio del correo electrónico, este código es un OTP
    • Parking  Configuration: Estas son las funciones que el admin puede modificar:
        ◦ Horario de regulación de los parqueos: Las horas de las cuales a las cuales se realiza el pago, fuera de ese rango no se paga
        ◦ Precio por hora: Entero par
        ◦ Tiempo mínimo que se puede comprar, es decir si son en intervalos de N minutos mínimo y se compra en múltiplos de este número, por ejemplo si N = 30 entonces sólo se puede comprar 30, 60, 90, …
        ◦ Costo de la multa: Aplica cuando un vehículo está en un parqueo no pagado
        ◦ Agregar espacios de parqueo, cada parqueo es un entero de 1 a 5 dígitos, esta opción debe permitir agregar grupos de espacios, por ejemplo del 00100 al 00120
        ◦ Eliminar espacios: De la misma manera se puede eliminar espacios por ejemplo del 00100 al 00120
            ▪ Cuando se actualiza la información se debe enviar un correo al admin con los cambios
    • Reportes: Debe crear un PDF con la información solicitada
        ◦ Ingresos: Ingresos de dinero por estacionamiento en un período, debe incluir los ingresos día por día y luego un total
        ◦ Ingreso por multas: Ingresos por motivo de multas en un período de tiempo, debe mostrar día por día y al final el total
        ◦ Estado de los parqueos: Lista de los parqueos según su estado actual (Es decir, cómo se encuentran al momento de consultar) y clasificación, debe tener las siguientes opciones
            ▪ Mostrar todos los espacios
            ▪ Mostrar sólo los espacios ocupados
            ▪ Mostrar sólo los espacios vacíos
                • En el caso de los ocupados debe haber placa, costo y tiempo (Tiempo inicial y final)
        ◦ Historial en un período por ingresos: Debe mostrar de forma descendente por día los espacios que se han usado incluyendo costo y tiempo
        ◦ Historial en un período por multas: En forma descendente por día mostrar la información de cada multa
        ◦ Estadística de uso en un período: Es un reporte del uso de los parqueos en un período asignado y en un rango de espacios
            ▪ Para cada espacio mostrar por cada día la cantidad de horas ocupadas y porcentaje, cantidad de horas vacías y porcentaje y estos datos según regulación
        ◦ Estadística resumida de uso: En un período el uso de un espacio o un rango, mostrar horas y porcentajes de horas activas y vacías
### Customer
    • CRUD: Información que los usuarios podrán hacerle CRUD
        ◦ Nombre ( String ) → 2 a 20 caracteres
        ◦ Apellidos (String ) → 1 a 40 caracteres
        ◦ Teléfono (String) → 8 números exacto
        ◦ Email (String) → Mínimo 10 caracteres
        ◦ Billing Address (String) → 5 to 60 caracteres
        ◦ Número de Tarjera (String) → Un número natural de 16 dígitos
        ◦ Fecha de vencimiento (LocalDate) Sólo mes y año
        ◦ CVV (String) → Número natural de 3 valores exactos
        ◦ Vehículos:
            ▪ Placa (String) → 1 a 6 caracteres
            ▪ castellanoMarca (String) → 1 a 16 caracteres
            ▪ Modelo (String) → 1 a 16 caracteres
        ◦ Fecha de ingreso al sistema: Automático asignado por el sistema
    • Parquear: Le permite al usuario determinar dónde parquear, el sistema checkea si este espacio está o no vacío, también coloca el tiempo que se puede parquear, también debe de poder seleccionar el vehículo que va a parquear
    • Agregar tiempo: El usuario debe ser capaz de extender el tiempo de su parqueo, se envía por correo comprobante
    • Desparquear: Cuando el tiempo acaba, el espacio queda disponible. También el usario es capaz de desparquear si así lo gusta, el tiempo que se despaqueó se guarda a nivel usuario.ç
    • Reporte: Historial de parqueos y multas del usuario

### Inspector
    • CRUD: Posee la misma info que los admin excepto por que tienen un código de 6 characteres llamado terminal
        ◦ Nombre ( String ) → 2 a 20 caracteres
        ◦ Apellidos (String ) → 1 a 40 caracteres
        ◦ Teléfono (String) → 8 números exacto
        ◦ Email (String) → Mínimo 10 caracteres
        ◦ Billing Address (String) → 5 to 60 caracteres
        ◦ Hire Date (LocalDate) → La fecha debe ser igual o anterior
        ◦ ID (String) → 2 to 25 caracteres
        ◦ PIN (String) → 4 caracteres exactos, esta info no debe ser visible en la aplicación, en caso de querer cambiar el PIN se le enviará uno nuevo por medio del correo electrónico, este código es un OTP
        ◦ Terminal: Es un código de 6 caracteres exacto
    • Revisar parqueo: Revisa si la placa del parqueo está pago o no, de ser así se genera una multa que se envía por correo al dueño del carro, si la placa no está entonces debe avisar al inspector
    • Reporte: Lista de parqueos en su estado actual

# Temas investigados

Anteriormente había desarrollado interfaces gráficas con Netbeans, pero de unos años para acá migré al uso de las herramientas de desarrollo de Jetbrains, por lo que este proyecto lo desarrollé en IntelliJ, esto representó un reto al inicio pues el desarrollo de interfaces en este IDE es bastante diferente a Netbeans, además de que en IntelliJ uno tiene que hacer manualmente mucho de lo que en Netbeans se hace automático. La curva de aprendizaje al inicio fue dura pero rápidamente uno se acostumbra.

Los documentos del proyecto se manejan en JSON por lo que usé la librería JSONsimple, no hubo mucho que investigar pues la libería es bastante intuitiva y está muy bien integrada al punto que se siente como un elemento de Java.

Un problema que encontré durante la realización del proyecto fue ¿Cómo hacer para que el usuario pueda colocar la fecha en el programa sin que produzca un error si coloca un símbolo simple? Por dicha tras navegar en la web encontré esta librería [JCalendar](https://toedter.com/jcalendar/ ) que solucionó parte del problema, pues insertar estas interfaces en el proyecto fue un poco complejo dado que IntelliJ no permite fácilmente el acceso a librerías externas para interfaces, por dicha se logró agregar y solucionarlo, la librería lo que hace es que brinda un botón que despliega un calendario para seleccionar una fecha

# Solución

Se presenta el UML de las clases del programa

![UML](https://github.com/Isaacoun100/ParkMaster/blob/master/ParkMaster/src/parkmasterdiagram.png)

***
![UML Alt](https://github.com/Isaacoun100/ParkMaster/blob/master/ParkMaster/src/parkmasterdiagramlml.png)

***
## Organización del proyecto
Para el desarrollo del proyecto se siguió conceptualmente el modelo de diseño MVC (Model View Controller) que me parece que se acompla muy bien para este tipo de proyectos, dentro del paquete src se tiene 4 otros paquetes, el [Model](https://github.com/Isaacoun100/ParkMaster/tree/master/ParkMaster/src/model), el [View](https://github.com/Isaacoun100/ParkMaster/tree/master/ParkMaster/src/view), el [controller](https://github.com/Isaacoun100/ParkMaster/tree/master/ParkMaster/src/controller) donde la idea es que las clases estén separadas de la manera más cohesible, en la parte del View tenemos todos los JFrames que vamos a usar para el programa, luego en el modelo tenemos todos las clases que fueron utilizadas y por último el controler que en este caso fue sólo una clases que maneja la comunicación con la "BD" que son los archivos locales JSON

![MVC](https://media.geeksforgeeks.org/wp-content/uploads/20240219101004/MVC-Design-Pattern-.webp)

Además de estos 3 paquetes tenemos un paquete llamado MISC que es donde se aloja los documentos, particularmente para esta solución se utilzó JSON para manejo de la información por orden, la intención es que la información fuera fácil de acceder y de escribir, JSON fue simplemente la forma más sencilla pero se puso usar XML o un CSV, originalmente estuve considerando la posibildad de hacer una base de datos en ProgreSQL pero lastimosamente no tuve el tiempo para implementarlo, por lo que JSON fue la solución

# Conclusiones
* Se recomienda el uso de JSONsimple, es una librería sencilla que hace lo que se ocupa sin mucho problema comparado con otras soluciones.
* La implementación de un MVC simplifica la solucón enormemente.
* Un mejor manejo del tiempo para siguientes proyectos mejoraría mucho la calidad del código, lastimosamente aquí no se pudo demostrar a completitud.