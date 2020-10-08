Artículo segundo transitorio.- De los datos mínimos a inyectar. Para el correcto funcionamiento del BUD, deberán ser inyectados por cada una de las instituciones participantes, a partir de la fecha de la publicación del presente Reglamento en el Diario Oficial, los datos que a continuación se señalan:
A) PODER JUDICIAL.
Datos Causa
A/01 RUC: RUC del caso.
A/02 NUMERO_IDENTIFICACION: RUN
Datos de Alertas de la Causa
A/03 Alerta: Alertas asociadas a la persona consultada, éstas pueden ser:
. (1) Orden de aprehensión.
. (2) Medida cautelar.
. (3) Situación de libertad.
Datos de los RIT de la Causa
A/04 RIT: Rol interno de tribunal con el que es manejada la causa.
A/05 Tribunal: Glosa del tribunal que ingresó la causa.
A/06 Código Ciudad: Código relacional al tribunal.
A/07 Glosa Ciudad: Nombre de la ciudad del tribunal.
A/08 Fecha Inicio: Fecha en que inició la causa en el PJUD.
A/09 Fecha Término: Fecha de finalización de la causa.
A/10 Estado Causa: Estado de la causa en el PJUD.
Datos de las Penas del RIT de la Causa
A/11 Número de año: Número de años al que fue condenado, puede no ir en caso de no estar representada la pena en años.
A/12 Número de días: Número de días al que fue condenado, puede no ir en caso de no estar representada la pena en días.
A/13 Tipo Pena: Glosa con el tipo de pena.
A/14 Fecha Sentencia: Fecha en que fue dictada la sentencia.
A/15 Estado Pena: Estado en el que se encuentra la pena.
A/16 Tipo de moneda: En caso de que la pena haya sido multa se debe decir cuál fue la moneda.
A/17 Monto: El monto de la pena en el caso de que haya sido sentenciado con multa.
A/18 Unificada: Se debe especificar si el registro que se envía corresponde a la unificación de más de una pena.
Detalle de las Resoluciones del RIT de la Causa
A/19 Trámite: Nombre del trámite.
A/20 Tipo Trámite: Nombre del tipo de trámite.
A/21 Inicio Trámite: Fecha de inicio del trámite.
A/22 Término Trámite: Fecha en que terminó el trámite.
A/23 Medida Cautelar: Dato que indica si el trámite terminó en medida cautelar.
A/24 Tipo Medida: Tipo de medida aplicada.
A/25 Glosa Medida: Nombre de la medida aplicada.
A/026 Documento Resolución
A/027 Tipo Documento
A/28 Flag Firma Digital
Datos de las Órdenes de Detención del RIT de la Causa
A/29 Fecha Orden: Fecha en la que se dictó la orden.
A/30 Tipo de Orden: Tipo de orden.
A/31 Vigente: Datos para establecer si la orden se encuentra activa o no.
A/32 PDF Orden: Archivo en formato PDF asociado a la orden dictada.
B) MINISTERIO PÚBLICO
Identificación de la Denuncia
B/01 NUMERO_EVENTO: Número Evento (RUC).
B/02 ID_TIPO_EVENTO: Tipo Evento (parte/denuncia).
B/03 FECHA_HORA_REGISTRO: Fecha del Registro del evento.
Datos del Hecho relativo a la Denuncia
B/04 NUMERO_EVENTO: Número del Evento.
B/05 FECHA_HORA_HECHO: Fecha y Hora del Hecho.
B/06 RELATO_CIRCUNSTANCIA: Relato y circunstancia.
B/07 ID_TIPO_LUGAR: Tipo de Lugar donde ocurre el hecho.
B/08 CALLE: Calle donde ocurre el hecho.
B/09 NUM_NUMERO_DIR: Número donde ocurre el hecho.
B/10 DEPTO: Departamento u oficina donde ocurre el hecho.
B/11 ID_COMUNA: Código de comuna.
B/12 ID_UNIDAD_INFORMANTE: Código de Unidad Informante.
B/13 ID_DELITO: Código del delito.
Datos de Participantes de la Denuncia
B/14 NUMERO_EVENTO: Número Evento.
B/15 ID_ROL: Rol. (Corresponde al ID del Tipo de Sujeto: Víctima, Imputado, etc.)
B/16 NUMERO_IDENTIFICACION: RUN.
B/17 NOMBRES: Nombres.
B/18 APELLIDO_PATERNO: Apellido Paterno.
B/19 APELLIDO_MATERNO: Apellido Materno.
B/20 SEXO: Sexo.
B4/21 FECHA_NACIMIENTO: Fecha de nacimiento.
B/22 ID_PAIS_PROCEDENCIA: Nacionalidad.
B/23 ID_ESTADO_CIVIL: Estado Civil.
B/24 ID_ACTIVIDAD: Actividad.
B/25 CALLE: Calle.
B/26 NUMERO_DIR: Número.
B/27 DEPTO: Departamento Oficina.
B/28 ID_COMUNA: Código de Comuna.
Datos de Especies relacionadas a la Denuncia
B/29 NUMERO_EVENTO: Número Evento.
B/30 ID_TIPO_ESPECIE: Tipo Especie.
B/31 IDENTIFICADOR_UNICO: Identificador único de especie (RUE).
B/32 VALOR: Valor.
Identificación del Caso
B/33 RUC: Rol único Caso.
B/34 NUMERO_EVENTO: Número Evento.
B/35 FECHA_REGISTRO: Fecha de registro.
B/36 ID_FISCALIA: Código Fiscalía.
B/37 CRR_RUC_AGRUPACION: RUC Padre.
B/38 ID_ESTADO_CASO: Estado caso.
B/39 FECHA_ESTADO_CASO: Fecha de cambio del estado.
B/40 CRR_JUDICIALIZADO: Este dato es utilizado para diferenciar los casos que han sido judicializados de los que no.
Datos de los Participantes del Caso
B/41 RUC: Rol único caso.
B/42 ID_ROL: Rol. (Corresponde al ID del Tipo de Sujeto: Víctima, Imputado, etc.)
B/43 NUMERO_IDENTIFICACION: RUN.
B/44 NOMBRES: Nombres.
B/45 APELLIDO_PATERNO: Apellido Paterno.
B/46 APELLIDO_MATERNO: Apellido Materno.
B/47 SEXO: Sexo.
B/48 FECHA_NACIMIENTO: Fecha de nacimiento.
B/49 ID_PAIS_PROCEDENCIA: Nacionalidad.
B/50 ID_ESTADO_CIVIL: Estado civil.
B/51 ID_ACTIVIDAD: Actividad.
B/52 CALLE: Calle.
B/53 NUMERO_DIR: Número.
B/54 DEPTO: Departamento u Oficina.
B/55 ID_COMUNA: Código de Comuna.
Datos de relación entre el Caso y el Participante
B/56 ID_DELITO_FISCALIA: Código del delito.
B/57 Motivo Suspensión: Código de motivo suspensión de caso.
C) CARABINEROS DE CHILE
Identificación del Evento Policial
C/01 NUMERO_EVENTO: Número Evento.
C/02 ID_TIPO_EVENTO: Tipo Evento (denuncia/Detención).
C/03 FECHA_HORA_REGISTRO: Fecha del Registro del evento.
Datos del Hecho relativo al Evento Policial
C/04 NUMERO_EVENTO: Número del Evento.
C/05 FECHA_HORA_HECHO: Fecha y Hora del Hecho.
C/06 RELATO_CIRCUNSTANCIA: Relato y circunstancia.
C/07 ID_TIPO_LUGAR: Tipo de Lugar donde ocurre el hecho.
C/08 CALLE: Calle donde ocurre el hecho.
C/09 NUM_NUMERO_DIR: Número donde ocurre el hecho.
C/10 DEPTO: Departamento u oficina donde ocurre el hecho.
C/11 LATITUD: Latitud.
C/12 LONGITUD: Longitud.
C/13 CUADRANTE: Cuadrante.
C/14 ID_COMUNA: Código de comuna.
C/15 REFERENCIA: referencia.
C/16 ID_UNIDAD_INFORMANTE: Código de Unidad Informante.
C/17 ID_DELITO: Código del delito.
Datos de los Participantes del Evento Policial
C/18 NUMERO_EVENTO: Número Evento.
C/19 ID_ROL: Rol.
C/20 NUMERO_IDENTIFICACION: RUN.
C/21 NOMBRES: Nombres.
C/22 APELLIDO_PATERNO: Apellido Paterno.
C/23 APELLIDO_MATERNO: Apellido Materno.
C/24 SEXO: Sexo.
C/25 FECHA_ NACIMIENTO: Fecha de nacimiento.
C/26 ID_PAIS_PROCEDENCIA: Nacionalidad.
C/27 ID_ESTADO_CIVIL: Estado Civil.
C/28 ID_ACTIVIDAD: Actividad.
C/29 CALLE: Calle.
C/30 NUMERO_DIR: Número.
C/31 DEPTO: Departamento Oficina.
C/32 ID_COMUNA: Código de Comuna.
C/33 ID_ESCOLARIDAD: Escolaridad.
Datos de las Especies relacionadas al Evento Policial
C/34 NUMERO_EVENTO: Número Evento.
C/35 ID_TIPO_ESPECIE: Tipo Especie.
C/36 IDENTIFICADOR_UNICO: Identificador único de especie.
C/37 ATRIBUTO: Atributo.
C/38 VALOR: Valor.
D) POLICÍA DE INVESTIGACIONES
Información Administrativa del Evento
D/01 NUMERO_EVENTO: Número Evento.
D/02 ID_TIPO_EVENTO: Tipo Evento (denuncia/detención).
D/03 FECHA_HORA_REGISTRO: Fecha del Registro del evento.
Información de la Persona Participante en el proceso penal
D/04 NUMERO_EVENTO: Número Evento.
D/05 ID_ROL: Rol.
D/06 NUMERO_IDENTIFICACION: RUN.
D/07 NOMBRES: Nombres.
D/08 APELLIDO_PATERNO: Apellido Paterno.
D/09 APELLIDO_MATERNO: Apellido Materno.
D/10 SEXO: Sexo.
D/11 FECHA_NACIMIENTO: Fecha de nacimiento.
D/12 ID_PAIS_PROCEDENCIA: Nacionalidad.
D/13 ID_ESTADO_CIVIL: Estado Civil.
D/14 1D_ACTIVIDAD: Actividad.
D/15 CALLE: Calle.
D/16 NUMERO_DIR: Número.
D/17 DEPTO: Departamento u Oficina.
D/18 ID_COMUNA: Código de Comuna.
D/19 ID_ESCOLARIDAD: Escolaridad
Información del Hecho Ocurrido
D/20 NUMERO_EVENTO: Número del Evento.
D/21 FECHA_HORA_HECHO: Fecha y Hora del Hecho.
D/22 RELATO_CIRCUNSTANCIA: Relato y circunstancia.
D/23 ID_TIPO_LUGAR: Tipo de Lugar donde ocurre el hecho.
D/24 CALLE: Calle donde ocurre el hecho.
D/25 NUM_NUMERO_DIR: Número donde ocurre el hecho.
D/26 DEPTO: Departamento u oficina donde ocurre el hecho.
D/27 LATITUD: Latitud.
D/28 LONGITUD: Longitud.
D/29 ID_COMUNA: Código de comuna.
D/30 REFERENCIA: Referencia.
D/31 ID_UNIDAD_INFORMANTE: Código de Unidad Informante.
D/32 ID_DELITO: Código del delito.
Información de las Especies Asociadas al Evento
D/33 NUMERO_EVENTO: Número Evento.
D/34 ID_TIPO_ESPECIE: Tipo Especie.
D/35 IDENTIFICADOR_UNICO: Identificador único de especie.
D/36 ATRIBUTO: Atributo.
D/37 VALOR: Valor.
Consultas en línea de los últimos movimientos migratorios de personas
Datos migratorios - Persona
D/38 RUN: RUN.
D/39 Nombre: Nombres y Apellidos.
D/40 Sexo: Sexo.
D/41 País: Nacionalidad registrada.
Datos migratorios - Movimientos
D/42 Nro. Movimiento: Número correlativo de los movimientos encontrados.
D/43 Fecha Movimiento: Fecha en la cual fue hecho el movimiento.
D/44 Identificador Medio: Código que idéntica el medio de transporte por el cual se realizó el movimiento.
D/45 Terminal: Terminal por el cual se realizó el movimiento.
D/46 Vía: Vía por la cual se realizó el movimiento.
D/47 Medio: Medio de transporte utilizado para el movimiento.
D/48 País: País de destino u origen del movimiento.
D/49 Tipo Documento: Tipo de documento utilizado para realizar el movimiento.
D/50 País Emisor del Documento: País emisor del documento detallado en el punto anterior.
Datos migratorios - Presunta Desgracia
D/51 RUN: RUN.
D/52 Nombre: Nombres y Apellidos.
D/53 Fecha Nacimiento: Fecha de nacimiento.
D/54 País: Nacionalidad registrada.
D/55 Sexo: Sexo.
D/56 ¿Está en Chile?: Retorna un Sí o No según sea el caso.
E) DEPARTAMENTO DE EXTRANJERÍA Y MIGRACIÓN SUBSECRETARÍA DEL INTERIOR (DIRECCIÓN DE EXTRANJERÍA).
E/01 Fecha de nacimiento.
E/02 Género/sexo.
E/03 Fotografía.
E/04 Nacionalidad.
E/05 Pasaporte o D.N.I Nº.
E/06 RUN Nº.
E/07 Tipo de Visa (Turista, de trabajo, de estudios, otra).
E/08 Permanencia (temporaria o definitiva).
E/09 Estado Civil.
E/10 País de procedencia.
E/11 Lugares o controles por donde ingresó a Chile.
E/12 Fecha de ingreso a Chile.
E/13 Cantidad y fechas de ingresos anteriores.
E/14 Motivo de las visitas o ingresos a Chile.
E/15 Domicilios registrados.
E/16 Profesión.
E/17 Empleo o actividad que desarrolla en Chile.
E/18 Bienes inmuebles en Chile.
E/19 Vehículos en Chile.
E/20 Lugares o controles por donde salió de Chile.
E/21 Fechas de salida de Chile.
E/22 Motivos de las salidas de Chile.
E/23 Antecedentes policiales o penales.
F) MINISTERIO DE JUSTICIA Y DERECHOS HUMANOS.
Beneficiados con Rebaja de Condena
F/01 IDENTIFICADOR BENEFICIO: Identificador del beneficio.
F/02 RIT: Rol interno tribunal. RUC/ROL de la causa.
F/03 RUN: RUN del solicitante.
F/04 FORMA DE CUMPLIMIENTO: Tipo de condena que actualmente se aplica al solicitante (privado de libertad, reclusión nocturna, libertad condicional).
F/05 FECHA BENEFICIO: Fecha del decreto que concede la reducción de condena.
Indultados
F/06 IDENTIFICADOR INDULTO: Identificador del INDULTO.
F/07 RIT: Rol interno tribunal.
F/08 RUN: RUN del indultado.
F/09 TIPO_CONDENA: Tipo de la condena que actualmente se aplica al indultado (privativa de libertad, sujeta a control de Gendarmería de Chile, suspensión de licencia de conducir, pago de multa, otra).
F/10 MODALIDAD_INDULTO: Tipo de indulto que fue otorgado al beneficiario, esta puede ser Remisión, Reducción o Conmutación.
F/11 DELITO_COMETIDO: Delito por el cual se otorga el beneficio (delito asociado a la pena).
F/12 CONDENA: Condena que se encontraba cumpliendo el indultado.
F/13 FECHA_DECRETO_INDULTO: Fecha del decreto.
F/14 RAZON_CONCESION: Motivo por el cual se otorga el beneficio.
G) SERVICIO DE REGISTRO CIVIL E IDENTIFICACIÓN.
Datos de Antecedentes Personales
G/01 RUN: RUN.
G/02 NOMBRES: Nombres.
G/03 APELLIDO_PATERNO: Apellido Paterno.
G/04 APELLIDO_MATERNO: Apellido Materno.
G/05 ID_ESTADO_CIVIL: Estado Civil.
G/06 ID_SEXO: Código del sexo.
G/07 FECHA_NACIMIENTO: Fecha de nacimiento.
G/08 ID_NACIONALIDAD: Nacionalidad.
Datos de Direcciones
G/09 RUN: RUN.
G/10 DIRECCION: Dirección asociada a la persona.
G/11 ID_REGION: Región de la dirección.
G/12 ID_COMUNA: Comuna de la dirección.
G/13 ID_PROVINCIA: Provincia de la dirección.
Datos de Fotografía
G/14 RUN: RUN.
G/15 BIN_FOTO: Fotografía en formato texto.
G/16 FECHA_REGISTRO: Fecha de registro.
Datos para eliminación de antecedentes penales
G/17 RUN: RUN.
G/18 AÑO: Año de Ingreso.
G/19 RIT: RIT.
G/20 ID_TRIBUNAL: Código del tribunal.
G/21 MOTIVO: Motivo de la eliminación.
G/22 FECHA_ELIMINACION: Fecha de eliminación.
Sentencias Asociadas a una Persona en una Causa
G/23 RUN: RUN.
G/24 ID_TRIBUNAL: Código del tribunal.
G/25 AÑO: Año de Ingreso.
G/26 RIT: RIT.
G/27 TIPO_DELITO: Tipo de delito.
G/28 DELITO: Glosa de delito de fiscalía.
G/29 CONDENA: Condena.
G/30 AÑOS: Años registrados en la sentencia
G/31 MESES: Meses registrados en la sentencia
G/32 DÍAS: Días registrados en la sentencia
G/33 FECHA_CUMPLIMIENTO: Fecha de cumplimiento.
H) SERVICIO NACIONAL DE MENORES.
Datos a inyectar Medio Cerrado (Internación Provisoria, Internación régimen cerrado, centro Semi-cerrado):
Datos de Ingreso
H/01 RIT: Rol Interno Tribunal.
H/02 RUC: RUC- identificador del caso.
H/03 RUN: RUN de la persona infractora.
H/04 NOMBRES: Nombre.
H/05 APELLIDO_PATERNO: Apellido paterno.
H/06 APELLIDO_MATERNO: Apellido materno.
H/07 ID_UNIDAD_PENAL: Unidad penal del ingreso.
H/08 FECHA_INGRESO: Fecha del ingreso.
H/09 ID_MOVIMIENTO: Tipo de ingreso, diferenciando movimientos.
H/10 CODIGO_TRIBUNAL: Código de tribunal.
H/11 Código Modelo Intervención: Información auditoría interna.
H/12 Código Niño: Información auditoría interna.
H/13 Auditoría: Información auditoría interna.
Datos de Egreso
H/14 RIT: Rol Interno Tribunal.
H/15 RUC: RUC- identificador del caso.
2H/16 RUN: RUN de la persona infractora.
H/17 ID_MOVIMIENTO: Tipo de egreso, diferenciando movimientos.
H/18 ID_UNIDAD_PENAL: Unidad penal del ingreso.
H/19 FECHA_EGRESO: Fecha del egreso.
H/20 CODIGO_TRIBUNAL: Código de tribunal.
H/21 Código Niño: Información auditoría interna.
H/22 Auditoría: Información auditoría interna.
Información Referente a los Programas de Intervención:
H/23 RIT: Rol interno tribunal.
H/24 RUC: RUC del caso.
H/25 RUN: RUN del infractor.
H/26 ID_PROGRAMA: Código del programa.
H/27 FECHA_INICIO_PROGRAMA: Fecha de inicio del programa.
H/28 FECHA_FIN_PROGRAMA: Fecha de término del programa.
H/29 CODIGO_TRIBUNAL: Código de tribunal.
H/30 Código Niño: Información auditoría interna.
H/31 Auditoría: Información auditoría interna.
I) GENDARMERÍA DE CHILE
Datos a inyectar Medio cerrado
Datos de Ingreso
I/01 RIT: Rol Interno Tribunal.
I/02 RUC: RUC- identificador del caso.
I/03 RUN: RUN de la persona.
I/04 NOMBRES: Nombre.
I/05 APELLIDOS: Apellidos paterno y materno.
I/06 ID_UNIDAD_PENAL: Unidad penal del ingreso.
I/07 FECHA_INGRESO: Fecha del ingreso.
I/08 ESTADO: Estado del Registro. I: Ingresado, E: Eliminado.
I/09 CODIGO_TRIBUNAL: Código de tribunal.
Datos de Egreso
I/10 RIT: Rol Interno Tribunal.
I/11 RUC: RUC- identificador del caso.
I/12 RUN: RUN de la persona.
I/13 ESTADO: Estado del Registro. I: Ingresado, E: Eliminado.
I/14 ID_UNIDAD_PENAL: Unidad penal del ingreso.
I/15 FECHA_EGRESO: Fecha del egreso.
I/16 CODIGO_TRIBUNAL: Código de tribunal.
Datos de otorgamiento de Beneficios Intrapenitenciarios
I/17 RUN: RUN del beneficiado.
I/18 FECHA _INICIO_BENEFICIO: Fecha de inicio del beneficio.
I/19 ID_TIPO_BENEFICO: Tipo de beneficio.
I/20 DETALLE_BENEFICIO: Detalle del beneficio.
Datos de revocamiento de Beneficios Intrapenitenciarios
I/21 RUN: RUN del beneficiado.
I/22 ID_TIPO_BENEFICIO: Tipo de beneficio.
I/23 FECHA_INICIO_BENEFICIO: Fecha de inicio del beneficio.
I/24 FECHA_FIN_BENEFICIO: Fecha de término del beneficio.
Datos de Cómputo de condena
I/25 RIT: Rol interno tribunal.
I/26 RUC: RUC del caso.
I/27 RUN: RUN del infractor.
I/28 FECHA_TÉRMINO: Fecha de término de la condena
I/29 DURACIÓN_DÍAS: Duración en días de la condena.
I/30 CODIGO_TRIBUNAL: Código de tribunal.
Datos a inyectar de prisión preventiva:
Datos de Ingreso
I/31 RIT: Rol Interno Tribunal.
I/32 RUC: RUC- identificador del caso.
I/33 RUT: RUT de la persona.
I/34 NOMBRES: Nombre.
I/35 APELLIDO_PATERNO: Apellido paterno.
I/36 APELLIDO_MATERNO: Apellido materno.
I/37 ID_UNIDAD_PENAL: Unidad penal del ingreso.
I/38 FECHA_INGRESO: Fecha del ingreso.
I/39 ESTADO: Estado del Registro. I: Ingresado, E: Eliminado.
I/40 CODIGO_TRIBUNAL: Código de tribunal.
Datos de Egreso
I/41 RIT: Rol Interno Tribunal.
I/42 RUC: RUC- identificador del caso.
I/43 RUT: RUT de la persona.
I/44 ESTADO: Estado del Registro. I: Ingresado, E: Eliminado.
I/45 ID_UNIDAD_PENAL: Unidad penal del ingreso.
I/46 FECHA_EGRESO: Fecha del egreso.
I/47 CODIGO_TRIBUNAL: Código de tribunal.
Datos a inyectar de medio libre (condenados con penas sustitutivas a las penas privativas o restrictivas de libertad):
Datos de Inicio Condena
I/48 RIT: Rol Interno Tribunal.
I/49 RUC: RUC- identificador del caso.
I/50 RUT: RUT de la persona.
I/51 NOMBRES: Nombre.
I/52 APELLIDO_PATERNO: Apellido paterno.
I/53 APELLIDO_MATERNO: Apellido materno.
I/54 ID_UNIDAD_CONTROL: Unidad de control.
I/55 FECHA_INICIO: Fecha de inicio condena.
I/56 ESTADO: Estado del Registro. I: Ingresado, E: Eliminado.
I/57 CODIGO_TRIBUNAL: Código de tribunal.
Datos de Término Condena
I/58 RIT: Rol Interno Tribunal.
I/59 RUC: RUC- identificador del caso.
I/60 RUT: RUT de la persona.
I/61 ID_TERMINO: Tipo de término.
I/62 ID_UNIDAD_CONTROL: Unidad de control.
I/63 FECHA_TERMINO: Fecha de término.
I/64 CODIGO_TRIBUNAL: Código de tribunal.
Datos de Cómputo de condena
I/65 RIT: Rol interno tribunal.
I/66 RUC: RUC del caso.
I/67 RUT: Rut del condenado.
I/68 FECHA_TERMINO: Fecha de término de la condena.
I/69 DURACIÓN_DÍAS: Duración en días de la condena.
I/70 CODIGO_TRIBUNAL: Código de tribunal.
En caso de imposibilidad material para dar cumplimiento a esta obligación por parte de las Instituciones participantes, la Institución de que se trate deberá enviar un informe técnico al Administrador y al Comité, que contenga los obstáculos para cumplir con lo dispuesto y las propuestas de solución respectivas.
