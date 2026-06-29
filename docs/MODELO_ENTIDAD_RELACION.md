# Modelo entidad-relacion de Traccar

Este documento presenta el modelo entidad-relacion implementado por Traccar para monitoreo de flota vehicular. El diagrama esta expresado en Mermaid, por lo que puede renderizarse en visores Markdown compatibles.

## Diagrama ER principal

```mermaid
erDiagram
    TC_USERS {
        INT id PK
        VARCHAR name
        VARCHAR email
        VARCHAR login
        VARCHAR phone
        VARCHAR hashedpassword
        VARCHAR salt
        BOOLEAN administrator
        BOOLEAN readonly
        BOOLEAN disabled
        TIMESTAMP expirationtime
        INT devicelimit
        INT userlimit
        VARCHAR totpkey
        VARCHAR attributes
    }

    TC_GROUPS {
        INT id PK
        VARCHAR name
        INT groupid FK
        VARCHAR attributes
    }

    TC_DEVICES {
        INT id PK
        VARCHAR name
        VARCHAR uniqueid
        VARCHAR status
        TIMESTAMP lastupdate
        INT positionid FK
        INT groupid FK
        VARCHAR phone
        VARCHAR model
        VARCHAR contact
        VARCHAR category
        BOOLEAN disabled
        TIMESTAMP expirationtime
        BOOLEAN motionstate
        TIMESTAMP motiontime
        DOUBLE motiondistance
        BOOLEAN overspeedstate
        TIMESTAMP overspeedtime
        VARCHAR attributes
    }

    TC_POSITIONS {
        INT id PK
        VARCHAR protocol
        INT deviceid FK
        TIMESTAMP servertime
        TIMESTAMP devicetime
        TIMESTAMP fixtime
        BOOLEAN valid
        DOUBLE latitude
        DOUBLE longitude
        FLOAT altitude
        FLOAT speed
        FLOAT course
        DOUBLE accuracy
        VARCHAR address
        VARCHAR geofenceids
        VARCHAR network
        VARCHAR attributes
    }

    TC_EVENTS {
        INT id PK
        VARCHAR type
        TIMESTAMP eventtime
        INT deviceid FK
        INT positionid FK
        INT geofenceid FK
        INT maintenanceid FK
        VARCHAR attributes
    }

    TC_DRIVERS {
        INT id PK
        VARCHAR name
        VARCHAR uniqueid
        VARCHAR attributes
    }

    TC_GEOFENCES {
        INT id PK
        VARCHAR name
        VARCHAR description
        VARCHAR area
        INT calendarid FK
        VARCHAR attributes
    }

    TC_CALENDARS {
        INT id PK
        VARCHAR name
        MEDIUMBLOB data
        VARCHAR attributes
    }

    TC_NOTIFICATIONS {
        INT id PK
        VARCHAR type
        VARCHAR description
        BOOLEAN always
        INT calendarid FK
        INT commandid FK
        VARCHAR notificators
        VARCHAR attributes
    }

    TC_COMMANDS {
        INT id PK
        VARCHAR description
        VARCHAR type
        BOOLEAN textchannel
        VARCHAR attributes
    }

    TC_COMMANDS_QUEUE {
        INT id PK
        INT deviceid FK
        VARCHAR type
        BOOLEAN textchannel
        VARCHAR attributes
    }

    TC_MAINTENANCES {
        INT id PK
        VARCHAR name
        VARCHAR type
        DOUBLE start
        DOUBLE period
        VARCHAR attributes
    }

    TC_REPORTS {
        INT id PK
        VARCHAR type
        VARCHAR description
        INT calendarid FK
        VARCHAR attributes
    }

    TC_ORDERS {
        INT id PK
        VARCHAR uniqueid
        VARCHAR description
        VARCHAR fromaddress
        VARCHAR toaddress
        VARCHAR attributes
    }

    TC_STATISTICS {
        INT id PK
        TIMESTAMP capturetime
        INT activeusers
        INT activedevices
        INT requests
        INT messagesreceived
        INT messagesstored
        VARCHAR protocols
        VARCHAR attributes
    }

    TC_ACTIONS {
        INT id PK
        TIMESTAMP actiontime
        VARCHAR address
        INT userid FK
        VARCHAR actiontype
        VARCHAR objecttype
        INT objectid
        VARCHAR attributes
    }

    TC_SERVERS {
        INT id PK
        BOOLEAN registration
        DOUBLE latitude
        DOUBLE longitude
        INT zoom
        VARCHAR map
        BOOLEAN readonly
        BOOLEAN forcesettings
        BOOLEAN devicereadonly
        BOOLEAN limitcommands
        BOOLEAN disablereports
        VARCHAR attributes
    }

    TC_USERS ||--o{ TC_USER_DEVICE : grants
    TC_DEVICES ||--o{ TC_USER_DEVICE : assigned_to
    TC_USERS ||--o{ TC_USER_GROUP : grants
    TC_GROUPS ||--o{ TC_USER_GROUP : assigned_to
    TC_USERS ||--o{ TC_USER_USER : manages
    TC_USERS ||--o{ TC_USER_USER : managed_user

    TC_GROUPS ||--o{ TC_GROUPS : parent_group
    TC_GROUPS ||--o{ TC_DEVICES : contains
    TC_DEVICES ||--o{ TC_POSITIONS : reports
    TC_DEVICES ||--o{ TC_EVENTS : generates
    TC_POSITIONS ||--o{ TC_EVENTS : source_position

    TC_CALENDARS ||--o{ TC_GEOFENCES : schedules
    TC_CALENDARS ||--o{ TC_NOTIFICATIONS : schedules
    TC_CALENDARS ||--o{ TC_REPORTS : schedules

    TC_GEOFENCES ||--o{ TC_EVENTS : triggers
    TC_MAINTENANCES ||--o{ TC_EVENTS : triggers
    TC_COMMANDS ||--o{ TC_NOTIFICATIONS : command_action
    TC_DEVICES ||--o{ TC_COMMANDS_QUEUE : pending_commands
    TC_USERS ||--o{ TC_ACTIONS : performs
```

## Tablas puente de permisos y asignacion

```mermaid
erDiagram
    TC_USERS {
        INT id PK
    }
    TC_GROUPS {
        INT id PK
    }
    TC_DEVICES {
        INT id PK
    }
    TC_DRIVERS {
        INT id PK
    }
    TC_GEOFENCES {
        INT id PK
    }
    TC_NOTIFICATIONS {
        INT id PK
    }
    TC_MAINTENANCES {
        INT id PK
    }
    TC_COMMANDS {
        INT id PK
    }
    TC_ATTRIBUTES {
        INT id PK
    }
    TC_REPORTS {
        INT id PK
    }
    TC_ORDERS {
        INT id PK
    }

    TC_USER_DEVICE {
        INT userid FK
        INT deviceid FK
    }
    TC_USER_GROUP {
        INT userid FK
        INT groupid FK
    }
    TC_USER_DRIVER {
        INT userid FK
        INT driverid FK
    }
    TC_USER_GEOFENCE {
        INT userid FK
        INT geofenceid FK
    }
    TC_USER_NOTIFICATION {
        INT userid FK
        INT notificationid FK
    }
    TC_USER_MAINTENANCE {
        INT userid FK
        INT maintenanceid FK
    }
    TC_USER_COMMAND {
        INT userid FK
        INT commandid FK
    }
    TC_USER_ATTRIBUTE {
        INT userid FK
        INT attributeid FK
    }
    TC_USER_REPORT {
        INT userid FK
        INT reportid FK
    }
    TC_USER_ORDER {
        INT userid FK
        INT orderid FK
    }

    TC_DEVICE_DRIVER {
        INT deviceid FK
        INT driverid FK
    }
    TC_DEVICE_GEOFENCE {
        INT deviceid FK
        INT geofenceid FK
    }
    TC_DEVICE_NOTIFICATION {
        INT deviceid FK
        INT notificationid FK
    }
    TC_DEVICE_MAINTENANCE {
        INT deviceid FK
        INT maintenanceid FK
    }
    TC_DEVICE_COMMAND {
        INT deviceid FK
        INT commandid FK
    }
    TC_DEVICE_ATTRIBUTE {
        INT deviceid FK
        INT attributeid FK
    }
    TC_DEVICE_REPORT {
        INT deviceid FK
        INT reportid FK
    }
    TC_DEVICE_ORDER {
        INT deviceid FK
        INT orderid FK
    }
    TC_DEVICE_DEVICE {
        INT deviceid FK
        INT linkeddeviceid FK
    }

    TC_GROUP_DRIVER {
        INT groupid FK
        INT driverid FK
    }
    TC_GROUP_GEOFENCE {
        INT groupid FK
        INT geofenceid FK
    }
    TC_GROUP_NOTIFICATION {
        INT groupid FK
        INT notificationid FK
    }
    TC_GROUP_MAINTENANCE {
        INT groupid FK
        INT maintenanceid FK
    }
    TC_GROUP_COMMAND {
        INT groupid FK
        INT commandid FK
    }
    TC_GROUP_ATTRIBUTE {
        INT groupid FK
        INT attributeid FK
    }
    TC_GROUP_REPORT {
        INT groupid FK
        INT reportid FK
    }
    TC_GROUP_ORDER {
        INT groupid FK
        INT orderid FK
    }

    TC_USERS ||--o{ TC_USER_DEVICE : owns
    TC_DEVICES ||--o{ TC_USER_DEVICE : granted
    TC_USERS ||--o{ TC_USER_GROUP : owns
    TC_GROUPS ||--o{ TC_USER_GROUP : granted
    TC_USERS ||--o{ TC_USER_DRIVER : owns
    TC_DRIVERS ||--o{ TC_USER_DRIVER : granted
    TC_USERS ||--o{ TC_USER_GEOFENCE : owns
    TC_GEOFENCES ||--o{ TC_USER_GEOFENCE : granted
    TC_USERS ||--o{ TC_USER_NOTIFICATION : owns
    TC_NOTIFICATIONS ||--o{ TC_USER_NOTIFICATION : granted
    TC_USERS ||--o{ TC_USER_MAINTENANCE : owns
    TC_MAINTENANCES ||--o{ TC_USER_MAINTENANCE : granted
    TC_USERS ||--o{ TC_USER_COMMAND : owns
    TC_COMMANDS ||--o{ TC_USER_COMMAND : granted
    TC_USERS ||--o{ TC_USER_ATTRIBUTE : owns
    TC_ATTRIBUTES ||--o{ TC_USER_ATTRIBUTE : granted
    TC_USERS ||--o{ TC_USER_REPORT : owns
    TC_REPORTS ||--o{ TC_USER_REPORT : granted
    TC_USERS ||--o{ TC_USER_ORDER : owns
    TC_ORDERS ||--o{ TC_USER_ORDER : granted

    TC_DEVICES ||--o{ TC_DEVICE_DRIVER : has
    TC_DRIVERS ||--o{ TC_DEVICE_DRIVER : assigned
    TC_DEVICES ||--o{ TC_DEVICE_GEOFENCE : has
    TC_GEOFENCES ||--o{ TC_DEVICE_GEOFENCE : assigned
    TC_DEVICES ||--o{ TC_DEVICE_NOTIFICATION : has
    TC_NOTIFICATIONS ||--o{ TC_DEVICE_NOTIFICATION : assigned
    TC_DEVICES ||--o{ TC_DEVICE_MAINTENANCE : has
    TC_MAINTENANCES ||--o{ TC_DEVICE_MAINTENANCE : assigned
    TC_DEVICES ||--o{ TC_DEVICE_COMMAND : has
    TC_COMMANDS ||--o{ TC_DEVICE_COMMAND : assigned
    TC_DEVICES ||--o{ TC_DEVICE_ATTRIBUTE : has
    TC_ATTRIBUTES ||--o{ TC_DEVICE_ATTRIBUTE : assigned
    TC_DEVICES ||--o{ TC_DEVICE_REPORT : has
    TC_REPORTS ||--o{ TC_DEVICE_REPORT : assigned
    TC_DEVICES ||--o{ TC_DEVICE_ORDER : has
    TC_ORDERS ||--o{ TC_DEVICE_ORDER : assigned
    TC_DEVICES ||--o{ TC_DEVICE_DEVICE : source
    TC_DEVICES ||--o{ TC_DEVICE_DEVICE : linked

    TC_GROUPS ||--o{ TC_GROUP_DRIVER : has
    TC_DRIVERS ||--o{ TC_GROUP_DRIVER : assigned
    TC_GROUPS ||--o{ TC_GROUP_GEOFENCE : has
    TC_GEOFENCES ||--o{ TC_GROUP_GEOFENCE : assigned
    TC_GROUPS ||--o{ TC_GROUP_NOTIFICATION : has
    TC_NOTIFICATIONS ||--o{ TC_GROUP_NOTIFICATION : assigned
    TC_GROUPS ||--o{ TC_GROUP_MAINTENANCE : has
    TC_MAINTENANCES ||--o{ TC_GROUP_MAINTENANCE : assigned
    TC_GROUPS ||--o{ TC_GROUP_COMMAND : has
    TC_COMMANDS ||--o{ TC_GROUP_COMMAND : assigned
    TC_GROUPS ||--o{ TC_GROUP_ATTRIBUTE : has
    TC_ATTRIBUTES ||--o{ TC_GROUP_ATTRIBUTE : assigned
    TC_GROUPS ||--o{ TC_GROUP_REPORT : has
    TC_REPORTS ||--o{ TC_GROUP_REPORT : assigned
    TC_GROUPS ||--o{ TC_GROUP_ORDER : has
    TC_ORDERS ||--o{ TC_GROUP_ORDER : assigned
```

## Lectura funcional del ER

- `TC_DEVICES` es el centro operativo de la flota.
- `TC_POSITIONS` es la tabla transaccional mas grande; almacena el historial GPS.
- `TC_EVENTS` registra eventos derivados de posiciones, estado, geocercas y mantenimiento.
- `TC_USERS`, `TC_GROUPS` y las tablas puente gobiernan permisos y visibilidad.
- `TC_GEOFENCES`, `TC_NOTIFICATIONS`, `TC_COMMANDS`, `TC_MAINTENANCES`, `TC_REPORTS` y `TC_ORDERS` son recursos asignables a usuarios, grupos o dispositivos.
- `attributes` aparece en muchas entidades como campo flexible para datos extendidos por protocolo, equipo o configuracion.

## Relaciones clave

| Relacion | Cardinalidad | Descripcion |
| --- | --- | --- |
| `TC_GROUPS -> TC_DEVICES` | 1:N | Un grupo puede contener muchos dispositivos. |
| `TC_DEVICES -> TC_POSITIONS` | 1:N | Un dispositivo reporta muchas posiciones. |
| `TC_DEVICES -> TC_EVENTS` | 1:N | Un dispositivo genera muchos eventos. |
| `TC_POSITIONS -> TC_EVENTS` | 1:N | Una posicion puede originar eventos. |
| `TC_USERS <-> TC_DEVICES` | N:M | Acceso de usuarios a dispositivos por `tc_user_device`. |
| `TC_USERS <-> TC_GROUPS` | N:M | Acceso de usuarios a grupos por `tc_user_group`. |
| `TC_DEVICES <-> TC_GEOFENCES` | N:M | Geocercas asignadas a dispositivos. |
| `TC_GROUPS <-> recursos` | N:M | Asignacion masiva de recursos por grupo. |
| `TC_CALENDARS -> geocercas/notificaciones/reportes` | 1:N | Programacion temporal de reglas y reportes. |

## Notas de implementacion

- Las tablas se crean y evolucionan por Liquibase desde `schema/changelog-master.xml`.
- Las clases Java se mapean a tablas con `@StorageName`, por ejemplo `Device -> tc_devices` y `Position -> tc_positions`.
- La columna `attributes` funciona como extension semiestructurada; no todos los atributos de posicion tienen columna propia.
- Para produccion, las tablas de crecimiento principal son `tc_positions`, `tc_events`, `tc_actions` y `tc_statistics`.
