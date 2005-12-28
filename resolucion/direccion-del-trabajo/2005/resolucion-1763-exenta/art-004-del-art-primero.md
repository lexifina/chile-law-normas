Artículo 4º Los instrumentos de registro deberán contar con capacidad para almacenar en memoria a lo menos 5.000 eventos o marcaciones, a objeto de prevenir dificultades en la transmisión de datos. La tarjeta - chip deberá contar con una capacidad de a lo menos 20 eventos diarios por un período de 30 días. Al cumplirse el referido período, se podrán sobrescribir los datos correspondientes al nuevo período de treinta días, de tal suerte de conservar los 30 últimos días de marcaciones en la tarjeta.
Los referidos instrumentos de registro instalados a bordo o en tierra, deberán registrar en la memoria de la tarjeta inteligente los siguientes eventos:
1. Marcación de inicio de jornada de trabajo
2. Marcación de término de jornada de trabajo
3. Marcación de inicio de turno de conducción o trabajo a bordo
4. Marcación de fin de turno de conducción o trabajo a bordo
5. Anormalidades, como se detalla más abajo
Son anormalidades identificadas:
1. En caso de los conductores, inicio de jornada e inicio de conducción sin registrar dichos eventos 2. En caso del personal auxiliar, inicio de jornada sin realizar registro
3. Cualquier evento que al ser registrado en la tarjeta, no lo preceda aquel que lógicamente lo debiera
Cada uno de dichos eventos deberá contener los datos siguientes:
1. Número correlativo del evento
2. Fecha y hora del evento
3. Tipo de evento
4. RUN (con DV) del trabajador
5. Número correlativo de emisión para el trabajador 6. Folio correlativo del emisor
7. Folio correlativo o serie del fabricante de la tarjeta
Si el registro se realiza a bordo, agregar:
8. Patente del vehículo
9. Folio o número de serie del instrumento a bordo
Si el registro se realiza en tierra, agregar:
10. Código o identificación del local o terminal de buses donde se encuentra instalado el instrumento de registro
11. Folio o número de serie del instrumento en tierra
El último dato a ser registrado en cada evento es una cifra de control que representa una operación sobre todos los otros datos del
registro
12. "Checksum" o "Hash" de los datos registrados en el evento
En el evento que una tarjeta no esté validada, el sistema deberá emitir una alarma señalando día, hora y lugar del intento de marcación, emitiendo, además, un código de la operación y un mensaje de error que informará el estado de la tarjeta (asignada, no asignada, extraviada, u otro que se estime pertinente).
Cada marcación o evento que se registre, cualquiera sea la ubicación física del equipo, deberá ser transferida, en línea, a una base de datos central.
