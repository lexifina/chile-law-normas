ANEXO 1
Protocolo de Mediciones de Calidad de Red e Individuales
En este anexo se especifican los criterios y protocolos adicionales que complementan la normativa vigente para la ejecución de las mediciones de calidad de red y mediciones individuales de acceso a Internet, así como también las establecidas en el decreto supremo N° 368, del 15 de diciembre de 2010, del Ministerio de Transportes y Telecomunicaciones, y resolución exenta N°3.729 de 2011.
1. Glosario
2. Consideraciones Generales
2.1 Tecnologías
2.2 Nivel de calidad
2.3 Agrupación de servicios de acceso a Internet en clases
2.3.1 Ajustes e introducción de nuevas clases
2.3.2. Clientes activos
2.4. Alcance de las mediciones
2.5. Datos Ambientales
2.6. Sondas y servidores
3. Consideraciones para Sondas
3.1. Cantidad de sondas
3.2. Cantidad de servidores
3.3. Representatividad temporal de las Sondas
3.4. Disponibilidad mínima del sistema de medición de las Sondas
3.5. Representatividad geográfica de las Sondas
3.5.1. Restricciones para tecnologías fijas
3.5.2. Restricciones para tecnologías móviles
4. Consideraciones para APP
5. Indicadores Cuantitativos y mediciones
5.1 Velocidad de Transmisión de datos
5.1.1 Forma de medición
5.1.1.1 Medición fallida
5.1.1.2 Medición inválida
5.1.2. Cálculo del Indicador para Sondas
5.1.3. Cálculo del Indicador para APP
5.1.4. Confiabilidad Estadística
5.1.4.1 Confiabilidad mediciones APP
5.1.5. Proporción transmisiones de datos fallidas
5.2 Retardo (Latencia) y Jitter
5.2.1. Forma de medición
5.2.1.1 Paquete perdido
5.2.1.2 Medición fallida
5.2.1.3 Medición inválida
5.2.2 Cálculo del Indicador para Sondas
5.2.3. Confiabilidad estadística
5.2.3.1 Confiabilidad mediciones APP
5.3. Disponibilidad de Acceso Web
5.3.1 Forma de Medición
5.3.1.1 Medición inválida
5.3.2 Cálculo del Indicador para Sondas
5.3.3. Confiabilidad estadística
5.3.3.1 Confiabilidad mediciones APP
1. Glosario
i. Ancho de Banda Nominal: velocidad de transferencia ofertada por el ISP a algún cliente quien contrata el servicio de conectividad a Internet.
ii. DNS del inglés Domain Name System: sistema de nombres de dominio.
iii. CPE del inglés Customer-Premises Equipment: equipo local del cliente que otorga conectividad a Internet.
iv. CDF del inglés Cumulative Distribution Function: distribución de probabilidad.
v. Periodo de Medición: constituye al período de tiempo que se desea medir definido por un día de inicio y un día de fin.
vi. FQDN del inglés Fully Qualified Domain Name: nombre de dominio expresado en su totalidad.
vii. ICMP del inglés Internet Control Message Protocol: protocolo IP utilizado para transmitir información sobre el estado de la red.
viii. RTT del inglés Round Trip Time: tiempo que toma a un paquete IP en ir y volver entre dos hosts de una red.
ix. Servidor de medición: servidor que es contraparte en una medición de QoS conectado a Internet con, al menos, una dirección IP pública accesible sin traffic shaping y habilitado para responder mediciones de al menos velocidad de transferencia y/o retardo.
x. Servidor de recepción: servidor que recibe los resultados de mediciones realizadas por sondas y app.
xi. Servidor de registro: servidor donde los usuarios pueden registrar y administrar sus cuentas.
xii. Subtel: Subsecretaría de Telecomunicaciones del Ministerio de Transportes y Telecomunicaciones del Gobierno de Chile.
xiii. Sonda de medición: una unidad de software/hardware dependiente y controlada por el OTI, capaz de realizar mediciones periódicas para los indicadores de calidad.
xiv. App: unidad de software descargada por los usuarios para medir la velocidad y otros parámetros de acceso a Internet.
xv. Traffic Shapping: control de tráfico de red con el objetivo de mejorar o degradar el servicio de acceso a Internet para alcanzar un cierto nivel de servicio.
xvi. Medición: procedimiento mediante el cual una sonda o App realiza una medición de las establecidas en la norma contra algún servidor.
xvii. Clase: agrupación de servicios de acceso a Internet con una misma tecnología, velocidad de transferencia y nivel de calidad.
xviii. QoS del inglés Quality of Service: corresponde a la calidad del servicio de acceso a Internet.
xix. SLA del inglés Service Level Agreement: corresponde a nivel de calidad del servicio de acceso a Internet en los términos más adelante especificados.
2. Consideraciones Generales
2.1 Tecnologías
Para efectos de este protocolo, las tecnologías de medición se agrupan en tres categorías:
Fijas: aquellas que proveen conectividad a una ubicación geográfica fija utilizando tecnologías alámbricas;
Fijas inalámbricas: aquellas que proveen conectividad a una ubicación con tecnologías de última milla inalámbricas; y finalmente,
Móviles: aquellas que proveen conectividad inalámbrica en múltiples ubicaciones geográficas.
Será responsabilidad del OTI identificar las diferentes tecnologías utilizadas actualmente y que puedan aparecer en el futuro y recomendar su incorporación a la Subsecretaría.
2.2 Nivel de calidad
Un nivel de calidad (SLA) corresponde a una configuración por parte del ISP que tenga un efecto sobre cualquiera de los indicadores de calidad definidos.
En caso que un servicio de acceso a Internet presente múltiples configuraciones de niveles de calidad, se deberán presentar indicadores para cada configuración de nivel de calidad. Por ejemplo, si un servicio de acceso a Internet presenta cuotas de tráfico que afecten la velocidad, en realidad dicho servicio presenta dos configuraciones de nivel de calidad, una antes y otra después de la aplicación de la cuota, por lo que se deberán calcular indicadores de calidad para antes y después de la aplicación de dicha cuota.
2.3 Agrupación de servicios de acceso a Internet en clases
Cada ISP deberá agrupar e informar al OTI sus servicios de acceso a Internet ofrecidos en clases, siempre y cuando dichos servicios utilicen la misma tecnología, velocidad y nivel de calidad. Los servicios adicionales que un ISP pueda (o no) proveer, como telefonía o televisión, deberán ser ignorados para la agrupación por clase.
La agrupación por clase se debe hacer por separado para velocidades de subida y velocidades de bajada. Es decir, un mismo servicio de acceso a Internet estará contabilizado una vez en alguna clase de subida y una vez en alguna clase de bajada. Para efectos de las mediciones y cálculo de indicadores, todas las mediciones se harán con respecto a las clases de bajada, excepto el indicador de velocidad de subida que será el único en utilizar las clases de subida.
Si una persona contrata más de un servicio de conectividad a Internet, cada servicio de conectividad deberá ser contabilizado como un cliente en alguna clase. Por ejemplo, si una persona contrata un servicio de conectividad fija ADSL y además dos servicios de conectividad móvil, entonces se entenderá que hay 3 servicios en total que deben ser asignados en alguna clase como un cliente por clase.
En el caso que un servicio de acceso a Internet presente múltiples configuraciones de niveles de calidad se deberá asignar cada nivel de calidad a una clase diferente y se deberá contabilizar la fracción del cliente que corresponda en cada nivel de calidad. Por ejemplo, si un servicio de acceso a Internet ofrece 2 configuraciones de nivel de calidad entonces existirán 2 clases asociadas cA y c B para un mismo cliente, por lo que se deberá contabilizar como ½ cliente asociado a cada una de ellas.
El OTI deberá realizar mediciones y presentar indicadores para todas las clases, y se deberá calcular el número de clientes por región que cada clase representa para efecto del cálculo de sondas detallado en este protocolo.
Para efectos de lo anterior, los ISPs deberán informar semestralmente al OTI la cantidad de sus clientes según clase, tecnología, velocidad, nivel de calidad, por región y otros parámetros que requiera el OTI para cumplir los objetivos de medición de acuerdo a la presente norma y reglamento correspondiente.
2.3.1 Ajustes e introducción de nuevas clases
El conjunto de clases a medir podrá ir cambiando en el tiempo y deberá ser revisado y ajustado por el OTI antes de comenzar el siguiente período de medición.
Si d es la fecha de inicio del próximo período de medición, entonces en la fecha d - 1 mes se deben calcular los clientes activos, y en base a éstos se deben identificar las clases que serán medidas a partir de d, pudiendo darse los siguientes casos:
Si en la fecha d - 1 mes la clase ya ha cursado al menos un período completo de medición, se debe revisar si es necesario ajustar el número de sondas para cumplir con la confiabilidad estadística y la representatividad geográfica.
Si en la fecha d - 1 mes la clase no es nueva, pero aún no ha cursado ningún período completo de medición, se debe ajustar el número de sondas para cumplir con la representatividad geográfica.
Si en la fecha d - 1 mes la clase es nueva, se deben distribuir sondas para cumplir con la representatividad geográfica.
2.3.2. Clientes activos
En una fecha cualquiera, los clientes activos con respecto a esa fecha serán aquellos que hayan hecho uso del servicio de acceso a Internet, de cualquier forma, en los últimos 90 días. Esto incluye tantos clientes con planes como clientes de pre y post pago.
2.4. Alcance de las mediciones
Un ISP entrega un servicio de acceso a Internet a sus clientes. Para ello, debe preocuparse principalmente de resolver la conectividad en tres alcances: su propia red de acceso a los clientes (nacional Tipo b), su interconexión con otros ISPs nacionales (nacional Tipo a) y sus enlaces internacionales hacia el resto de Internet (internacional).
Las mediciones tendrán el siguiente alcance:
i. Medición de alcance nacional:
a. Tipo a) desde una sonda o aplicación en equipo del lado usuario hasta un servidor de medición que se encuentra en el territorio nacional y en la red de otro ISP distinto del que provee el servicio.
b. Tipo b) desde una sonda o aplicación en equipo del lado usuario hasta un servidor de medición que se encuentra en las redes del mismo ISP que provee el servicio, antes de llegar a un Punto de Intercambio de Tráfico (PIT) o enlaces con otros ISPs.
Estos servidores de medición se denominarán Servidores Nacionales.
ii. Medición de alcance internacional: Aquella que se efectúa desde una sonda o aplicación en equipo del lado usuario hasta un servidor de medición que se encuentre en alguna ubicación fuera del territorio nacional, denominado servidor internacional.
2.5. Datos Ambientales
Los datos ambientales corresponden a información obtenida al momento de realizar cada una de las mediciones, permitiendo contextualizar cada una de las mediciones realizadas.
Cada prueba debe ir acompañada de la mayor cantidad de datos ambientales, dependiendo del tipo de tecnología de red con la que el usuario está accediendo a Internet al momento de realizar dicha prueba.
A continuación se presenta una lista inicial con los datos ambientales requeridos para ser informados. El OTI podrá recomendar modificaciones a la Subsecretaría, en base a la experiencia y evolución tecnológica:
. Identificador de usuario:
- ID asignado al momento del registro en la base de datos
. Identificador de la sonda/app:
- ID asignado al momento del registro en la base de datos
. Marca y modelo equipo cliente:
- Id del modelo y marca del equipo del cliente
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
- Tipo de conexión (WiFi, Móvil, WiMax, etc.)
. Información WiFi:
- Identificador de red WiFi (SSID)
- Frecuencia de red medida en GHz
- Indicador de intensidad de señal (RSSI) medido en dBm
- Número de dispositivos conectados
. Potencia de Recepción:
- Potencia de recepción del equipo del usuario en dBm
. Frecuencias de red móvil:
- Frecuencias utilizadas por el equipo móvil para acceder a la red durante las mediciones.
2.6. Sondas y servidores
Los instrumentos de medición consisten en servidores, aplicación y sondas de medición que se presentan a continuación:
. Un "servidor de medición" es contraparte en unas mediciones de QoS conectado a Internet con, al menos una dirección IP pública accesible sin traffíc shaping y habilitado para responder mediciones de al menos velocidad de transferencia y/o retardo.
. Una sonda de medición es una unidad de software/hardware dependiente y controlada por el OTI, capaz de realizar mediciones periódicas para los indicadores de calidad.
. Una App de medición es una unidad de software descargada por los usuarios para medir la velocidad y otros parámetros de acceso a Internet.
3. Consideraciones para Sondas
3.1. Cantidad de sondas
La cantidad de sondas deberá ser, al menos, aquella requerida por la representatividad geográfica y corresponder a un número suficiente para garantizar un mínimo nivel de confiabilidad estadística para los indicadores de una clase, dado por:
. un intervalo de confianza de ± 0,05 y
. un nivel de confianza de 0,95.
Por lo tanto, el número de sondas dependerá de la variabilidad de las mediciones que el OTI obtenga para cada ISP para cada clase. Si en algún período de medición la confiabilidad calculada para un indicador es menor que la requerida, el OTI deberá publicar la confiabilidad de dicho indicador y será su responsabilidad corregir el número de sondas para alcanzar la confiabilidad mínima a más tardar en el período subsiguiente.
Una sonda podrá efectuar mediciones para más de una clase. El OTI puede cambiar dinámicamente la configuración del CPE adosado a la sonda para reutilizar la misma sonda en mediciones de múltiples clases, siempre y cuando se respeten las restricciones de representatividad temporal y representatividad geográfica.
3.2. Cantidad de servidores
La cantidad de servidores debe ser superior o igual a 1, y será responsabilidad del OTI proveer suficientes servidores de medición para garantizar la calidad de las mediciones.
3.3. Representatividad temporal de las Sondas
Tal y como especifica ETSI [4], cada sonda deberá efectuar mediciones periódicamente y a lo más cada 20 minutos, para cada indicador por clase y alcance a medir. Por ejemplo, si un período de medición consistiera de 3 meses, entonces cada sonda debería realizar al menos 3 x 24 x 365/4 = 6570 mediciones en dicho período.
Adicionalmente, y con el fin de no sesgar la representatividad geográfica, todas las sondas deberán utilizar la misma configuración de frecuencia para la misma clase y alcance en un mismo período de medición, siendo el número máximo de 6 mediciones por cada sonda, clase, alcance y hora.
3.4. Disponibilidad mínima del sistema de medición de las Sondas
El sistema de medición debe tener una disponibilidad de funcionamiento mínima para que sus mediciones sean consideradas como válidas. El cálculo de disponibilidad del sistema de mediciones para alguna clase deberá ser el menor de los siguientes porcentajes:
a. La tasa entre intentos de mediciones efectuados (independiente del resultado de la medición), y el número total de mediciones que el sistema ejecutaría en condiciones ideales para dicha clase.
b. La tasa de horas del período de medición en que el número de intentos de medición ejecutados no es inferior al número de sondas desplegadas para dicha clase por la frecuencia mínima de muestreo (3 veces por hora).
Se considerarán como válidas las muestras del sistema de medición para una clase si la disponibilidad durante el periodo de medición es igual o superior al 95%, y se considerarán inválidas las mediciones del sistema que tengan una disponibilidad inferior al 70%.
Los valores intermedios, es decir, inferiores a 95% e iguales o superiores a 70% podrán ser considerados como válidos por el OTI siempre y cuando se presente una justificación de fuerza mayor (e.g. cortes generalizados de energía, situaciones climatológicas o geológicas, etc.) y se logre la confiabilidad estadística exigida.
3.5. Representatividad geográfica de las Sondas
Se definen los siguientes criterios para distribuir sondas a lo largo del territorio nacional.
A continuación se indica la forma en que se deben distribuir geográficamente las sondas, tomando en consideración los clientes activos de cada clase y la distribución de los mismos en las regiones (según la distribución administrativa vigente):
. En las regiones en que un ISP tenga más de 400.000 clientes para una clase se desplegarán como mínimo 5 sondas para dicha clase.
. En las regiones en que el ISP tenga entre 200.000 y 400.000 clientes para una clase se desplegarán como mínimo 4 sondas para dicha clase.
. En las regiones (o agrupaciones de regiones) en que el ISP tenga entre 100.000 y 200.000 clientes para una clase se desplegarán como mínimo 3 sondas para dicha clase.
. En las regiones (o agrupaciones de regiones) en que el ISP tenga entre 25.000 y 100.000 clientes para una clase se desplegarán como mínimo 2 sondas para dicha clase.
. En las regiones (o agrupaciones de regiones) en que el ISP tenga menos de 25.000 clientes para una clase se desplegará como mínimo 1 sonda para dicha clase.
Adicionalmente, se deberán cumplir las siguientes restricciones para cada clase:
. Las agrupaciones de regiones no podrán abarcar nunca más de 200.000 clientes de una misma clase, y deberá ser entre regiones colindantes.
. Se deberá desplegar como mínimo dos sondas en todo el territorio nacional.
. Los clientes activos para efectos de estos cálculos deben ser considerados como se detalla en este protocolo.
. En el caso de tecnologías móviles se deberá considerar la dirección de contacto registrada para el cliente. En caso que se desconozca la dirección, se deberá considerar al cliente como habitante de alguna región o agrupación de regiones en las que el cliente hizo uso de servicio mayoritariamente en el último mes.
. Sólo se podrán instalar sondas en alguna comuna, si ya existen al menos s - 1 sondas en todas las otras comunas de la región o agrupación de regiones.
. Con el objetivo de no sesgar la representatividad geográfica, en caso de instalar un número mayor de sondas que el mínimo requerido, se deberá procurar mantener una proporcionalidad entre las sondas instaladas en cada región, o agrupación de regiones. Dicha proporcionalidad será verificada de la siguiente forma, sea k = s/m la tasa entre el número instalado s y el número mínimo m de sondas en una región (o agrupación de regiones), entonces se debe procurar que para todas las regiones (o agrupación de regiones) de una clase siempre:
. En el caso de tecnologías móviles se deberá asignar un cliente activo de una clase a la última región donde se utilizó el servicio de acceso a Internet.
3.5.1. Restricciones para tecnologías fijas
El OTI determinará la distribución y condiciones de las sondas para que sus ubicaciones sean similares al promedio de los clientes del ISP (por ejemplo, distancia de la última milla).
Para las tecnologías fijas, tratándose de una misma clase, no podrán conectarse dos sondas al mismo centro de acceso, salvo que ya exista al menos una sonda en cada centro de acceso de la región o agrupación de regiones.
Para las tecnologías fijas inalámbricas, la distancia entre la antena y sonda deberá ser al menos la distancia promedio de sus clientes en la respectiva región o agrupación de regiones.
3.5.2. Restricciones para tecnologías móviles
. El OTI determinará la distribución y condiciones de las sondas para que sus ubicaciones sean similares al promedio de los clientes del ISP (por ejemplo, intensidad de la señal inalámbrica).
. Adicionalmente, para una misma clase, dos sondas nunca deberán estar conectadas a la misma antena, salvo que ya exista al menos una sonda de la misma clase en cada antena de la región o agrupación de regiones.
4. Consideraciones para APP
La App es descargada y utilizada voluntariamente por los usuarios por lo que no es posible instalar un número determinado por parte del OTI, como tampoco distribuirlas temporal ni geográficamente.
En el mismo sentido, la disponibilidad del equipo del usuario para poder realizar mediciones depende de factores que no son controlables por el OTI, tales como: que el equipo esté apagado, que el equipo no esté bloqueado para transmitir y recibir datos, y otros.
El OTI deberá determinar si las mediciones obtenidas por la App son significativas estadísticamente. Se calculará tanto la confiabilidad estadística para el conjunto de las mediciones de usuarios agrupados, como la confiabilidad estadística por cada usuario en particular.
5. Indicadores Cuantitativos y mediciones
Las sondas y app realizan las mediciones técnicas de la calidad de Internet. Para todos los efectos son equivalentes, excepto que las sondas son controladas directamente por el OTI, mientras que la app es controlada tanto por los usuarios (mediciones instantáneas) como por el OTI (mediciones periódicas en background).
Las mediciones realizadas para cada indicador deben ser realizadas de forma independiente y a lo más una medición a la vez. En otras palabras, no deben seguir ningún orden predeterminado ni deben influir las unas con las otras.
Tanto las sondas como la app reportarán los resultados de sus mediciones a alguno de los servidores de recepción. Para el envío se definirá una API Restful usando de formato para los datos JSON según el formato estándar recomendado por el OTI a la Subsecretaría.
5.1 Velocidad de Transmisión de datos
Se define el ancho de banda o la velocidad de transferencia desde A hacia B como la cantidad máxima de bits de datos (payload) que se logran transmitir desde A hacia B con una conexión HTTPS sobre TCP/IP durante una unidad de tiempo (segundos), sin incluir los datos de control necesarios en la comunicación (e.g. encabezados TCP e IP). Si fuese necesario para realizar una medición adecuada, podrán configurarse con múltiples sesiones TCP.
En el caso de este protocolo, la velocidad de transferencia se mide desde una sonda/app hacia un servidor (subida) y desde un servidor hacia una sonda/app (bajada).
En adelante se habla indistintamente de velocidad, pero se entiende que se deberán realizar los mismos pasos para medir y calcular los indicadores de velocidad de subida y bajada por separado. Cuando sea necesario diferenciar entre velocidad de subida y velocidad de bajada se explicitará.
5.1.1 Forma de medición
Se debe medir la velocidad transmitiendo datos aleatorios entre una sonda/app de medición y un servidor web. La transferencia de los datos se realizará mediante el protocolo HTTP 1.1, de tal forma que la sonda/app y servidor sean, respectivamente, el cliente y servidor
El tamaño mínimo de datos a transmitir es tal que imponga que la medición dure al menos 5 segundos. Para permitir la estabilización de los parámetros de conexión TCP se deberán descartar los primeros bytes de transmisión, correspondientes a la denominada "rampa de subida". Es decir, el tiempo se podrá comenzar a medir desde el instante en que se hayan transmitido los bytes correspondientes a la rampa de subida, denominado t_inicio. Para estimar el fin de la rampa de subida, se debe calcular de forma dinámica la suavización de la curva de velocidad instantánea (utilizando un algoritmo de media móvil), y analizar en qué momento las variaciones en esta curva dejan de ser significativas. Para esto, se debe calcular la estabilización de la velocidad midiendo el gradiente de la curva (valores específicos deben ser calculados posteriormente según experiencia del OTI).
Cada medición de velocidad deberá cumplir con los siguientes pasos:
i. Obtención de un ticket: Previo a cada medición de velocidad, la sonda/app deberá obtener un ticket que la autorizará a realizar la medición. Para eso, se dispondrá de un servidor de autentificación central administrado por el OTI que entregue estos tickets.
Cada ticket autoriza a una sonda/app a realizar N mediciones, con N definido por el OTI al momento de la solicitud del ticket. Tanto las sondas/app como servidores instalados en cada ISP deberán ser previamente informados y registrados en el servidor de autenticación.
ii. Conexión a un servidor: Para comenzar la medición, la sonda/app debe establecer una conexión TCP a un servidor HTTP de medición en el puerto 80 y presentar el ticket de autenticación en el encabezado HTTP utilizando el esquema de Bearer Tokens (RFC 6750). Las sondas/app deberán utilizar la dirección IP para conectarse con el servidor de medición, no el nombre DNS si lo tuviese, para evitar pruebas fallidas por problemas de configuración de DNS.
iii. Realización de una medición: Para la velocidad de bajada, la sonda/app deberá enviar un HTTP Request con el método GET y la dirección Request-URI: /data/[rand], donde [rand] es un texto alfanumérico aleatorio de 16 caracteres usando los caracteres [a-z] en minúsculas y [0-9], ayudando a prevenir el uso de contenido en cache. Además de presentar los encabezados de autentificación la sonda/app deberá incluir el encabezado: Cache-Control: no-cache, private.
El HTTP Response enviado por el servidor deberá especificar el encabezado (Connection: close). Una vez enviados los encabezados del HTTP Response, el servidor deberá enviar datos en formato binario (es decir, sin ninguna codificación), incompresibles y aleatorios por un mínimo de 5[s], contados una vez transcurrido el periodo de estabilización (rampa de subida). Pasados los 5[s] tanto el servidor como la sonda/app podrán cerrar la conexión a su voluntad, y se registrarán los datos transferidos a partir de t inicio.
Para la velocidad de subida, la sonda/app deberá enviar un HTTP Request con el método POST en la dirección Request-URI: /data. Además de presentar los encabezados de autentificación la sonda/app deberá incluir los encabezado: Cache-Control: no-cache, private y Content-Type: application/octet-stream. Una vez enviados los encabezados del HTTP Request, la sonda/app debe escribir datos en formato binario (es decir, sin ninguna codificación), incompresibles y aleatorios por al menos 5[s] una vez transcurrido el tiempo de estabilización (rampa de subida). Pasados los 5[s] tanto el servidor como la sonda/app podrán cerrar la conexión a su voluntad, y se registrarán los datos transferidos a partir de tinicio.
Adicionalmente, se deberá considerar que:
. El tiempo en que empieza la medición se conoce como tinicio y el tiempo en que se termina la medición como t_fin. Si una medición durará más de 60[s] se deberá cerrar la conexión y registrar el tiempo de fin tal que: t_fin - t_inicio > 60[s].
. Cada ticket emitido devengará obligatoriamente N muestras de medición, independiente de los resultados obtenidos, con N el valor entregado previamente junto al ticket.
. La sonda/app podrá establecer, si lo desea, múltiples conexiones, secuenciales o paralelas, para realizar la medición, e incluso reintentar en caso de algún error mientras no se alcance la duración máxima de la prueba.
. Las muestras deberán ser independientes. Es decir, el hecho de que una muestra entregue un valor alto o bajo, o que la medición sea fallida, no deberá influir en el instante de tiempo que se efectúe la siguiente medición.
5.1.1.1 Medición fallida
Se interpretará que una medición de velocidad de transferencia es fallida cuando no logra transferir al menos el doble del ancho de banda nominal (ABN) en 60 segundos o menos contados desde la obtención del ticket.
5.1.1.2 Medición inválida
Se interpretará que una medición de velocidad de transferencia es inválida cuando los datos ambientales indiquen que la medición no es representativa debido a factores externos que impactan fuertemente en el resultado de la medición. Las variables ambientales y valores precisos que permitan concluir que una medición es inválida serán determinados y actualizados por la Subsecretaría.
5.1.2. Cálculo del Indicador para Sondas
Cada medición de velocidad está caracterizada por el tipo (subida o bajada), la clase (ver 2.3), el alcance nacional Tipo a), Tipo b) o internacional y la fecha (timestamp) de medición.
Para cada medición se calcula la velocidad de transmisión como cociente entre los datos transmitidos y el tiempo de transferencia. El tiempo de transferencia se define como el tiempo transcurrido entre el instante en que empieza la transferencia de datos y en el que finaliza la medición.
Para cada día durante el periodo de medición, se calcula el promedio y desviación estándar de todas las velocidades medidas (descartando las fallidas e inválidas) del mismo tipo, clase, alcance y horario (alto o bajo según la fecha [timestamp] de medición).
Se define el indicador de velocidad de transmisión para un tipo, clase, alcance y horario (bajo o alto) como el promedio y desviación estándar de todos los promedios diarios de las velocidades medidas en el periodo de medición de ese tipo, clase, alcance y fecha en el horario. La desviación estándar para el indicador se calcula como la raíz cuadrada de la suma de los cuadrados de la desviación estándar calculados para cada día del periodo de medición.
Adicionalmente, se deberán indicar los percentiles 5% y 95% para las velocidades, los que se deberán calcular considerando todas las velocidades promedio de cada día.
La velocidad de transmisión percentil 5% corresponde a la velocidad mínima que supere al 5% de todas las velocidades,
Similarmente, la velocidad de transmisión percentil 95% corresponde a la velocidad mínima que supere al 95% de todas las velocidades.
5.1.3. Cálculo del Indicador para App
En el caso de la App, se calcularán indicadores de igual forma que en el caso de las sondas, es decir, por tipo, clase, alcance y horario.
Adicionalmente, se calcularán indicadores para cada usuario, es decir, agrupando por tipo, clase, alcance, horario y usuario.
5.1.4. Confiabilidad Estadística
Se calculará el error estadístico de las mediciones considerando un 95% confiabilidad. Para cada tipo, clase, alcance y horario (bajo o alto), el error estadístico se calcula según la fórmula:
Donde:
A es el valor de que se corresponde con un valor en ordenada de 0,95 de una función de distribución de probabilidad acumulada (CDF) de una distribución t-student definida a partir de las estimaciones de media y varianza anteriores y del número total de sondas que constituyen el sistema de medidas para el servicio (n - 1 grados de libertad).
n, es el número de días o tramo horario, según corresponda, del periodo de medición de ese tipo, clase, alcance y horario.
S, es la desviación estándar de todos los promedios diarios o tramos de las velocidades medidas en el periodo de medición de ese tipo, clase, alcance y horario.
ee, es el error estadístico.
5.1.4.1 Confiabilidad mediciones APP
En el caso de las mediciones usando App, se podrá calcular tanto la confiabilidad estadística para el conjunto de las mediciones de la App, como la confiabilidad estadística por cada usuario en particular.
5.1.5. Proporción transmisiones de datos fallidas
Para cada tipo, clase, alcance y horario (bajo o alto), se deberá calcular la proporción de transmisiones de datos fallidas como el cociente entre la cantidad de mediciones de velocidad fallidas y el total de mediciones de velocidad del mismo tipo, clase, alcance y horario (alto o bajo según la fecha [timestamp] de medición).
5.2 Retardo (Latencia) y Jitter
El retardo desde A hacia B es el tiempo necesario para enviar un paquete de A a B, y se mide como la mitad del tiempo necesario para enviar y recibir un paquete UDP entre A y B. Cabe destacar que este tiempo incluye el tiempo de transporte de los paquetes involucrados por la red así como el tiempo de procesamiento de los mismos en los equipos A y B.
Jitter se define como la variabilidad temporal del retardo.
En el caso de este protocolo, el retardo se mide desde una sonda/app hacia un listado de servidores con alcance nacional o internacional.
5.2.1. Forma de medición
Una medición de retardo se realiza enviando un tren de al menos 5 paquetes UDP a, por lo menos, un servidor con alcance nacional o internacional, contabilizando el tiempo que toma recibir las respuestas desde el servidor Eco para cada paquete UDP enviado. Los paquetes UDP enviados deberán tener un tamaño total (incluyendo encabezados IP y UDP) de 576 bytes, tanto para IPv4 como IPv6, lo cual representa el mayor tamaño que continúa asegurando el envío de paquetes sin fragmentar. Por cada paquete UDP enviado por una sonda/app, se deberá esperar al menos 1 segundo para enviar otro paquete del mismo tipo al mismo servidor. La diferencia de tiempo entre el envío de un paquete y la recepción de su respuesta se conoce como RTT.
5.2.1.1 Paquete perdido
Se considerará un paquete perdido cuando la respuesta UDP no retorne o demore más de 5 segundos.
5.2.1.2 Medición fallida
Se considerará una medición fallida cuando todos los paquetes del tren son considerados perdidos.
5.2.1.3 Medición inválida
Se interpretará que una medición de retardo es inválida cuando los datos ambientales indiquen que la medición no es representativa debido a factores externos que impactan fuertemente en el resultado de la medición. Las variables ambientales y valores precisos que permitan concluir que una medición es inválida serán determinados y actualizados por la Subsecretaría.
Se define el retardo como el promedio del RTT de cada paquete no perdido del tren dividido por 2.
Se define el Jitter como la desviación estándar del cálculo del promedio del retardo.
Se define la tasa de paquetes perdidos como el cociente entre el número de paquetes perdidos del tren y el total de paquetes del tren.
5.2.2 Cálculo del Indicador para Sondas
Cada medición de retardo está caracterizada por el alcance (nacional tipo a, nacional tipo b o internacional) y la fecha (timestamp) de medición.
Para cada día durante el periodo de medición, se calcula el promedio y desviación estándar de todos los retardos (descartando los fallidos e inválidos), del jitter y de la tasa de paquetes perdidos del mismo alcance y segmento horario (alto o bajo según la fecha [timestamp] de medición).
Se define el indicador de retardo, jitter y tasa de paquetes perdidos para un alcance y segmento horario (bajo o alto) como el promedio y desviación estándar de todos los promedios diarios de retardo, jitter y tasa de paquetes perdidos en el periodo de medición de ese alcance y fecha en el horario.
5.2.3 Confiabilidad estadística
Se calculará el error estadístico de las mediciones considerando un 95% confiabilidad. Para cada alcance y horario (bajo o alto), el error estadístico se calcula para cada indicador (retardo, jitter y tasa de paquetes perdidos) según la fórmula:
Donde:
A es el valor de que se corresponde con un valor en ordenada de 0,95 de una función de distribución de probabilidad acumulada (CDF) de una distribución t-student definida a partir de las estimaciones de media y varianza anteriores y del número total de sondas que constituyen el sistema de medidas para el servicio (n - 1 grados de libertad).
n es el número de días o tramo horario, según corresponda, del periodo de medición de ese alcance y horario.
S es la desviación estándar de todos los promedios diarios o tramos medidos de ese alcance y horario.
ee, error estadístico.
5.2.3.1 Confiabilidad mediciones APP
En el caso de las mediciones usando App, se podrá calcular tanto la confiabilidad estadística para el conjunto de las mediciones de la App, como la confiabilidad estadística por cada usuario en particular.
5.3. Disponibilidad de Acceso Web
La disponibilidad de acceso web se define como el rendimiento que presenta una sonda/app al acceder a una serie de sitios web simulando una navegación normal por parte de los usuarios.
5.3.1 Forma de Medición
Una medición de disponibilidad de sitios web se realiza descargando el contenido de una lista de sitios recomendados por el OTI y aprobados por la Subsecretaría. Por cada sitio web, la sonda/app debe realizar la descarga de su contenido sin considerar ningún tipo de caché y debe registrar el tiempo de descarga, el tamaño de descarga y el código de la respuesta obtenida (200, 404, etc.). Adicionalmente, se debe guardar el hash correspondiente al contenido descargado. Si un sitio web toma más de 5 segundos en cargar, esta prueba se debe marcar como fallida, es decir, el sitio no logró cargarse (valor modificable según posterior experiencia).
Dada la lista de sitios a probar, la disponibilidad de acceso web se calcula como el cociente entre el número de sitios correctamente cargados (descontando las pruebas de sitios fallidas) y el total de sitios de prueba.
5.3.1.1 Medición inválida
Se interpretará que una medición de disponibilidad de acceso web es inválida cuando los datos ambientales indiquen que la medición no es representativa debido a factores externos que impactan fuertemente en el resultado de la medición. Las variables ambientales y valores precisos que permitan concluir que una medición es inválida serán recomendados por el OTI y aprobados por la Subsecretaría.
5.3.2 Cálculo del Indicador para Sondas
Cada medición de disponibilidad de acceso web está caracterizada por la fecha (timestamp) de medición.
Para cada día durante el periodo de medición, se calcula el promedio y desviación estándar de todos las mediciones de disponibilidad de acceso web (descartando las inválidas) del mismo horario (alto o bajo según la fecha (timestamp) de medición).
Se define el indicador de disponibilidad de acceso web para un horario (bajo o alto) como el promedio y desviación estándar de todos los promedios diarios de disponibilidad de acceso web en el periodo de medición de esa fecha en el horario.
5.3.3. Confiabilidad estadística
Se calculará el error estadístico de las mediciones considerando un 95% confiabilidad. Para cada horario (bajo o alto), el error estadístico para la disponibilidad de acceso web se calcula según la fórmula:
Donde:
A es el valor de que se corresponde con un valor en ordenada de 0,95 de una función de distribución de probabilidad acumulada (CDF) de una distribución t-student definida a partir de las estimaciones de media y varianza anteriores y del número total de sondas que constituyen el sistema de medidas para el servicio (n - 1 grados de libertad).
n, es el número de días o tramo horario, según corresponda, del periodo de medición de ese horario.
S, es la desviación estándar de todos los promedios diarios o tramos medidos de ese horario.
ee, error estadístico.
5.3.3.1 Confiabilidad mediciones APP
En el caso de las mediciones usando App, se podrá calcular tanto la confiabilidad estadística para el conjunto de las mediciones de la App, como la confiabilidad estadística por cada usuario en particular.
