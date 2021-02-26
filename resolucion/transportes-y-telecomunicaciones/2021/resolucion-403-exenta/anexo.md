ANEXO 1
Protocolo de mediciones de Calidad de servicio y mediciones Individuales
En este anexo se especifican los criterios y protocolos adicionales que complementan la normativa vigente para la ejecución de las mediciones de calidad de servicio y mediciones individuales de acceso a Internet, así como también las establecidas en el decreto supremo Nº 368, del 15 de Diciembre del 2010 del Ministerio de Transportes y Telecomunicaciones, resolución exenta Nº 3.729 de 2011. Adicionalmente, deberá tenerse en consideración lo señalado en el artículo 21º de la presente norma.
1. Glosario
2. Consideraciones Generales
2.1 Tecnologías
2.2 Alcance de las mediciones
2.3. Datos Ambientales
2.4. Instrumentos de medición
3. Consideraciones para Mediciones de Calidad de Servicio
4. Consideraciones para App
5. Indicadores Cuantitativos y mediciones
5.1 Velocidad de Transmisión de datos
5.1.1 Forma de medición
5.1.1.1 Medición fallida
5.1.1.2 Medición inválida
5.1.2. Cálculo del Indicador para App
5.1.3. Confiabilidad Estadística
5.1.3.1 Confiabilidad mediciones App
5.1.4. Proporción transmisiones de datos fallidas
5.2 Retardo (Latencia) y Jitter
5.2.1. Forma de medición
5.2.1.1 Paquete perdido
5.2.1.2 Medición fallida
5.2.1.3 Medición inválida
5.2.2 Cálculo del Indicador para App
5.2.3 Confiabilidad estadística
5.2.3.1 Confiabilidad mediciones App
5.3. Disponibilidad de Acceso Web
5.3.1 Forma de Medición
5.3.1.1 Medición inválida
5.3.2 Cálculo del Indicador para App
5.3.3. Confiabilidad estadística
5.3.3.1 Confiabilidad mediciones App
5.4 Cantidad de las mediciones y datos ambientales
1. Glosario
i. Ancho de Banda Nominal: velocidad de transferencia ofertada por el ISP a algún cliente quien contrata el servicio de conectividad a Internet.
ii. DNS del inglés Domain Name System: sistema de nombres de dominio.
iii. CDF del inglés Cumulative Distribution Function: distribución de probabilidad.
iv. Período de Medición: constituye al período de tiempo que se desea medir definido por un día de inicio y un día de fin.
v. FQDN del inglés Fully Qualified Domain Name: nombre de dominio expresado en su totalidad.
vi. RTT del inglés Round Trip Time: tiempo que toma a un paquete IP en ir y volver entre dos hosts de una red.
vii. Servidor de recepción: servidor que recibe los resultados de mediciones realizadas por la herramienta de medición de calidad de servicio, la herramienta de medición individual y la App.
viii. Servidor de registro: servidor donde los usuarios pueden registrar y administrar sus cuentas.
ix. SUBTEL: Subsecretaría de Telecomunicaciones del Ministerio de Transportes y Telecomunicaciones del Gobierno de Chile.
x. Traffic Shaping: control de tráfico de red con el objetivo de mejorar o degradar el servicio de acceso a Internet para alcanzar un cierto nivel de servicio.
xi. Medición: procedimiento mediante el cual una herramienta de medición de calidad de servicio, una herramienta de medición individual o una App realiza una medición de las establecidas en la norma contra algún servidor.
xii. Clase: agrupación de servicios de acceso a Internet con una misma tecnología, velocidad de transferencia y nivel de calidad.
xiii. SLA del inglés Service Level Agreement: corresponde a nivel de calidad de servicio de acceso a Internet en los términos más adelante especificados.
2. Consideraciones Generales
2.1 Tecnologías
Para efectos de este protocolo, las tecnologías de medición se agrupan en tres categorías:
Fijas: aquellas que proveen conectividad a una ubicación geográfica fija utilizando tecnologías alámbricas;
Fijas inalámbricas: aquellas que proveen conectividad a una ubicación con tecnologías de última milla inalámbricas; y finalmente,
Móviles: aquellas que proveen conectividad inalámbrica en múltiples ubicaciones geográficas.
Cuadro 2.1: Lista de Tecnologías (no taxativa)
Será responsabilidad del OTI identificar las diferentes tecnologías utilizadas actualmente y que puedan aparecer en el futuro y recomendar su incorporación a la Subsecretaría.
2.2. Alcance de las mediciones
Un ISP entrega un servicio de acceso a Internet a sus clientes. Para ello, debe preocuparse principalmente de resolver la conectividad en tres alcances: su propia red de acceso a los clientes (nacional Tipo b), su interconexión con otros ISPs nacionales (nacional Tipo a) y sus enlaces internacionales hacia el resto de Internet (internacional). Lo anterior de acuerdo a las definiciones del artículo 2º de esta norma.
2.3. Datos Ambientales
Los datos ambientales corresponden a información obtenida al momento de realizar cada una de las mediciones, permitiendo contextualizar cada una de las mediciones realizadas, de acuerdo a lo indicado en el artículo 19 de la presente norma técnica. Cada prueba debe ir acompañada de la mayor cantidad de datos ambientales, dependiendo del tipo de tecnología de red con la que el usuario está accediendo a Internet al momento de realizar dicha prueba.
A continuación, se presenta una lista inicial con los datos ambientales requeridos para ser informados. El OTI podrá recomendar modificaciones a la Subsecretaría, en base a la experiencia y evolución tecnológica:
. Identificador de usuario:
- ID asignado al momento del registro en la base de datos
. Identificador de la herramienta de medición de calidad de servicio, la herramienta de medición individual o App:
- ID asignado al momento del registro en la base de datos
. Marca y modelo equipo cliente:
- ID del modelo y marca del equipo del cliente
. Fecha y hora de la medición
. Número de Teléfono del usuario
. Gateway IP
- IP del router del cliente
. Gateway MAC
- MAC del router del cliente
. IP Públicas
- IP públicas de los equipos del cliente
. IMEI del equipo del usuario
. IMSI del usuario
. Sistema Operativo:
- Nombre del sistema operativo instalado en el dispositivo
- Versión del sistema operativo instalado en el dispositivo
. Memoria RAM:
- Capacidad total de memoria RAM
- Cantidad de memoria RAM en uso
. CPU:
- Porcentaje de uso de CPU
. Proveedor de Servicio:
- ID del ISP con quien contrató el servicio el usuario
. Operador de Red:
- ID del operador de red que soporta el servicio del usuario
. Tráfico cruzado:
- Número de bytes transmitidos
- Número de bytes recibidos
. Ubicación geográfica:
- Latitud geográfica
- Longitud geográfica
- Altitud geográfica
. Tipo de Conexión:
- Tipo de conexión (WiFi, Móvil, WiMax, etc)
. Información WiFi:
- Identificador de red WiFi (SSID)
- Frecuencia de red medida en GHz
- Indicador de intensidad de señal (RSSI) medido en dBm
- Número de dispositivos conectados
. Potencia de Recepción:
- Potencia de recepción del equipo del usuario en dBm
. Frecuencias de red móvil
- Frecuencias utilizadas por el equipo móvil para acceder a la red durante las mediciones.
2.4. Instrumentos de medición
Los instrumentos de medición consisten en servidores, aplicación, herramientas de medición individual y herramientas de medición de calidad de servicio, según las definiciones de esta norma.
3. Consideraciones para Mediciones de Calidad de Servicio
Los criterios, definiciones y protocolos referidos a las mediciones de calidad de servicio deberán observar lo establecido en el decreto supremo Nº 368, del 15 de diciembre del 2010, del Ministerio de Transportes y Telecomunicaciones, en la resolución exenta Nº 3.729 de 2011 y sus modificaciones. Adicionalmente, deberá tenerse en consideración lo señalado en el artículo 21º de la presente norma.
4. Consideraciones para App
La App es descargada y utilizada voluntariamente por los usuarios por lo que no es posible instalar un número determinado por parte del OTI, como tampoco distribuirlas temporal ni geográficamente.
En el mismo sentido, la disponibilidad del equipo del usuario para poder realizar mediciones depende de factores que no son controlables por el OTI, tales como; que el equipo esté apagado, que el equipo no esté bloqueado para transmitir y recibir datos, y otros.
El OTI deberá determinar si las mediciones obtenidas por la App son significativas estadísticamente. Se calculará tanto la confiabilidad estadística para el conjunto de las mediciones de usuarios agrupados, como la confiabilidad estadística por cada usuario en particular.
5. Indicadores Cuantitativos y mediciones
Las mediciones realizadas para cada indicador deben ser realizadas de forma independiente y a lo más una medición a la vez. En otras palabras, no deben seguir ningún orden predeterminado ni deben influir las unas con las otras.
Reportarán los resultados de sus mediciones a alguno de los servidores de recepción. Para el envío se definirá una API Restful usando de formato para los datos JSON según el formato estándar recomendado por el OTI a la Subsecretaría.
5.1 Velocidad de Transmisión de datos
Se define el ancho de banda o la velocidad de transferencia desde A hacia B como la cantidad máxima de bits de datos (payload) que se logran transmitir desde A hacia B con una conexión HTTPS sobre TCP/IP durante una unidad de tiempo (segundos), sin incluir los datos de control necesarios en la comunicación (e.g. encabezados TCP e IP). Si fuese necesario para realizar una medición adecuada, podrán configurarse con múltiples sesiones TCP.
En el caso de este protocolo, la velocidad de transferencia se mide desde una herramienta de medición de calidad de servicio, una herramienta de medición individual o App hacia un servidor (subida) y desde un servidor hacia una herramienta de medición de calidad de servicio, una herramienta de medición individual o App (bajada).
En adelante se habla indistintamente de velocidad, pero se entiende que se deberán realizar los mismos pasos para medir y calcular los indicadores de velocidad de subida y bajada por separado. Cuando sea necesario diferenciar entre velocidad de subida y velocidad de bajada se explicitará.
5.1.1 Forma de medición
Se debe medir la velocidad transmitiendo datos aleatorios entre una herramienta de medición de calidad de servicio, una herramienta de medición individual o App y un servidor web. La transferencia de los datos se realizará mediante el protocolo HTTP 1.1, de tal forma que la herramienta de medición de calidad de servicio, la herramienta de medición individual o App y el servidor sean respectivamente el cliente y servidor HTTP.
El tamaño mínimo de datos a transmitir es tal que imponga que la medición dure al menos 5 segundos. Para permitir la estabilización de los parámetros de conexión TCP se deberán descartar los primeros bytes de transmisión, correspondientes a la denominada "rampa de subida". Es decir, el tiempo se podrá comenzar a medir desde el instante en que se hayan transmitido los bytes correspondientes a la rampa de subida, denominado t_inicio. Para estimar el fin de la rampa de subida, se debe calcular de forma dinámica la suavización de la curva de velocidad instantánea (utilizando un algoritmo de media móvil), y analizar en qué momento las variaciones en esta curva dejan de ser significativas. Para esto, se debe calcular la estabilización de la velocidad midiendo el gradiente de la curva (valores específicos deben ser calculados posteriormente según experiencia del OTI).
Cada medición de velocidad deberá cumplir con los siguientes pasos:
i. Obtención de un ticket: Previo a cada medición de velocidad, la herramienta de medición de calidad de servicio, la herramienta de medición individual o App deberá obtener un ticket que la autorizará a realizar la medición. Para eso, se dispondrá de un servidor de autentificación central administrado por el OTI que entregue estos tickets.
Cada ticket autoriza a una herramienta de medición de calidad de servicio, una herramienta de medición individual o App a realizar N mediciones, con N definido por el OTI al momento de la solicitud del ticket. Tanto la herramienta de medición de calidad de servicio, la herramienta de medición individual o App como servidores instalados en cada ISP deberán ser previamente informados y registrados en el servidor de autenticación.
ii. Conexión a un servidor: para comenzar la medición, la herramienta de medición de calidad de servicio, la herramienta de medición individual o App debe establecer una conexión TCP a un servidor HTTP de medición en el puerto 80 y presentar el ticket de autenticación en el encabezado HTTP utilizando el esquema de Bearer Tokens (RFC 6750). La herramienta de medición de calidad de servicio, la herramienta de medición individual o App deberán utilizar la dirección IP para conectarse con el servidor de medición, no el nombre DNS si lo tuviese, para evitar pruebas fallidas por problemas de configuración de DNS.
iii. Realización de una medición: Para la velocidad de bajada, la herramienta de medición de calidad de servicio, la herramienta de medición individual o App deberá enviar un HTTP Request con el método GET y la dirección Request-URI: /data/[rand], donde [rand] es un texto alfanumérico aleatorio de 16 caracteres usando los caracteres [a-z] en minúsculas y [0-9], ayudando a prevenir el uso de contenido en caché. Además de presentar los encabezados de autentificación la herramienta de medición de calidad de servicio, la herramienta de medición individual o App deberá incluir el encabezado: Cache-Control: no-cache, private.
El HTTP Response enviado por el servidor deberá especificar el encabezado (Connection: close). Una vez enviados los encabezados del HTTP Response, el servidor deberá enviar datos en formato binario (es decir, sin ninguna codificación), incompresibles y aleatorios por un mínimo de 5[s], contados una vez transcurrido el periodo de estabilización (rampa de subida). Pasados los 5[s] tanto el servidor como la herramienta de medición de calidad de servicio, la herramienta de medición individual o App podrán cerrar la conexión a su voluntad, y se registrarán los datos transferidos a partir de tinicio.
Para la velocidad de subida, la herramienta de medición de calidad de servicio, la herramienta de medición individual o App deberá enviar un HTTP Request con el método POST en la dirección Request-URI: /data. Además de presentar los encabezados de autentificación la herramienta de medición de calidad de servicio, la herramienta de medición individual o el App deberá incluir los encabezados: Cache-Control: no-cache, private y Content-Type: application/octet-stream. Una vez enviados los encabezados del HTTP Request, la herramienta de medición de calidad de servicio, la herramienta de medición individual o el App debe escribir datos en formato binario (es decir, sin ninguna codificación), incompresibles y aleatorios por al menos 5[s] una vez transcurrido el tiempo de estabilización (rampa de subida). Pasados los 5[s] tanto el servidor como la herramienta de medición de calidad de servicio, la herramienta de medición individual o el App podrán cerrar la conexión a su voluntad, y se registrarán los datos transferidos a partir de tinicio.
Adicionalmente se deberá considerar que:
. El tiempo en que empieza la medición se conoce como tinicio y el tiempo en que se termina la medición como t_fin. Si una medición durará más de 60[s] se deberá cerrar la conexión y registrar el tiempo de fin tal que: t_fin - t_inicio > 60[s]
. Cada ticket emitido devengará obligatoriamente N muestras de medición, independiente de los resultados obtenidos, con N el valor entregado previamente junto al ticket.
. La herramienta de medición de calidad de servicio, la herramienta de medición individual o el App podrá establecer si lo desea, múltiples conexiones, secuenciales o paralelas, para realizar la medición, e incluso reintentar en caso de algún error mientras no se alcance la duración máxima de la prueba.
. Las muestras deberán ser independientes. Es decir, el hecho de que una muestra entregue un valor alto o bajo, o que la medición sea fallida, no deberá influir en el instante de tiempo que se efectúe la siguiente medición.
5.1.1.1 Medición fallida
Se interpretará que una medición de velocidad de transferencia es fallida cuando no logra transferir al menos el doble del ancho de banda nominal (ABN) en 60 segundos o menos contados desde la obtención del ticket.
5.1.1.2 Medición inválida
Se interpretará que una medición de velocidad de transferencia es inválida cuando los datos ambientales indiquen que la medición no es representativa debido a factores externos que impactan fuertemente en el resultado de la medición. Las variables ambientales y valores precisos que permitan concluir que una medición es inválida deberán ser recomendados por el OTI a la Subsecretaría, sin que esta recomendación tenga carácter vinculante en su determinación o actualización. Lo anterior es sin perjuicio de que la Subsecretaría podrá determinar y actualizar estas variables y valores, cuando ésta estime necesario.
5.1.2. Cálculo del Indicador para App
Cada medición de velocidad está caracterizada por el tipo (subida o bajada), la clase, el alcance nacional Tipo a), Tipo b) o internacional y la fecha (timestamp) de medición.
Para cada medición se calcula la velocidad de transmisión como cociente entre los datos transmitidos y el tiempo de transferencia. El tiempo de transferencia se define como el tiempo transcurrido entre el instante en que empieza la transferencia de datos y en el que finaliza la medición.
Para cada día durante el periodo de medición, se calcula el promedio y desviación estándar de todas las velocidades medidas (descartando las fallidas e inválidas) del mismo tipo, clase, alcance y horario (alto o bajo según la fecha [timestamp] de medición).
Se define el indicador de velocidad de transmisión para un tipo, clase, alcance y horario (bajo o alto) como el promedio y desviación estándar de todos los promedios diarios de las velocidades medidas en el periodo de medición de ese tipo, clase, alcance y fecha en el horario. La desviación estándar para el indicador se calcula como la raíz cuadrada de la suma de los cuadrados de la desviación estándar calculados para cada día del periodo de medición.
Adicionalmente se deberán indicar los percentiles 5 % y 95 % para las velocidades, los que se deberán calcular considerando todas las velocidades promedio de cada día.
La velocidad de transmisión percentil 5 % corresponde a la velocidad mínima que supere al 5 % de todas las velocidades.
Similarmente, la velocidad de transmisión percentil 95 % corresponde a la velocidad mínima que supere al 95 % de todas las velocidades.
Adicionalmente se calcularán indicadores para cada usuario, es decir, agrupando por tipo, clase, alcance, horario y usuario.
5.1.3. Confiabilidad Estadística
Se calculará el error estadístico de las mediciones considerando un 95% confiabilidad. Para cada tipo, clase, alcance y horario (bajo o alto), el error estadístico se calcula según la fórmula:
Donde:
A es el valor de que se corresponde con un valor en ordenada de 0,95 de una función de distribución de probabilidad acumulada (CDF) de una distribución t-student definida a partir de las estimaciones de media y varianza anteriores y del número total de equipos que constituyen el sistema de medidas para el servicio (n - 1 grados de libertad).
n, es el número de días o tramo horario, según corresponda, del periodo de medición de ese tipo, clase, alcance y horario.
S, es la desviación estándar de todos los promedios diarios o tramos de las velocidades medidas en el periodo de medición de ese tipo, clase, alcance y horario.
ee, es el error estadístico.
5.1.3.1 Confiabilidad mediciones App
En el caso de las mediciones usando App, se podrá calcular tanto la confiabilidad estadística para el conjunto de las mediciones de la App, como la confiabilidad estadística por cada usuario en particular.
5.1.4. Proporción transmisiones de datos fallidas
Para cada tipo, clase, alcance y horario (bajo o alto), se deberá calcular la proporción de transmisiones de datos fallidas como el cociente entre la cantidad de mediciones de velocidad fallidas y el total de mediciones de velocidad del mismo tipo, clase, alcance y horario (alto o bajo según la fecha [timestamp] de medición).
5.2 Retardo (Latencia) y Jitter
El retardo desde A hacia B es el tiempo necesario para enviar un paquete de A a B, y se mide como la mitad del tiempo necesario para enviar y recibir un paquete UDP entre A y B. Cabe destacar que este tiempo incluye el tiempo de transporte de los paquetes involucrados por la red así como el tiempo de procesamiento de los mismos en los equipos A y B.
Jitter se define como la variabilidad temporal del retardo.
En el caso de este protocolo, el retardo se mide desde una herramienta de medición de calidad de servicio, una herramienta de medición individual o un App hacia un listado de servidores con alcance nacional o internacional.
5.2.1. Forma de medición
Una medición de retardo se realiza enviando un tren de al menos 5 paquetes UDP a, por lo menos, un servidor con alcance nacional o internacional, contabilizando el tiempo que toma recibir las respuestas desde el servidor Eco para cada paquete UDP enviado. Los paquetes UDP enviados deberán tener un tamaño total (incluyendo encabezados IP y UDP) de 576 bytes, tanto para IPv4 como IPv6, lo cual representa el mayor tamaño que continúa asegurando el envío de paquetes sin fragmentar. Por cada paquete UDP enviado por una herramienta de medición de calidad de servicio, una herramienta de medición individual o un App, se deberá esperar al menos 1 segundo para enviar otro paquete del mismo tipo al mismo servidor. La diferencia de tiempo entre el envío de un paquete y la recepción de su respuesta se conoce como RTT.
5.2.1.1 Paquete perdido
Se considerará un paquete perdido cuando la respuesta UDP no retorne o demore más de 5 segundos.
5.2.1.2 Medición fallida
Se considerará una medición fallida cuando todos los paquetes del tren son considerados perdidos.
5.2.1.3 Medición inválida
Se interpretará que una medición de retardo es inválida cuando los datos ambientales indiquen que la medición no es representativa debido a factores externos que impactan fuertemente en el resultado de la medición. Las variables ambientales y valores precisos que permitan concluir que una medición es inválida deberán ser recomendados por el OTI a la Subsecretaría, sin que esta recomendación tenga carácter vinculante en su determinación o actualización. Lo anterior es sin perjuicio de que la Subsecretaría podrá determinar y actualizar estas variables y valores, cuando esta estime necesario.
Se define el retardo como el promedio del RTT de cada paquete no perdido del tren dividido por 2.
Se define el Jitter como la desviación estándar del cálculo del promedio del retardo.
Se define la tasa de paquetes perdidos como el cociente entre el número de paquetes perdidos del tren y el total de paquetes del tren.
5.2.2 Cálculo del Indicador para App
Cada medición de retardo está caracterizada por el alcance (nacional tipo a, nacional tipo b o internacional) y la fecha (timestamp) de medición.
Para cada día durante el periodo de medición, se calcula el promedio y desviación estándar de todos los retardos (descartando los fallidos e inválidos), del jitter y de la tasa de paquetes perdidos del mismo alcance y segmento horario (alto o bajo según la fecha [timestamp] de medición).
Se define el indicador de retardo, jitter y tasa de paquetes perdidos para un alcance y segmento horario (bajo o alto) como el promedio y desviación estándar de todos los promedios diarios de retardo, jitter y tasa de paquetes perdidos en el periodo de medición de ese alcance y fecha en el horario.
5.2.3 Confiabilidad estadística
Se calculará el error estadístico de las mediciones considerando un 95% confiabilidad. Para cada alcance y horario (bajo o alto), el error estadístico se calcula para cada indicador (retardo, jitter y tasa de paquetes perdidos) según la fórmula:
Donde:
A es el valor de que se corresponde con un valor en ordenada de 0,95 de una función de distribución de probabilidad acumulada (CDF) de una distribución t-student definida a partir de las estimaciones de media y varianza anteriores y del número total de equipos que constituyen el sistema de medidas para el servicio (n - 1 grados de libertad).
n, es el número de días o tramo horario, según corresponda, del periodo de medición de ese alcance y horario.
S, es la desviación estándar de todos los promedios diarios o tramos medidos de ese alcance y horario.
ee, error estadístico.
5.2.3.1 Confiabilidad mediciones App
En el caso de las mediciones usando App, se podrá calcular tanto la confiabilidad estadística para el conjunto de las mediciones de la App, como la confiabilidad estadística por cada usuario en particular.
5.3. Disponibilidad de Acceso Web
La disponibilidad de acceso web se define como el rendimiento que presenta una herramienta de medición de calidad de servicio, una herramienta de medición individual o un App al acceder a una serie de sitios web simulando una navegación normal por parte de los usuarios.
5.3.1 Forma de Medición
Una medición de disponibilidad de sitios web se realiza descargando el contenido de una lista de sitios recomendados por el OTI y aprobados por la Subsecretaría. Por cada sitio web, la herramienta de medición de calidad de servicio, la herramienta de medición individual o App, debe realizar la descarga de su contenido sin considerar ningún tipo de caché y debe registrar el tiempo de descarga, el tamaño de descarga y el código de la respuesta obtenida (200, 404, etc). Adicionalmente, se debe guardar el hash correspondiente al contenido descargado. Si un sitio web toma más de 5 segundos en cargar, esta prueba se debe marcar como fallida, es decir, el sitio no logró cargarse (valor modificable según posterior experiencia).
Dada la lista de sitios a probar, la disponibilidad de acceso web se calcula como el cociente entre el número de sitios correctamente cargados (descontando las pruebas de sitios fallidas) y el total de sitios de prueba.
5.3.1.1 Medición inválida
Se interpretará que una medición de disponibilidad de acceso web es inválida cuando los datos ambientales indiquen que la medición no es representativa debido a factores externos que impactan fuertemente en el resultado de la medición. Las variables ambientales y valores precisos que permitan concluir que una medición es inválida deberán ser recomendados por el OTI a la Subsecretaría, sin que esta recomendación tenga carácter vinculante en su determinación o actualización. Lo anterior es sin perjuicio de que la Subsecretaría podrá determinar y actualizar estas variables y valores, cuando esta estime necesario.
5.3.2 Cálculo del Indicador para App
Cada medición de disponibilidad de acceso web está caracterizada por la fecha (timestamp) de medición.
Para cada día durante el periodo de medición, se calcula el promedio y desviación estándar de todos las mediciones de disponibilidad de acceso web (descartando las inválidas) del mismo horario (alto o bajo según la fecha (timestamp) de medición).
Se define el indicador de disponibilidad de acceso web para un horario (bajo o alto) como el promedio y desviación estándar de todos los promedios diarios de disponibilidad de acceso web en el periodo de medición de esa fecha en el horario.
5.3.3. Confiabilidad estadística
Se calculará el error estadístico de las mediciones considerando un 95% confiabilidad. Para cada horario (bajo o alto), el error estadístico para la disponibilidad de acceso web se calcula según la fórmula:
Donde:
A es el valor de que se corresponde con un valor en ordenada de 0,95 de una función de distribución de probabilidad acumulada (CDF) de una distribución t-student definida a partir de las estimaciones de media y varianza anteriores y del número total de equipos que constituyen el sistema de medidas para el servicio (n - 1 grados de libertad).
n, es el número de días o tramo horario, según corresponda, del periodo de medición de ese horario.
S, es la desviación estándar de todos los promedios diarios o tramos medidos de ese horario.
ee, error estadístico.
5.3.3.1 Confiabilidad mediciones App
En el caso de las mediciones usando App, se podrá calcular tanto la confiabilidad estadística para el conjunto de las mediciones de la App, como la confiabilidad estadística por cada usuario en particular.
5.4 Cantidad de las mediciones y datos ambientales
Para efectos del cálculo de las mediciones promedio, la cantidad de mediciones instantáneas que deberá realizar el OTI será definida por Subtel considerando las recomendaciones de un estudio financiado por los ISPs. Dicho estudio deberá incluir un análisis y reglas de validez de las mediciones así como una propuesta de las variables ambientales a considerar y los valores precisos de éstas.
El estudio mencionado será realizado por un organismo o institución de reconocido prestigio nacional y/o internacional en los temas analizados, y será escogido por Subtel entre una terna propuesta por el Comité de Representativo. Asimismo, el estudio deberá considerar las recomendaciones, el estado del arte, los principios y estándares internacionalmente aceptados sobre la materia de organismos, tales como, y sin ser taxativos, International Organization for Standardization (ISO), Organisation for Economic Co-operation and Development (OCDE), International Telecommunication Union (ITU), European Telecommunications Standards Institute (ETSI), Broadband Forum y The 3rd Generation Partnership Project (3GPP).
El estudio comprenderá dos etapas, la primera de definición del marco metodológico y la segunda etapa corresponderá a una propuesta de ajustes basados en la información recopilada por el OTI en el periodo de marcha blanca. Ambas etapas deberán ser finalizadas en plazos suficientes para que puedan desarrollarse las actividades emanadas de las Bases de Licitación y la normativa correspondiente.
