# EagleView – Diagramas de secuencia

**Ingeniería de Software II | Proyecto existente**

Este documento reúne **16 diagramas de secuencia independientes**, además de una vista de arquitectura propuesta, para facilitar su revisión mediante un único enlace.

> **Validación pendiente:** los nombres de endpoints, controladores, servicios y repositorios se han planteado como propuesta de documentación. Deben contrastarse con el código real de EagleView antes de considerar estos diagramas una descripción exacta de la implementación. El flujo MQTT se representa de forma independiente de HTTP.

## Índice
- [00. Arquitectura propuesta para corregir la observación 3.1](#00-arquitectura-propuesta-para-corregir-la-observacin-31)
- [01. Iniciar sesión y validar credenciales](#01-iniciar-sesin-y-validar-credenciales)
- [02. Registrar usuario](#02-registrar-usuario)
- [03. Consultar usuario](#03-consultar-usuario)
- [04. Actualizar usuario](#04-actualizar-usuario)
- [05. Registrar dispositivo IoT](#05-registrar-dispositivo-iot)
- [06. Configurar dispositivo IoT](#06-configurar-dispositivo-iot)
- [07. Registrar sensor](#07-registrar-sensor)
- [08. Configurar sensor](#08-configurar-sensor)
- [09. Recibir telemetría y almacenar medición](#09-recibir-telemetra-y-almacenar-medicin)
- [10. Visualizar variables en tiempo real](#10-visualizar-variables-en-tiempo-real)
- [11. Consultar estado operativo](#11-consultar-estado-operativo)
- [12. Visualizar modelo 3D y consultar punto de monitoreo](#12-visualizar-modelo-3d-y-consultar-punto-de-monitoreo)
- [13. Consultar información histórica](#13-consultar-informacin-histrica)
- [14. Visualizar gráfica histórica](#14-visualizar-grfica-histrica)
- [15. Consultar tendencias y proyecciones](#15-consultar-tendencias-y-proyecciones)
- [16. Cerrar sesión](#16-cerrar-sesin)

---

## 00. Arquitectura propuesta para corregir la observación 3.1

**Estado / alcance:** Referencia transversal

```mermaid
flowchart LR
    subgraph Client[Cliente web]
        UI[Interfaz EagleView]
        V3D[Visor 3D]
    end
    subgraph API[Capa de aplicación]
        RC[Endpoints y controladores HTTP]
        AS[Servicios de autenticación y negocio]
        TS[Servicio de telemetría MQTT]
    end
    subgraph Data[Persistencia]
        RP[Repositorios de dominio]
        DB[(MySQL)]
    end
    IOT[Dispositivo IoT] --> BR[Broker MQTT]
    BR --> TS
    UI --> RC
    V3D --> RC
    RC --> AS
    TS --> AS
    AS --> RP
    RP --> DB
```


## 01. Iniciar sesión y validar credenciales

**Estado / alcance:** RF-01 existente validado; RF-02 por mejorar

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant UI as Pantalla de acceso
    participant C as AuthController
    participant S as AuthService
    participant R as UsuarioRepository
    participant DB as MySQL
    U->>UI: Introducir correo y contraseña
    UI->>C: POST /api/auth/login (credenciales)
    C->>S: autenticar(correo, contraseña)
    S->>R: buscarPorCorreo(correo)
    R->>DB: Consultar usuario y rol
    DB-->>R: Registro o sin resultados
    R-->>S: Usuario o null
    S->>S: Verificar estado y hash de contraseña
    alt Credenciales correctas y cuenta activa
        S->>S: Crear sesión y obtener permisos
        S-->>C: Datos de sesión y rol
        C-->>UI: HTTP 200, sesión iniciada
        UI-->>U: Mostrar panel según permisos
    else Credenciales incorrectas o cuenta inactiva
        S-->>C: Error de autenticación
        C-->>UI: HTTP 401/403
        UI-->>U: Informar que no fue posible ingresar
    end
```


## 02. Registrar usuario

**Estado / alcance:** RF-03 parcial

```mermaid
sequenceDiagram
    autonumber
    actor A as Administrador
    participant UI as Formulario de usuarios
    participant C as UsuarioController
    participant S as UsuarioService
    participant R as UsuarioRepository
    participant DB as MySQL
    A->>UI: Completar datos de usuario y seleccionar rol
    UI->>C: POST /api/usuarios (datos)
    C->>S: registrarUsuario(datos, actor)
    S->>S: Validar campos, permiso y formato de correo
    S->>R: buscarPorCorreo(correo)
    R->>DB: Buscar correo existente
    DB-->>R: Encontrado o vacío
    R-->>S: Resultado
    alt Datos válidos y correo disponible
        S->>S: Generar hash de contraseña
        S->>R: guardar(usuario, idRol)
        R->>DB: INSERT Usuario
        DB-->>R: IdUsuario creado
        R-->>S: Usuario creado
        S-->>C: Confirmación
        C-->>UI: HTTP 201, identificador
        UI-->>A: Mostrar usuario registrado
    else Datos inválidos o correo duplicado
        S-->>C: Error de validación
        C-->>UI: HTTP 400/409
        UI-->>A: Mostrar campos por corregir
    end
```


## 03. Consultar usuario

**Estado / alcance:** RF-03 parcial (consulta separada)

```mermaid
sequenceDiagram
    autonumber
    actor A as Administrador
    participant UI as Lista de usuarios
    participant C as UsuarioController
    participant S as UsuarioService
    participant R as UsuarioRepository
    participant DB as MySQL
    A->>UI: Seleccionar usuario
    UI->>C: GET /api/usuarios/{id}
    C->>S: consultarUsuario(id, actor)
    S->>S: Validar permiso de consulta
    S->>R: buscarPorId(id)
    R->>DB: SELECT Usuario y Rol
    DB-->>R: Registro o vacío
    R-->>S: Usuario o null
    alt Usuario encontrado
        S-->>C: Datos públicos del usuario y rol
        C-->>UI: HTTP 200
        UI-->>A: Mostrar ficha sin contraseña hash
    else Usuario inexistente
        S-->>C: No encontrado
        C-->>UI: HTTP 404
        UI-->>A: Mostrar mensaje correspondiente
    end
```


## 04. Actualizar usuario

**Estado / alcance:** RF-03 parcial (actualización separada)

```mermaid
sequenceDiagram
    autonumber
    actor A as Administrador
    participant UI as Edición de usuario
    participant C as UsuarioController
    participant S as UsuarioService
    participant R as UsuarioRepository
    participant DB as MySQL
    A->>UI: Modificar nombre, estado o rol
    UI->>C: PATCH /api/usuarios/{id} (cambios)
    C->>S: actualizarUsuario(id, cambios, actor)
    S->>S: Validar permisos y campos modificables
    S->>R: buscarPorId(id)
    R->>DB: SELECT Usuario
    DB-->>R: Registro o vacío
    R-->>S: Resultado
    alt Usuario existe y cambios son válidos
        S->>R: actualizar(id, cambios)
        R->>DB: UPDATE Usuario
        DB-->>R: Confirmación
        R-->>S: Usuario actualizado
        S-->>C: Resultado
        C-->>UI: HTTP 200
        UI-->>A: Mostrar cambios guardados
    else No encontrado o cambio prohibido
        S-->>C: Error específico
        C-->>UI: HTTP 404/403/400
        UI-->>A: Mostrar motivo del rechazo
    end
```


## 05. Registrar dispositivo IoT

**Estado / alcance:** RF-04 parcial (registro separado)

```mermaid
sequenceDiagram
    autonumber
    actor A as Administrador
    participant UI as Formulario dispositivo
    participant C as DispositivoController
    participant S as DispositivoService
    participant R as DispositivoRepository
    participant DB as MySQL
    A->>UI: Ingresar código, nombre y tipo
    UI->>C: POST /api/dispositivos (datos)
    C->>S: registrarDispositivo(datos)
    S->>S: Validar campos y permisos
    S->>R: buscarPorCodigo(codigo)
    R->>DB: Consultar código
    DB-->>R: Existe o no existe
    R-->>S: Resultado
    alt Código disponible y datos válidos
        S->>R: guardar(dispositivo)
        R->>DB: INSERT Dispositivo
        DB-->>R: IdDispositivo
        R-->>S: Dispositivo creado
        S-->>C: Confirmación
        C-->>UI: HTTP 201
        UI-->>A: Mostrar dispositivo registrado
    else Código repetido o datos incorrectos
        S-->>C: Error de validación
        C-->>UI: HTTP 400/409
        UI-->>A: Corregir registro
    end
```


## 06. Configurar dispositivo IoT

**Estado / alcance:** RF-04 parcial (configuración separada)

```mermaid
sequenceDiagram
    autonumber
    actor A as Administrador
    participant UI as Configuración dispositivo
    participant C as DispositivoController
    participant S as DispositivoService
    participant R as DispositivoRepository
    participant DB as MySQL
    A->>UI: Seleccionar dispositivo y editar parámetros
    UI->>C: PATCH /api/dispositivos/{id}/configuracion
    C->>S: configurarDispositivo(id, parámetros)
    S->>R: buscarPorId(id)
    R->>DB: SELECT Dispositivo
    DB-->>R: Resultado
    R-->>S: Dispositivo o null
    alt Dispositivo registrado y parámetros válidos
        S->>S: Validar parámetros admitidos
        S->>R: guardarConfiguracion(id, parámetros)
        R->>DB: UPDATE Dispositivo
        DB-->>R: Confirmación
        R-->>S: Configuración guardada
        S-->>C: Confirmación
        C-->>UI: HTTP 200
        UI-->>A: Mostrar configuración actual
    else Dispositivo inexistente o configuración inválida
        S-->>C: Error
        C-->>UI: HTTP 404/400
        UI-->>A: Informar error
    end
```


## 07. Registrar sensor

**Estado / alcance:** RF-05 parcial (registro separado)

```mermaid
sequenceDiagram
    autonumber
    actor A as Administrador o técnico
    participant UI as Formulario de sensor
    participant C as SensorController
    participant S as SensorService
    participant R as SensorRepository
    participant DB as MySQL
    A->>UI: Ingresar tipo, unidad, dispositivo y punto
    UI->>C: POST /api/sensores (datos)
    C->>S: registrarSensor(datos)
    S->>S: Validar valores, dispositivo y punto existentes
    S->>R: verificarReferencias(idDispositivo, idPunto)
    R->>DB: SELECT Dispositivo y PuntoMonitoreo
    DB-->>R: Entidades disponibles o faltantes
    R-->>S: Resultado
    alt Referencias válidas
        S->>R: guardar(sensor)
        R->>DB: INSERT Sensor
        DB-->>R: IdSensor
        R-->>S: Sensor creado
        S-->>C: Confirmación
        C-->>UI: HTTP 201
        UI-->>A: Mostrar sensor registrado
    else Faltan referencias o datos inválidos
        S-->>C: Error de validación
        C-->>UI: HTTP 400/404
        UI-->>A: Indicar qué dato corregir
    end
```


## 08. Configurar sensor

**Estado / alcance:** RF-05 parcial (configuración separada)

```mermaid
sequenceDiagram
    autonumber
    actor T as Técnico autorizado
    participant UI as Configuración de sensor
    participant C as SensorController
    participant S as SensorService
    participant R as SensorRepository
    participant DB as MySQL
    T->>UI: Cambiar unidad, estado o punto asignado
    UI->>C: PATCH /api/sensores/{id} (cambios)
    C->>S: configurarSensor(id, cambios)
    S->>R: buscarPorId(id)
    R->>DB: SELECT Sensor
    DB-->>R: Sensor o vacío
    R-->>S: Resultado
    alt Sensor existente y configuración válida
        S->>S: Validar nuevo dispositivo o punto
        S->>R: actualizarConfiguracion(id, cambios)
        R->>DB: UPDATE Sensor
        DB-->>R: Confirmación
        R-->>S: Sensor actualizado
        S-->>C: Confirmación
        C-->>UI: HTTP 200
        UI-->>T: Mostrar configuración guardada
    else Sensor no existe o hay conflicto
        S-->>C: Error específico
        C-->>UI: HTTP 404/409/400
        UI-->>T: Mostrar motivo
    end
```


## 09. Recibir telemetría y almacenar medición

**Estado / alcance:** RF-06 y RF-07 existentes validados

```mermaid
sequenceDiagram
    autonumber
    participant I as Dispositivo IoT
    participant B as Broker MQTT
    participant C as MQTTConsumer
    participant S as TelemetriaService
    participant R as SensorRepository
    participant M as MedicionRepository
    participant DB as MySQL
    I->>B: PUBLICAR topic + payload de sensor
    B-->>C: Entregar mensaje MQTT
    C->>S: procesarTelemetria(payload)
    S->>S: Validar formato, identificador y marca de tiempo
    S->>R: buscarSensor(identificador)
    R->>DB: SELECT Sensor
    DB-->>R: Sensor o vacío
    R-->>S: Resultado
    alt Mensaje válido y sensor registrado
        S->>M: guardarMedicion(idSensor, valor, fechaHora)
        M->>DB: INSERT Medicion
        DB-->>M: Confirmación
        M-->>S: Medición persistida
        S-->>C: Procesamiento correcto
    else Formato erróneo o sensor no registrado
        S-->>C: Rechazo y detalle técnico
        C->>C: Registrar error para diagnóstico
    end
```


## 10. Visualizar variables en tiempo real

**Estado / alcance:** RF-08 existente validado

```mermaid
sequenceDiagram
    autonumber
    actor O as Operador
    participant UI as Panel tiempo real
    participant C as MedicionController
    participant S as MonitoreoService
    participant R as MedicionRepository
    participant DB as MySQL
    O->>UI: Seleccionar equipo y sensores
    UI->>C: GET /api/mediciones/actuales?equipo=id
    C->>S: consultarUltimasMediciones(idEquipo)
    S->>R: ultimasPorEquipo(idEquipo)
    R->>DB: SELECT últimas mediciones
    DB-->>R: Valores actuales
    R-->>S: Lista de mediciones
    S-->>C: Datos preparados
    C-->>UI: HTTP 200, valores
    UI-->>O: Mostrar indicadores y tiempo de lectura
    loop Actualización según mecanismo real del sistema
        UI->>C: Solicitar valores actualizados
        C-->>UI: Nuevas lecturas disponibles
        UI-->>O: Refrescar indicadores
    end
    Note over UI,C: Adaptar la actualización a MQTT, WebSocket, SSE o consulta periódica reales
```


## 11. Consultar estado operativo

**Estado / alcance:** RF-09 por mejorar

```mermaid
sequenceDiagram
    autonumber
    actor O as Operador
    participant UI as Panel de operaciones
    participant C as EquipoController
    participant S as EstadoOperativoService
    participant R as MedicionRepository
    participant DB as MySQL
    O->>UI: Consultar estado del equipo
    UI->>C: GET /api/equipos/{id}/estado
    C->>S: calcularEstado(idEquipo)
    S->>R: obtenerUltimasVariables(idEquipo)
    R->>DB: Consultar mediciones recientes
    DB-->>R: Lecturas y fecha
    R-->>S: Datos obtenidos
    S->>S: Aplicar reglas y umbrales configurados
    alt Datos recientes y suficientes
        S-->>C: Estado calculado + indicadores
        C-->>UI: HTTP 200
        UI-->>O: Mostrar estado operativo y variables
    else Datos insuficientes o desactualizados
        S-->>C: Estado no determinado
        C-->>UI: HTTP 200 + sin datos válidos
        UI-->>O: Advertir falta de información
    end
```


## 12. Visualizar modelo 3D y consultar punto de monitoreo

**Estado / alcance:** RF-10 existente validado; RF-11 parcial

```mermaid
sequenceDiagram
    autonumber
    actor T as Técnico
    participant UI as Visor 3D web
    participant C as PuntoMonitoreoController
    participant S as PuntoMonitoreoService
    participant R as PuntoMonitoreoRepository
    participant DB as MySQL
    T->>UI: Abrir vista de motor, acople y bomba
    UI->>UI: Cargar geometría del modelo 3D
    UI->>C: GET /api/equipos/{id}/puntos
    C->>S: listarPuntosDelEquipo(idEquipo)
    S->>R: buscarPorEquipo(idEquipo)
    R->>DB: SELECT puntos y sensores asociados
    DB-->>R: Puntos encontrados
    R-->>S: Puntos y sensores
    S-->>C: Lista de puntos
    C-->>UI: HTTP 200, posiciones y referencias
    UI-->>T: Mostrar modelo y marcadores
    opt Técnico selecciona un punto
        T->>UI: Seleccionar marcador
        UI->>C: GET /api/puntos/{id}
        C->>S: obtenerDetalle(idPunto)
        S-->>C: Punto, sensores y equipo
        C-->>UI: HTTP 200, detalle
        UI-->>T: Mostrar datos del punto seleccionado
    end
```


## 13. Consultar información histórica

**Estado / alcance:** RF-12 por mejorar

```mermaid
sequenceDiagram
    autonumber
    actor T as Técnico o supervisor
    participant UI as Filtros de históricos
    participant C as HistoricoController
    participant S as HistoricoService
    participant R as MedicionRepository
    participant DB as MySQL
    T->>UI: Elegir sensor, fecha inicial y final
    UI->>C: GET /api/mediciones?filtros
    C->>S: consultarHistorico(filtros)
    S->>S: Validar intervalo y acceso al sensor
    alt Filtros correctos
        S->>R: listarPorSensorYFechas(filtros)
        R->>DB: SELECT Medicion en periodo
        DB-->>R: Registros o lista vacía
        R-->>S: Resultado
        S-->>C: Datos ordenados y paginados
        C-->>UI: HTTP 200, mediciones
        UI-->>T: Mostrar tabla de lecturas
    else Fechas inválidas o acceso denegado
        S-->>C: Error de validación
        C-->>UI: HTTP 400/403
        UI-->>T: Mostrar corrección requerida
    end
```


## 14. Visualizar gráfica histórica

**Estado / alcance:** RF-13 por mejorar

```mermaid
sequenceDiagram
    autonumber
    actor T as Técnico o supervisor
    participant UI as Vista de gráficas
    participant C as HistoricoController
    participant S as HistoricoService
    participant R as MedicionRepository
    participant DB as MySQL
    T->>UI: Solicitar gráfica de variable y periodo
    UI->>C: GET /api/mediciones/serie?filtros
    C->>S: obtenerSerieTemporal(filtros)
    S->>R: consultarSerie(filtros)
    R->>DB: SELECT fechaHora, valor por sensor
    DB-->>R: Serie temporal
    R-->>S: Mediciones
    S-->>C: Serie ordenada con unidad
    C-->>UI: HTTP 200, datos de gráfica
    alt Hay mediciones en el periodo
        UI->>UI: Renderizar ejes, puntos y escala
        UI-->>T: Mostrar gráfica histórica
    else Sin mediciones
        UI-->>T: Mostrar estado sin datos
    end
```


## 15. Consultar tendencias y proyecciones

**Estado / alcance:** RF-14 parcial

```mermaid
sequenceDiagram
    autonumber
    actor S as Supervisor
    participant UI as Vista de proyecciones
    participant C as ProyeccionController
    participant A as AnalisisService
    participant R as MedicionRepository
    participant DB as MySQL
    S->>UI: Seleccionar variable y horizonte
    UI->>C: POST /api/proyecciones/consultar (parámetros)
    C->>A: calcularTendencia(parámetros)
    A->>R: obtenerSerieHistorica(sensor, intervalo)
    R->>DB: SELECT mediciones del periodo
    DB-->>R: Serie temporal
    R-->>A: Datos históricos
    alt Datos suficientes para el análisis
        A->>A: Aplicar método declarado del proyecto
        A-->>C: Tendencia, alcance y limitaciones
        C-->>UI: HTTP 200, resultado
        UI-->>S: Mostrar tendencia y periodo
    else Datos insuficientes
        A-->>C: Resultado no calculable
        C-->>UI: HTTP 422
        UI-->>S: Informar falta de datos
    end
    Note over A,UI: No afirmar predicción de fallas sin método y validación demostrados
```


## 16. Cerrar sesión

**Estado / alcance:** RF-15 existente validado

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant UI as Interfaz web
    participant C as AuthController
    participant S as AuthService
    U->>UI: Seleccionar Cerrar sesión
    UI->>C: POST /api/auth/logout
    C->>S: invalidarSesion(sesión actual)
    S->>S: Revocar o expirar credencial de sesión
    S-->>C: Sesión invalidada
    C-->>UI: HTTP 200/204
    UI->>UI: Limpiar estado local de acceso
    UI-->>U: Mostrar pantalla de inicio de sesión
    Note over UI,S: Adaptar al mecanismo real de sesiones de EagleView
```

