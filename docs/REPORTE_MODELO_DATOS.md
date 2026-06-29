# Reporte y analisis del modelo de datos de Traccar

## Alcance

Este reporte resume el modelo de datos implementado en este proyecto Traccar. La revision se basa en:

- Modelos Java en `src/main/java/org/traccar/model`.
- Mapeos de persistencia por anotacion `@StorageName`.
- Changelogs Liquibase en `schema/changelog-master.xml` y archivos incluidos.
- Script de instalacion `setup/setup.sh`.

El modelo entidad-relacion esta documentado por separado en `docs/MODELO_ENTIDAD_RELACION.md`.

Traccar usa un modelo relacional con tablas prefijadas `tc_`, migraciones Liquibase y un mapeo ligero entre clases Java y tablas mediante la anotacion `@StorageName`.

## Fuente de verdad del esquema

El archivo `schema/changelog-master.xml` es el punto de entrada de Liquibase. Incluye el esquema base `changelog-4.0-clean.xml` y migraciones incrementales hasta `changelog-6.13.0.xml`.

El script `setup/setup.sh` instala archivos bajo `/opt/traccar`, conserva una configuracion previa si existe y registra el servicio systemd. No crea directamente tablas; el esquema se gestiona por Liquibase al arrancar la aplicacion contra la base configurada.

## Patron general de modelado

La jerarquia base de modelos es:

- `BaseModel`: define `id`.
- `ExtendedModel`: agrega `attributes`, un mapa flexible serializado en columna `attributes`.
- `GroupedModel`: agrega `groupId` para entidades agrupables.
- `Message`: agrega `deviceId` y `type`, base para mensajes operativos como posiciones y eventos.

El uso de `attributes` es central: permite extender datos por dispositivo, protocolo o instalacion sin alterar el esquema para cada nuevo atributo. Esto es practico para GPS heterogeneos, aunque reduce validacion relacional y hace mas dificil indexar atributos internos.

## Entidades principales

| Dominio | Modelo Java | Tabla | Proposito |
| --- | --- | --- | --- |
| Usuarios | `User` | `tc_users` | Cuentas, permisos, limites, preferencias, autenticacion y estado. |
| Dispositivos | `Device` | `tc_devices` | Vehiculos/GPS monitoreados, identificador unico, estado, grupo, ultima posicion y acumuladores de movimiento. |
| Posiciones | `Position` | `tc_positions` | Historial GPS: tiempo, coordenadas, velocidad, curso, precision, red y atributos telemetricos. |
| Eventos | `Event` | `tc_events` | Alarmas y eventos derivados: geocerca, ignicion, movimiento, exceso de velocidad, mantenimiento, etc. |
| Grupos | `Group` | `tc_groups` | Jerarquia de grupos para organizar flota y aplicar permisos. |
| Conductores | `Driver` | `tc_drivers` | Conductores identificados por `uniqueId` y atributos. |
| Geocercas | `Geofence` | `tc_geofences` | Areas geograficas con calendario opcional. |
| Notificaciones | `Notification` | `tc_notifications` | Reglas de notificacion, canales y calendarios. |
| Comandos | `Command`, `QueuedCommand` | `tc_commands`, `tc_commands_queue` | Comandos disponibles y cola de comandos por dispositivo. |
| Mantenimientos | `Maintenance` | `tc_maintenances` | Reglas de mantenimiento por kilometraje, horas u otros contadores. |
| Reportes | `Report` | `tc_reports` | Definiciones programables de reportes. |
| Ordenes | `Order` | `tc_orders` | Ordenes o rutas con origen/destino. |
| Servidor | `Server` | `tc_servers` | Configuracion global visible para la aplicacion. |
| Estadisticas | `Statistics` | `tc_statistics` | Metricas de uso, mensajes, solicitudes y protocolos. |
| Auditoria | `Action` | `tc_actions` | Registro de acciones de usuarios sobre objetos. |
| Tokens revocados | `RevokedToken` | `tc_revoked_tokens` | Control de invalidacion de tokens. |
| Keystore | `KeystoreModel` | `tc_keystore` | Claves criptograficas publicas/privadas. |

## Entidades criticas para monitoreo de flota

### `tc_devices`

Representa cada vehiculo o rastreador GPS. Campos relevantes:

- `name`: nombre visible.
- `uniqueid`: identificador unico reportado por el GPS.
- `status`: `online`, `offline` o `unknown`.
- `lastupdate`: ultima comunicacion conocida.
- `positionid`: referencia a la ultima posicion.
- `groupid`: grupo operativo.
- `phone`, `model`, `contact`, `category`: metadatos de equipo/vehiculo.
- `disabled`, `expirationtime`: control operativo.
- Campos de movimiento y exceso de velocidad agregados en migraciones 5.x y 6.x.

Analisis: es la entidad central para flota. La calidad de `uniqueid` es clave porque vincula paquetes de protocolos GPS con el dispositivo correcto. El campo `positionid` acelera la consulta de ultima ubicacion sin recorrer todo el historial.

### `tc_positions`

Guarda el historial de telemetria. Campos base:

- `deviceid`: dispositivo asociado.
- `protocol`: protocolo GPS usado.
- `servertime`, `devicetime`, `fixtime`: tiempos de recepcion, equipo y fix GPS.
- `valid`, `latitude`, `longitude`, `altitude`, `speed`, `course`, `accuracy`.
- `address`: direccion calculada por geocoding.
- `network`: datos de red/celdas/Wi-Fi serializados.
- `attributes`: telemetria extendida.
- `geofenceids`: geocercas relacionadas con la posicion.

Analisis: esta es la tabla de mayor crecimiento. Para produccion debe cuidarse la retencion, particionamiento o motor de series temporales, especialmente si hay muchos vehiculos reportando cada pocos segundos. Ya existe indice `position_deviceid_fixtime`, adecuado para consultas historicas por dispositivo y rango de tiempo.

### `tc_events`

Guarda eventos derivados del procesamiento de posiciones y estado:

- `type`: tipo de evento.
- `eventtime`: tiempo del evento.
- `deviceid`, `positionid`, `geofenceid`, `maintenanceid`.
- `attributes`: detalle flexible del evento.

Tipos relevantes en `Event.java`: conexion/desconexion, movimiento/detencion, exceso de velocidad, entrada/salida de geocerca, alarmas, ignicion, mantenimiento, cambio de conductor y media.

Analisis: es la tabla de negocio para alertas y trazabilidad. Debe indexarse y consultarse principalmente por `deviceid` y tiempo. Hay un indice historico creado sobre dispositivo y tiempo.

## Modelo de permisos y relaciones

Traccar usa tablas puente para relacionar usuarios, grupos y dispositivos con recursos. Ejemplos:

- `tc_user_device`: usuario puede ver/gestionar dispositivo.
- `tc_user_group`: usuario puede acceder a grupo.
- `tc_user_driver`, `tc_user_geofence`, `tc_user_notification`, `tc_user_maintenance`, `tc_user_report`, `tc_user_order`.
- `tc_device_driver`, `tc_device_geofence`, `tc_device_notification`, `tc_device_maintenance`, `tc_device_report`, `tc_device_order`.
- `tc_group_driver`, `tc_group_geofence`, `tc_group_notification`, `tc_group_maintenance`, `tc_group_report`, `tc_group_order`.
- `tc_user_user`: relacion entre usuario administrador/gestor y usuario administrado.
- `tc_device_device`: relacion entre dispositivos vinculados.

Analisis: el modelo favorece permisos muchos-a-muchos y herencia operativa por grupos. Esto es flexible para empresas con flotas, sedes, clientes o areas. La contraparte es que las consultas de permisos son mas complejas y deben mantenerse bien indexadas.

## Seguridad y usuarios

`tc_users` incluye:

- Identidad: `name`, `email`, `login`, `phone`.
- Seguridad: `hashedpassword`, `salt`, `totpkey`, `disabled`, `temporary`.
- Roles y restricciones: `administrator`, `readonly`, `deviceReadonly`, `limitCommands`, `disableReports`.
- Limites: `deviceLimit`, `userLimit`, `expirationtime`.
- Preferencias de mapa: `map`, `latitude`, `longitude`, `zoom`, `coordinateformat`, `poilayer`.

Analisis: soporta multiusuario con administradores, usuarios restringidos, limites por cuenta y 2FA via TOTP. La seguridad final depende tambien de la configuracion de HTTPS, politicas de contrasena y gestion de sesiones.

## Datos flexibles y atributos

Muchas tablas tienen `attributes VARCHAR(4000)` o `VARCHAR(4096)`. Este campo concentra informacion variable:

- Sensores y telemetria especifica por dispositivo.
- Configuraciones extendidas.
- Parametros de reportes, eventos, notificaciones y reglas.

Analisis: es una eleccion natural para una plataforma que soporta muchos protocolos GPS. Permite evolucion rapida sin migraciones constantes. Para analitica avanzada, conviene extraer atributos importantes a columnas, vistas o procesos ETL.

## Indices observados

Indices importantes:

- `tc_positions(deviceid, fixtime)`: consultas historicas de posiciones.
- `tc_events(deviceid, servertime/eventtime)`: consultas de eventos por dispositivo y rango.
- `tc_devices(uniqueid)`: resolucion rapida del GPS entrante.
- `tc_drivers(uniqueid)`: identificacion de conductores.
- `tc_users(email)`, `tc_users(login)`: autenticacion/busqueda.
- `tc_commands_queue(deviceid)`: comandos pendientes por dispositivo.
- `tc_actions(actiontime)`: auditoria por tiempo.

Analisis: cubren los caminos principales de lectura. En flotas grandes podria requerirse particionamiento de `tc_positions` y `tc_events`, indices adicionales por tiempo global o estrategia TimescaleDB/PostgreSQL.

## Evolucion del esquema

El esquema base crea usuarios, dispositivos, posiciones, eventos, grupos y permisos. Migraciones posteriores agregan:

- Ordenes (`tc_orders`) y relaciones.
- Indices para posiciones, eventos, usuarios y dispositivos.
- Estado de dispositivos, expiracion y datos de movimiento.
- Cola de comandos (`tc_commands_queue`).
- Reportes programables (`tc_reports`).
- 2FA (`totpkey`) y usuarios temporales.
- Auditoria (`tc_actions`).
- Tokens revocados (`tc_revoked_tokens`).
- Relacion dispositivo-dispositivo (`tc_device_device`).

Esto muestra un modelo maduro que crecio desde tracking basico hacia operacion empresarial: permisos, auditoria, seguridad, reporteria y automatizacion.

## Observaciones para implementacion en flota

1. `tc_positions` sera la tabla mas grande. Definir retencion, backups, particionamiento y estrategia de reportes antes de produccion.
2. Usar PostgreSQL/TimescaleDB o MySQL/MariaDB para produccion; H2 queda mejor para pruebas o desarrollo.
3. Cuidar `uniqueid` de dispositivos: duplicados o errores rompen la asociacion de telemetria.
4. Normalizar datos criticos que se necesiten para BI: combustible, odometro, ignicion, velocidad OBD, temperatura, conductor.
5. Revisar permisos por grupo para reflejar la estructura real de la organizacion.
6. Activar auditoria y conservar `tc_actions` si hay requerimientos de trazabilidad.
7. Planificar indices adicionales segun consultas frecuentes: por fechas, geocercas, eventos, clientes o grupos.

## Conclusiones

El modelo de datos implementado por Traccar es relacional, extensible y orientado a telemetria GPS de alta variabilidad. Su nucleo operativo esta en `tc_devices`, `tc_positions`, `tc_events`, `tc_users` y las tablas puente de permisos.

La mayor fortaleza es su flexibilidad para multiples protocolos y tipos de dispositivos. El principal reto para una flota real es operacional: crecimiento de historicos, rendimiento de reportes, calidad de identificadores GPS, gobernanza de atributos flexibles y configuracion segura de base de datos.
