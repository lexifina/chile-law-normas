ANEXO Nº 3
CÁLCULO DE INCONSISTENCIAS
1. Exceder 5 horas continuas de conducción continua
Alcance: Chofer
Cálculo: Contabilizar el total de horas transcurridas entre una marcación de inicio de conducción y la marcación de fin de conducción que le sobreviene, para ello a la hora de fin de conducción (FCi ) se resta la hora del inicio de la conducción (ICi ) ). Cada vez que el resultado de la ecuación sea mayor a 5 horas, significa que se ha configurado una inconsistencia.
La inconsistencia se evalúa o calcula al momento de terminar el periodo de conducción (inicio de otra actividad distinta a conducción).
.
2. No otorgar descanso de 2 horas luego de 5 horas de conducción continua.
Alcance: Chofer
Cálculo: Sumar el total de tiempo de conducción efectuado previo al descanso que le sobreviene, luego se suma el tiempo transcurrido entre la marcación de inicio y fin del respectivo descanso.
Para el caso en que la conducción sea inferior a 5 horas, si el resultado de la suma (FDi-IDi ) es menor al resultado de la ecuación [(FCI-ICI )*0.4] se genera la inconsistencia.
En el caso de conducción superior a 5 horas, si el resultado de la suma (FDi-IDi ) es inferior a 2 horas, se produce una inconsistencia.
La inconsistencia se evalúa al momento de finalizar el descanso.
Entonces:
.
.
3. No otorgar descanso ininterrumpido de 8 horas dentro de cada 24 horas
Alcance: Chofer y auxiliar.
Cálculo: Este cálculo se efectúa dentro de un periodo de 24 horas contados desde la marcación de inicio de jornada de trabajo (IJi ). Dentro de ese lapso (24 horas) debe existir un periodo ininterrumpido de 8 horas luego de una marcación de inicio de descanso (IDi ) y antes de la próxima marcación inicio de otra actividad (ITAi, ITEi, ICi, ILi ).
Para ello el sistema deberá "recorrer" el listado de marcas y contabilizar dentro de un lapso de 24 horas la cantidad de horas continuas sin marcajes, considerando el inicio de descanso (ID) como la marca que determina el inicio del conteo y la marca IJ como el punto de referencia para validar cada periodo de descanso comprendido dentro de las 24 horas correspondientes, para finalmente verificar si alguno de ellos tiene duración igual o superior a 8 horas, en caso contrario, es decir, al no existir ningún periodo igual o superior a 8 horas, se configurará una inconsistencia.
En caso de que se ingrese una marcación de Fin de Jornada (FJi ) antes de completarse las 24 horas, se deberá sumar el tiempo entre esta marcación y la hora 24 para efectos de adicionarla al inicio del descanso y verificar si este se cumplió, lo anterior, sólo respecto del periodo de tiempo que no registre ninguna marcación después del Fin de Jornada ingresado. Por lo tanto, el Fin de Jornada implicará el inicio o continuación de este periodo de descanso.
La inconsistencia se evalúa al momento de cumplirse la hora 24.
.
Donde la hora de marcación de IJi corresponderá a la hora cero (0) para efecto del cómputo de 24 horas y la marcación de IDi el inicio del conteo de 8 horas ininterrumpidas.
.
.
.
Por lo tanto, dentro del periodo de 24 horas (06:00:00 del 1-7-2015 y 5:59:59 del día 2-7-2015) se configura inconsistencia por no existir un periodo de 8 horas de descanso ininterrumpido.
4. No otorgar descanso mínimo en tierra de 8 horas, luego de jornada en ruta de 8 o más horas.
Alcance: Chofer y auxiliar.
Cálculo: Este descanso debe ser contabilizado entre la marcación de Fin de Jornada (FJ) y la marcación de Inicio de Jornada (IJ) que le sobreviene.
Previamente se debe calcular el tiempo que transcurre entre una marcación de Inicio y Fin de Jornada en Ruta (IJR-FJR), la que debe anteceder al Fin de Jornada.
En el caso que el resultado de la suma (FJR- IJR) es igual o superior a 8 horas, el Sistema debe contar el total de horas transcurridas entre la marcación de Fin de Jornada (FJ), que sigue a la marcación de Fin de Jornada en Ruta (FJR), y la marcación de Inicio de Jornada (IJ) que le sobreviene a la marcación de Fin de Jornada. En caso de que el resultado de esta última suma es inferior a ocho (8) horas se configura inconsistencia, el conteo se detiene y vuelve a cero (0) en la eventualidad que existan marcaciones entre el Fin de una Jornada y el inicio de la siguiente Jornada.
Los tiempos de espera, descansos y tareas auxiliares son considerados para efecto del cálculo de este descanso, como parte de la jornada en ruta.
La inconsistencia se evalúa al momento de iniciar la jornada que sobreviene a la marcación de Fin de Jornada.
Para efectos del cálculo, la hora de la marcación IJR equivale a la hora cero (0).
Luego de una marcación FJR es posible que siga un FJ o ID, por lo que es necesario considerar ambos casos tal como muestran los siguientes flujos:
.
.
.
5. No otorgar descanso semanal
La inconsistencia por no otorgar descanso semanal compensatorio cuando se está sujeto a distribución de jornada bajo normas generales establecidas en el Código del Trabajo, se calcula determinando la fecha de Fin Jornada último día ciclo anterior (FCTi ), la fecha de inicio del ciclo de trabajo siguiente (ICTi+1 ) y la cantidad de días calendario de descanso comprendidas entre ellos.
Consideraciones:
a) El descanso, es decir el primer día de "m", inicia a más tardar a las 21:00 horas del último día de "n" y finaliza, último día de "m", no antes de las 06:00 horas del primer día "n(i+1)".
b) La cantidad de días de descanso se calculan en días calendario, conforme lo pactado contractualmente.
Por lo tanto, se genera la inconsistencia
1. Si el primer día de descanso comienza después de las 21:00 horas del último día de [ni]
2. Si el último día del descanso termina antes de las 06:00 horas del primer día [n(i+1)].
3. Si el resultado de la ecuación (ICTi+1-FJi ) es menor a m.
4. Si en la fecha programada para el descanso, se registran marcaciones de actividades.
6. No dar cumplimiento a Resolución Exenta de la Dirección del Trabajo (Exceder días de trabajo del ciclo pactado, no otorgar o no otorgar correctamente el descanso)
Alcance: Chofer y Auxiliar.
Cálculo: Para mejor comprensión un ciclo se conforma de = [n, m]; donde n son los días de trabajo y m los días de descanso.
Esquema:
.
La inconsistencia por no otorgar descanso semanal compensatorio cuando se está sujeto a distribución de jornada especial, se calcula determinando: la fecha de Fin Jornada último día ciclo anterior (FCTi ), la fecha de Inicio del Ciclo de Trabajo siguiente (ICTi+1 ) y la cantidad días calendario de descanso comprendidas entre ellos.
Consideraciones:
a) El descanso, es decir el primer día de "m", inicia a más tardar a las 24:00 horas del último día de "n" y finaliza, último día de "m", no antes de las 00:00 horas del primer día "n(i+1)".
b) La cantidad de horas de descanso se calculan por días calendario conforme lo pactado contractualmente.
c) Los días de descanso se deben obtener a partir del dato ingresado por el empleador en la aplicación informativa habilitada por el operador para este efecto.
Por lo tanto, se genera la inconsistencia, cuando se genera cualquiera de las siguientes situaciones:
1. Si el primer día de descanso comienza después de las 24:00 horas del último día de [ni]
2. Si el último día del descanso finaliza antes de las 00:00 horas del primer día [n(i+1)]
3. Si el resultado de la ecuación (ICTi+1-FJi) es menor a m.
4. Si en la fecha programada para el descanso, se registran marcaciones de actividades.
La inconsistencia se evalúa al momento de iniciar un nuevo ciclo de trabajo.
7. No otorgar descanso de dos domingos al mes
Alcance: Chofer y Auxiliar.
Cálculo: En la eventualidad que el empleador, respecto de sus trabajadores choferes y auxiliares se encuentre sujeto a las obligaciones contenidas en el artículo 38 inciso 4° del Código del Trabajo, por no contar con autorización para implementar un sistema excepcional de distribución de jornada de trabajo y descansos, el Sistema deberá verificar que en el respectivo mes calendario se hayan otorgado, a lo menos, dos días de descanso en domingo.
Se deben considerar para este cálculo, las fechas de inicio y término del descanso, conforme lo estipulado en el numeral 5 de este anexo.
La inconsistencia se calcula, finalizado el último día del mes calendario.
8. No llevar correctamente el registro de asistencia.
Alcance: Chofer y Auxiliar.
Cálculo: Para el cálculo de esta inconsistencia el sistema deberá validar si las marcaciones se ajustan al señalado en el siguiente cuadro.
. .
