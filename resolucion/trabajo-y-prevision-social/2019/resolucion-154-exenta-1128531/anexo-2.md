ANEXO N° 2
INFORMACIÓN PRESENTADA EN EL LINK "FISCALIZACIÓN DT" DEL sitio web DEL OPERADOR DEL SISTEMA
Al producirse el ingreso al sitio web del operador, se debe mostrar un link denominado "FISCALIZACIÓN DT", el que se ubicará en el extremo superior derecho de la pantalla. Al acceder a este link, se debe desplegar el siguiente menú:
1. Nómina de empleadores
2. Nómina de trabajadores
3. Nómina de vehículos
4. Reporte mensual marcaciones
5. Reporte de infracciones
- Por trabajador
- Por empleador
Los reportes a presentar, para cada uno de los sub menú antes indicados, serán:
. Exceder 5 horas de conducción
. No otorgar descanso de 2 horas luego de 5 horas de conducción
. No otorgar descanso mínimo ininterrumpido de 8 horas dentro de cada 24 horas
. No otorgar descanso mínimo en tierra de 8 horas, luego de jornada en ruta de 8 o más horas
. No otorgar descanso semanal
. No dar cumplimiento a resolución exenta de la Dirección del Trabajo que regula la implementación de un sistema de distribución excepcional de jornada y descansos.
. No otorgar descanso de dos domingos al mes(1)
. No llevar correctamente registro de asistencia
6. Reporte de marcaciones
- Por trabajador
- Por vehículo
7. Bitácora ciclos de trabajo
- Por trabajador
8. Compensación festivos trabajados
- Por trabajador
Al seleccionar una opción del menú, esta deberá permitir obtener la información a través de consultas por:
(1) Para jornadas que no cuenten con autorización de la Dirección del Trabajo para implementar un sistema excepcional
de distribución de jornada de trabajo y descansos.
Trabajador: Nombres, Apellido Paterno, Apellido Materno, Cédula de Identidad.
Empleador: Razón Social o Nombres, Apellido Paterno, Apellido Materno, Rut de la empresa o Cédula de Identidad.
Vehículo: Patente o número de la máquina.
La información que se consulte debe permitir arrojar los datos de, a lo menos, los 5 últimos años incluyendo la fecha en que se efectúa la consulta.
Los datos deben ser reconocidos sean ingresados en letra mayúscula o minúscula. Las placas patentes deben ser ingresadas sólo con letras y números, en forma seguida, sin ninguna simbología adicional.
Los resultados de las consultas deben ser presentados en pantalla mostrando los datos en forma horizontal, conforme la información y formatos establecidos más adelante, para cada consulta.
Para los resultados de cada consulta, debe generarse un archivo en formato CVS (commaseparated values). Estos reportes deben permitir ser exportados a planillas Excel, a formato Word o XML y a una versión imprimible formato PDF con cifrado de datos que protejan su contenido.
La forma de efectuar la consulta debe ser según lo siguiente:
1. Por trabajador:
.
En caso que la búsqueda sea por Nombre, Apellidos Paterno o Materno, deberá desplegar el listado de trabajadores que cumpla con el criterio, a objeto de seleccionar el que corresponda, a modo de ejemplo, según lo siguiente:
.
2. Por empleador: Se debe permitir la búsqueda por Rut o Razón Social , según lo siguiente:
.
La busqueda por Razón Social, debe desplegar el listado de empleadores que cumplan con el criterio ingresado, el que puede ser una o más palabras, a objeto de poder seleccionar la opción que corresponda.
Ejemplo:
.
3. Por vehículo: En el caso que la búsqueda sea por número asignado al bus o por número de placa patente, esta debe cumplir con lo siguiente:
.
En todos los casos debe permitir seleccionar el intervalo de tiempo a consultar a traves de una de las siguientes opciones:
a. Ingreso directo de las fechas de inicio y término del periodo a consultar
.
b. Mediante un componente interactivo
.
ESPECIFICACIONES DE LAS CONSULTAS
1. Nómina de Empleadores: Se debe desplegar una nómina cuyos nombres de campo son los que se indican a continuación.
. Empleadores con servicio vigente
1) Razón social o empleador (nombres y apellidos)
2) Rut razón social o empleador
3) Dirección (calle, Nº)
4) Población o Villa
5) Comuna
6) Región
7) Número de Teléfono
8) Casilla de correo electrónico
9) Nombre y apellidos de representante legal
10) Rut representante legal
11) Cantidad de Buses
12) Cantidad de trabajadores vigentes(incorporarlink de acceso a nómina de trabajadores vigentes)
13) Nombre de Fantasía o agrupación
14) Fecha de inicio del servicio con el operador
2. Nómina de trabajadores
. Trabajadores vigentes: Esta opción debe desplegar en pantalla en forma horizontal, una nómina de los trabajadores vigentes a la fecha de la consulta, de cada empleador contratante del servicio. Los campos de datos requeridos son:
1) Nombre del trabajador
2) Apellido Paterno
3) Apellido Materno
4) Cédula de identidad (con dígito verificador)
5) Fecha de Nacimiento
6) Función
7) Clase de licencia conducir (cuando corresponda)
8) Ciclo de trabajo pactado
9) Razón Social o empleador (nombres y apellidos)
10) Rut empleador
11) Fecha de Contrato de Trabajo
12) Domicilio (calle, Nº)
13) Comuna
14) Región
3. Nómina de vehículos: Se deben desplegar en pantalla, en forma horizontal, los siguientes campos de datos, permitiendo bajarlos en formato Excel.
1) N° del vehículo
2) Número de placa patente
3) Año del vehículo
4) Identificación del sistema de posicionamiento satelital
5) Razón Social o empleador (apellidos y nombres) del dueño del vehículo
6) Rut de la Razón Social o empleador dueño del vehículo
7) Fecha última mantención técnica
4. Reporte mensual de marcaciones
Se deberá presentar un informe por cada mes que comprenda el periodo de la consulta, a modo de ejemplo: se solicita reporte desde el mes de enero de 2015 a junio de 2015, la información que debe mostrarse constará de 6 informes como mínimo, uno por cada mes solicitado. En la eventualidad que el trabajador se encuentre asociado, en un mismo mes calendario, a dos o más empleadores se deberán emitir la cantidad de informes mensuales equivalentes al número de meses y empleadores.
Las opciones de consulta serán por número de cédula de identidad, apellido paterno, apellido materno o nombres del trabajador y los datos deberán desplegarse en pantalla y permitir su impresión en formato PDF, debiendo ceñirse al siguiente modelo:
INFORME MENSUAL DE ASISTENCIA mm/aaaa
.
FIN REPORTE
4.1. Especificaciones adicionales del reporte mensual
. El dato "Jornada de Trabajo" corresponde al total del tiempo comprendido entre las marcaciones de "Inicio de Jornada" y "Fin de Jornada", descontando los "Tiempos de Descanso" y "Tiempos de Espera", tanto a bordo como en tierra.
. El formato de fecha debe ser dd/mm/aaaa, donde dd= día, mm= mes y aaaa= año.
. El formato de hora debe ser hh:mm:ss, donde hh= hora, mm= minuto y ss= segundo.
. Los números de Rut o cédula de identidad deben ser con puntos, guión y dígito verificador (Ej: xx.xxx.xxx-x).
. La identificación de personas naturales, debe ser en el siguiente orden: apellido paterno, apellido materno y nombres.
. En operador indicar razón social de la empresa acreditada como operador del Sistema.
. En empleador indicar Razón Social o Apellido paterno, materno y nombres del empleador.
. Domicilio Casa Matriz, indicar Calle, Nº, Block, Depto, Comuna, Ciudad, Región.
. En ciclo de trabajo pactado, se debe indicar sólo aquel que se encuentra acordado contractualmente para cada mes consultado, es decir: 4x2 / 6x3 / 8x4 / 9x3 / 10x4 / 10x5 (sólo uno de ellos).
. En la primera fila de marcaciones, siempre debe indicarse el inicio y el término de la jornada, de no haberse efectuado marcación por parte del trabajador debe mostrarse el texto "sin marcación", lo mismo para cualquier marcación que no hubiese sido efectuada.
. Posición marcación: corresponde a la Calle, Nº, comuna y región, donde se efectuó la marcación, conforme el dato que el sistema de posicionamiento satelital debe entregar.
. En el campo nombre de fantasía se debe indicar el nombre de la asociación, agrupación o nombre bajo el que presta el servicio el empleador.
. El reporte debe tener información de cada día del mes calendario, indicando en los casos que no existan marcaciones ingresada por el trabajador, si en dichos días estuvo afecto a licencia médica, permiso, feriado legal, descanso u otro estado similar.
. Incidencia: Señala una marcación realizada de acuerdo con lo señalado en el artículo 5º N° 5 de la Resolución.
5. Reporte de infracciones
Al seleccionar esta opción del menú, se deben desplegar las opciones de búsqueda por trabajador, empleador. Posteriormente, una vez realizada la búsqueda, debe permitir seleccionar el tipo de reporte que se desea obtener.
5.1. Títulos de reportes de infracciones
El Sistema debe permitir la emisión de 7 (siete) reportes, llevando cada uno de ellos como título lo señalado a continuación:
. Exceso de conducción continua
. No otorgar descanso luego de conducción
. No otorgar descanso ininterrumpido de 8 horas dentro de cada 24 horas
. No otorgar descanso mínimo en tierra de 8 horas
. No otorgar descanso semanal.(2) (Exceder días de trabajo del ciclo pactado, no otorgar o no otorgar correctamente el descanso)
. No dar cumplimiento a resolución exenta de la Dirección del Trabajo(3) (Exceder días de trabajo del ciclo pactado, no otorgar o no otorgar correctamente el descanso)
. No otorgar descanso dos domingos en el respectivo mes calendario
. No llevar correctamente Registro de Asistencia.
(2) Para jornadas que no cuenten con autorización de la Dirección del Trabajo, para implementar un sistema excepcional de
distribución de jornada de trabajo y descansos.
(3) Para jornadas que cuenten con autorización de la Dirección del Trabajo, para implementar un sistema excepcional de
distribución de jornada de trabajo y descansos.
5.2. Especificaciones de reportes de infracciones
. En el campo nombre de fantasía se debe indicar el nombre de la asociación, agrupación o nombre de fantasía bajo el que presta servicios el empleador.
. El formato de fecha debe ser dd/mm/aaaa, donde dd= día, mm=mes y aaaa =año.
. El formato de hora debe ser hh:mm:ss, donde hh= hora, mm=minuto y ss=segundo.
. Los números de Rut, deben ser con puntos, guión y dígito verificador (Ej: xx.xxx.xxx-x)
. La identificación de personas naturales, debe ser en el siguiente orden: apellido paterno, apellido materno y nombres.
. En operador, indicar razón social de la empresa acreditada como operador del Sistema.
. En empleador indicar Razón Social o Apellido paterno, materno y nombres del empleador.
. Domicilio Casa Matriz, indicar Calle, Nº, Block, Depto, Comuna, Ciudad, Región.
. En ciclo de trabajo pactado, se debe indicar sólo aquel que se encuentra acordado contractualmente para cada mes consultado.
. En Resolución-fecha indicar número de Resolución emitida por Dirección del Trabajo que autoriza sistema excepcional de distribución de jornada y descanso, en caso de no contar con autorización, consignar "sin autorización".
. En vigencia Resolución desde-hasta indicar fechas respectivas de inicio y término de vigencia de la autorización, en caso de no contar con autorización, consignar "sin autorización".
. Si la consulta de infracciones no reporta datos por no haberse generado la infracción, el reporte deberá emitirse señalando "no registra infracciones en el periodo consultado".
. Para reporte de infracciones "No llevar correctamente Registro de Asistencia" siempre deberá agregarse al final, la tabla de códigos de infracciones, siguiente:
.
Los datos requeridos en cada reporte de infracciones, deben ser mostrados, cada vez que se cumplan los criterios indicados en anexo N° 3. Cálculo de infracciones.
5.3. Para los reportes que se obtengan al realizar la búsqueda por trabajador, se deberá utilizar el siguiente formato. El archivo que se genere deberá ser en versión imprimible formato PDF con cifrado de datos que protejan su contenido
.
5.3.1. Datos requeridos consulta por trabajador, para reporte de infracciones por:
a. Exceso de conducción continua.
1) Fecha inicio conducción
2) Hora
3) Incidencia
4) Patente
5) Lugar marcación
6) Fecha fin conducción
7) Hora
8) Patente
9) Lugar marcación
10) Total horas continuas de conducción
11) Total horas movimiento vehículo entre inicio fin de conducción
b. No otorgar descanso luego de conducción
1) Total horas de conducción previas al descanso
2) Tiempo de descanso
3) Fecha inicio descanso
4) Hora
5) Incidencia
6) Patente
7) Lugar marcación
8) Fecha fin descanso
9) Hora
10) Patente
11) Lugar marcación
12) Total horas continuas de descanso
c. No otorgar descanso ininterrumpido de 8 horas dentro de cada 24 horas
1) Fecha inicio jornada
2) Hora
3) Incidencia
4) Patente
5) Lugar marcación
6) Fecha fin jornada
7) Hora
8) Incidencia
9) Patente
10) Lugar marcación
11) Total horas jornada
12) Total horas de descanso ininterrumpido
d. No otorgar descanso mínimo en tierra de 8 horas.
1) Total horas jornada en ruta, previo al descanso en tierra
2) Fecha fin jornada
3) Hora
4) Incidencia
5) Patente
6) Lugar marcación
7) Fecha inicio jornada siguiente
8) Hora
9) Incidencia
10) Patente
11) Lugar marcación
12) Total horas continuas de descanso
e. No otorgar descanso semanal.(4) (Exceder días de trabajo del ciclo pactado, no otorgar o no otorgar correctamente el descanso)
1) Fecha fin ciclo de trabajo anterior
2) Fecha fin jornada último día del ciclo
3) Hora
4) Patente
5) Lugar marcación
6) Fecha inicio nuevo ciclo de trabajo
7) Fecha inicio jornada primer día del ciclo
8) Hora
9) Patente
10) Lugar marcación
11) Tipo marcación efectuada en días de descanso
12) Fecha
13) Hora
14) Lugar marcación
(4) Para jornadas que no cuenten con autorización de la Dirección del Trabajo, para implementar un sistema excepcional de distribución de jornada de trabajo y descansos.
f. No dar cumplimiento a resolución exenta de la Dirección del Trabajo(5) (Exceder días de trabajo del ciclo pactado, no otorgar o no otorgar correctamente el descanso)
1) Fecha fin ciclo de trabajo anterior
2) Fecha fin jornada último día del ciclo
3) Hora
4) Patente
5) Lugar marcación
6) Fecha inicio nuevo ciclo de trabajo
7) Fecha inicio jornada primer día del ciclo
8) Hora
9) Patente
10) Lugar marcación
11) Tipo marcación efectuada en días de descanso
12) Fecha
13) Hora
14) Lugar marcación
g. No otorgar descanso dos domingos en el respectivo mes calendario(5)
1) Fecha inicio ciclo de trabajo
2) Fecha fin ciclo de trabajo
3) Fecha domingo con labor realizada
4) Actividad realizada
5) Hora
6) Lugar marcación
(5) Para jornadas que cuenten con autorización de la Dirección del Trabajo, para implementar un sistema excepcional de distribución de jornada de trabajo y descansos.
h. No llevar correctamente Registro de Asistencia
1) Código de la irregularidad
2) Tipo de marcaciones asociadas a la irregularidad
3) Fechas de las marcaciones
4) Hora de las marcaciones
5) Patente
6) Lugar marcación(es)
5.4. Para los reportes que se obtengan al realizar la búsqueda por empleador, se deberá utilizar el siguiente formato. El archivo que se genere deberá ser en versión imprimible formato PDF con cifrado de datos que protejan su contenido.
.
5.4.1.Datos requeridos consulta por empleador, para reporte de infracciones por:
a. Exceso de conducción continua
1) Apellido Paterno trabajador
2) Apellido Materno trabajador
3) Nombres trabajador
4) Rut trabajador
5) Función
6) Fecha inicio conducción
7) Hora
8) Incidencia
9) Patente
10) Lugar marcación
11) Fecha fin conducción
12) Hora
13) Patente
14) Lugar marcación
15) Total horas continuas de conducción
16) Total horas movimiento vehículo entre inicio y término de conducción
b. No otorgar descanso luego de conducción
1) Apellido Paterno
2) Apellido Materno
3) Nombres trabajador
4) Rut trabajador
5) Función
6) Total horas de conducción previas al descanso
7) Tiempo mínimo de descanso
8) Fecha inicio descanso
9) Hora
10) Incidencia
11) Patente
12) Lugar marcación
13) Fecha fin descanso
14) Hora
15) Patente
16) Posición
17) Total horas continuas de descanso
c. No otorgar descanso ininterrumpido de 8 horas dentro de cada 24 horas
1) Apellido Paterno Trabajador
2) Apellido Materno trabajador
3) Nombres trabajador
4) Rut trabajador
5) Función
6) Fecha inicio jornada
7) Hora
8) Incidencia
9) Patente
10) Lugar marcación
11) Fecha fin jornada
12) Hora
13) Incidencia
14) Patente
15) Lugar marcación
16) Total horas jornada
17) Total horas de descanso ininterrumpido
d. No otorgar descanso mínimo en tierra de 8 horas
1) Apellido Paterno trabajador
2) Apellido Materno Trabajador
3) Nombres trabajador
4) Rut
5) Función
6) Total horas jornada en ruta, previo al descanso en tierra
7) Fecha fin jornada
8) Hora
9) Incidencia
10) Patente
11) Lugar marcación
12) Fecha inicio jornada siguiente
13) Hora
14) Incidencia
15) Patente
16) Lugar marcación
17) Total horas continuas de descanso
e. No otorgar descanso semanal.(6) (Exceder días de trabajo del ciclo pactado, no otorgar o no otorgar correctamente el descanso)
1) Apellido Paterno trabajador
2) Apellido Materno Trabajador
3) Nombres trabajador
4) Rut
5) Función
6) Fecha fin ciclo de trabajo anterior
7) Fecha fin jornada último día del ciclo
8) Hora
9) Patente
10) Lugar marcación
11) Fecha inicio nuevo ciclo de trabajo
12) Fecha inicio jornada primer día del ciclo
13) Hora
14) Patente
15) Lugar marcación
16) Tipo marcación efectuada en días de descanso
17) Fecha
18) Hora
19) Lugar marcación
(6) Para jornadas que no cuenten con autorización de la Dirección del Trabajo, para implementar un sistema excepcional
de distribución de jornada de trabajo y descansos
f. No dar cumplimiento a resolución exenta de la Dirección del Trabajo(7) (Exceder días de trabajo del ciclo pactado, no otorgar o no otorgar correctamente el descanso)
1) Apellido Materno Trabajador
2) Apellido Paterno trabajador
3) Nombres trabajador
4) Rut
5) Función
6) Fecha fin ciclo de trabajo anterior
7) Fecha fin jornada último día del ciclo
8) Hora
9) Patente
10) Lugar marcación
11) Fecha inicio nuevo ciclo de trabajo
12) Fecha inicio jornada primer día del ciclo
13) Hora
14) Patente
15) Lugar marcación
16) Tipo marcación efectuada en días de descanso
17) Fecha
18) Hora
19) Lugar marcación
(7) Para jornadas que cuenten con autorización de la Dirección del Trabajo, para implementar un sistema excepcional de distribución de jornada de trabajo y descansos.
g. No otorgar descanso dos domingos en el respectivo mes calendario
1) Apellido Materno Trabajador
2) Apellido Paterno trabajador
3) Nombres trabajador
4) Rut
5) Función
6) Fecha inicio ciclo de trabajo
7) Fecha fin ciclo de trabajo
8) Fecha domingo con labor realizada
9) Actividad realizada
10) Hora
11) Lugar marcación
h. No llevar correctamente Registro de Asistencia
1) Apellido Materno Trabajador
2) Apellido Paterno trabajador
3) Nombres trabajador
4) Rut
5) Función
6) Código de la irregularidad
7) Tipo de marcaciones asociadas a la irregularidad
8) Fechas de las marcaciones
9) Hora de las marcaciones
10) Patente
11) Lugar marcación(es)
6. Reporte de marcaciones
Debe permitir la emisión de todas las marcaciones manuales y automáticas que estén en la base de datos del sistema. El reporte puede ser solicitado por trabajador o vehículo.
Los datos a presentar son los siguientes:
1) Rut empleador
2) Razón social empleador
3) Nombres del trabajador
4) Apellido materno
5) Apellido paterno
6) Rut
7) Función
8) Ciclo de trabajo
9) Tipo de marcación
10) Fecha asociada a la marcación
11) Hora asociada a la marcación
12) Incidencia
13) Posición marcación
14) Patente o ubicación del dispositivo instalado en tierra
15) Número de vehículo
9. Bitácora Ciclos de Trabajo
Esta opción debe permitir visualizar la distribución de jornada laboral pactada contractualmente y sus modificaciones, la información se debe listar en forma horizontal conforme los siguientes datos:
1) Nombre o Razón Social del empleador
2) Rut de la Razón Social o empleador
3) Nombres y apellidos del trabajador
4) N° cédula identidad del trabajador
5) Función del trabajador
6) Cantidad de días de trabajo continuo
7) Cantidad de días de descanso continuo
8) Fecha inicio del ciclo de trabajo
Además debe generarse un archivo en versión imprimible formato PDF con cifrado de datos que protejan su contenido, en el siguiente formato.
Formato formulario para impresión en PDF
.
10. Compensación días festivos laborados
Esta opción debe permitir visualizar los días festivos laborados por el trabajador y la forma en que se compensarán o han sido compensados, pudiendo ser mediante el pago en dinero, el otorgamiento de un día de descanso adicional o la acumulación, en estos dos últimos casos se deberá indicar la fecha en que se hará efectivo el descanso, la información se debe listar en forma horizontal conforme los siguientes datos:
1. Nombre o Razón Social del empleador
2. Rut de la Razón Social o empleador
3. Nombres y apellidos del trabajador
4. N° cédula identidad del trabajador
5. Función del trabajador
6. Ciclo de trabajo
7. Fecha día festivo laborado
8. Forma de compensación (Pago-otorgamiento-acumulación)
9. Fecha en que se hizo o hará efectivo el descanso (O- A)
10. Mes remuneración en que se hará efectivo el pago (P)
11. Monto pagado (P)
Además debe generarse un archivo en versión imprimible formato PDF con cifrado de datos que protejan su contenido, conforme el siguiente formato.
Formato formulario para impresión en PDF
.
