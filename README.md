# Sistemas de Control Biométrico — Caso de Estudio

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-LocalDB_/_Express-CC2927?logo=microsoftsqlserver&logoColor=white)
![Hardware](https://img.shields.io/badge/Hardware-ZKTeco_ZK4500-0A66C2)
![UI](https://img.shields.io/badge/UI-PySide6_/_Tkinter-41CD52?logo=qt&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Docente_en_producci%C3%B3n_/_Alumnos_entregado-2EA44F)

> **Aviso de confidencialidad:** este repositorio es un **caso de estudio técnico** de dos sistemas desarrollados durante mi estadía profesional en la **Universidad Tecnológica de Tula-Tepeji (UTTT), Área de Educación Continua**. Por confidencialidad institucional y protección de datos biométricos y personales, **no se publica código fuente propietario, credenciales, respaldos de bases de datos ni registros reales de docentes, alumnos o tutores**. Todo lo que aparece aquí es documentación de arquitectura, decisiones de diseño y resultados operativos agregados.

---

## 1. Contexto y mi rol

El Área de Educación Continua de la UTTT opera cursos y diplomados (principalmente sabatinos) bajo procesos de calidad **ISO 9001:2015** y requisitos de constancias **DC-3 (STPS)**. El control de asistencia de docentes y la entrega/recogida de alumnos se realizaban con bitácoras en papel, lo que generaba cuellos de botella en las horas de entrada, registros poco confiables y reportes administrativos lentos.

- **Puesto:** Desarrollador de Software — Estadía Profesional
- **Institución:** Universidad Tecnológica de Tula-Tepeji (UTTT) — Área de Educación Continua
- **Período:** 6 de mayo – 21 de agosto de 2026 (4 meses)
- **Responsabilidades:** análisis de requerimientos, diseño de bases de datos, desarrollo, pruebas de campo, despliegue, documentación y entrega.

Se desarrollaron **dos sistemas** con propósitos complementarios:

| Sistema | Rol en la estadía | Estado |
| :--- | :--- | :--- |
| **Control de Asistencia Biométrica Docente** | Piloto y prueba de concepto | **En producción desde agosto de 2026 y operando hasta la fecha** |
| **Control Biométrico de Alumnos** | Proyecto principal | **Desarrollado y entregado (21 de agosto de 2026)** |

---

## 2. Sistema 1 — Control de Asistencia Biométrica Docente

### 2.1 Descripción

Aplicación de escritorio para el registro de entrada y salida de docentes mediante huella dactilar. El docente se enrola una sola vez (con uno o varios dedos) y después marca su asistencia en un **quiosco en pantalla completa**, sin intervención administrativa. El sistema asigna códigos automáticos (`ect0001`, `ect0002`, …), valida duplicados, guarda los templates biométricos en la base de datos y genera reportes.

### 2.2 Arquitectura

```mermaid
flowchart TD
    HW["Lector ZKTeco ZK4500 (USB)"] <-->|ctypes / libzkfp.dll| CORE["Núcleo Python 3.11\nCaptura, enrolamiento y comparación"]
    CORE --> ENROLL["Enrolamiento\nMulti-huella + código automático"]
    CORE --> KIOSK["Quiosco de marcaje\nENTRADA / SALIDA + retroalimentación sonora"]
    CORE --> REPORTS["Reportes administrativos"]
    ENROLL & KIOSK & REPORTS -->|pyodbc · transacciones atómicas| SQL[("Microsoft SQL Server\nDocentes · Huellas · Asistencia")]
    SQL -.->|Respaldo programado / exportación opcional| DRIVE["Google Drive / Google Sheets"]
    INST["Scripts de instalación\nPowerShell / Batch"] -.->|Aprovisionamiento| CORE
```

### 2.3 Modelo de datos

Base de datos relacional en **Tercera Forma Normal (3FN)**. Las plantillas biométricas se almacenan como vectores binarios (`VARBINARY(MAX)`) separados del perfil del docente, lo que permite varios dedos por persona y evita guardar imágenes de huellas.

```mermaid
erDiagram
    DOCENTES {
        int id PK
        nvarchar nombre
        nvarchar codigo_ec UK
    }
    HUELLAS {
        int id PK
        int docente_id FK
        varbinary huella_template
    }
    ASISTENCIA {
        int id PK
        int docente_id FK
        varchar tipo
        datetime fecha_hora
    }
    DOCENTES ||--o{ HUELLAS : "tiene (1:N)"
    DOCENTES ||--o{ ASISTENCIA : "registra (1:N)"
```

### 2.4 Resultados en campo

Métricas obtenidas durante la operación real (reporte final de estadía, agosto de 2026):

| Indicador | Resultado |
| :--- | :--- |
| Docentes enrolados | **74** (100 % de cobertura) |
| Marcajes reales analizados | **310** |
| Reconocimiento exitoso al primer intento | **306 (98.71 %)** |
| Reintentos exitosos al segundo intento | 4 (1.29 %) |
| Rechazos definitivos / fallas de marcaje | **0 (0.00 %)** |
| Falsos positivos (FAR) | **0.00 %** |
| Falso rechazo definitivo (FRR) | **0.00 %** |

**Impacto:** se eliminó el pase de lista en papel, se redujo la fricción en la entrada y se obtuvieron registros auditables de entrada/salida. El sistema continúa en uso en el área.

### 2.5 Retos técnicos resueltos

1. **Integración de hardware de bajo nivel:** comunicación con el lector ZK4500 mediante `ctypes` y la DLL nativa `libzkfp.dll` (inicialización, captura, buffers y liberación del dispositivo).
2. **Inserción de plantillas binarias con ODBC:** el driver ODBC 18 truncaba los parámetros binarios; se resolvió transformando el template a una cadena hexadecimal literal (`0x…`) para insertarlo íntegro sin alterar la estructura nativa del lector.
3. **Integridad del enrolamiento:** validación de duplicados y escritura de `Docentes` + `Huellas` dentro de una transacción atómica “todo o nada”.
4. **Operación por personal no técnico:** quiosco a pantalla completa con confirmación visual y sonora.
5. **Continuidad operativa:** respaldos programados, exportación opcional a Google Sheets/Drive y scripts de instalación para reaprovisionar un equipo nuevo.

---

## 3. Sistema 2 — Control Biométrico de Alumnos

### 3.1 Descripción

Plataforma de escritorio **offline-first** para registrar la **entrega y recogida de alumnos** (principalmente niños y adolescentes) en los cursos de Educación Continua. Los alumnos no colocan el dedo: se identifican por su vínculo con el **tutor o padre/madre** que sí está enrolado. Al identificar la huella del tutor (búsqueda **1:N**), el quiosco muestra su foto y las tarjetas de sus alumnos vinculados; el tutor selecciona a quién entrega o recoge y confirma. Cada alumno puede tener **un tutor principal y hasta dos autorizados**, con reglas de integridad aplicadas en la base de datos.

### 3.2 Arquitectura

```mermaid
flowchart TD
    subgraph Laptop["Laptop MAESTRA (fuente de verdad del catálogo)"]
        KIOSK["Quiosco PySide6\nIdentificación 1:N + ENTREGA/RECOGIDA"]
        ADMIN["Módulo administrativo\nAlumnos · Tutores · Huellas · Usuarios"]
        READER["GestorLector (singleton)\nArbitra el ZK4500"]
        LOCAL[("SQL Server LocalDB\nControlAlumnosDB")]
        KIOSK --- READER
        ADMIN --- READER
        KIOSK --> LOCAL
        ADMIN --> LOCAL
    end
    MIRROR[("SQL Server Express\nespejo compartido")]
    subgraph Laptop2["Laptop SECUNDARIA (solo quiosco)"]
        KIOSK2["Quiosco PySide6"]
        LOCAL2[("SQL Server LocalDB")]
        KIOSK2 --> LOCAL2
    end
    LOCAL <-->|Sincronización bajo demanda\ncatálogo por diferencia · eventos por GUID| MIRROR
    MIRROR <-->|Sincronización bajo demanda| LOCAL2
    LOCAL -.->|Exportación opcional| SHEETS["Excel (openpyxl) / Google Sheets"]
```

**Decisiones clave de arquitectura:**

- **Un solo proceso PySide6:** el lector ZK4500 solo admite un proceso a la vez; un singleton `GestorLector` arbitra el acceso entre el quiosco y el registro de huellas. El botón *Admin* del quiosco abre el menú en el mismo proceso.
- **Operación en 2 laptops (MAESTRA / SECUNDARIA):** para evitar el cuello de botella con cientos de alumnos llegando al mismo tiempo, ambas laptops trabajan de forma independiente y se conectan por un **cable Ethernet directo** (sin nube ni WiFi institucional). La MAESTRA es la única que edita el catálogo; ambas generan eventos.
- **Sincronización sin conflictos:**
  - *Catálogo* (usuarios, alumnos, tutores, vínculos, huellas): se sincroniza **por diferencia** desde la MAESTRA (insertar, actualizar, borrar lo que ya no existe), respetando las claves foráneas del historial.
  - *Eventos y auditoría*: se escriben en ambas laptops y se fusionan de forma **aditiva por `guid`** (identidad global asignada al crear cada fila). La operación es **idempotente**: repetir la sincronización no duplica registros ni pisa el trabajo de la otra laptop.
- **100 % offline:** el sistema local es la fuente de verdad de sus propios datos. Las huellas y fotografías nunca salen de los equipos de la institución; viajan solo por el enlace directo entre laptops.
- **Modo simulado:** un lector falso permite desarrollar y demostrar el flujo completo sin hardware ZK4500.

### 3.3 Modelo de datos (resumen)

```mermaid
erDiagram
    USUARIOS {
        int id PK
        string usuario
        string rol "ADMIN | OPERADOR"
        string password_hash "PBKDF2-HMAC-SHA256"
    }
    ALUMNOS {
        int id PK
        string nombre
        string usuario UK "EC#####"
        string seccion "LOOK | IMPACT | KETPR"
        bytes foto
    }
    TUTORES {
        int id PK
        string nombre
        string telefono
        bytes foto
    }
    ALUMNO_TUTOR {
        int alumno_id FK
        int tutor_id FK
        bool es_principal
        string vinculo
    }
    HUELLAS {
        int id PK "fid 1:N"
        int tutor_id FK
        string dedo "PRINCIPAL | RESPALDO"
        varbinary template "DBMerge 2048 bytes"
    }
    EVENTOS {
        int id PK
        int alumno_id FK
        int tutor_id FK
        string tipo "ENTREGA | RECOGIDA"
        int score
        string guid UK
        string origen_laptop
        datetime fecha_hora
    }
    AUDITORIA {
        int id PK
        string accion
        string guid UK
        datetime fecha_hora
    }
    ALUMNOS ||--o{ ALUMNO_TUTOR : "tiene"
    TUTORES ||--o{ ALUMNO_TUTOR : "autoriza"
    TUTORES ||--o{ HUELLAS : "enrola (1-2 dedos)"
    ALUMNOS ||--o{ EVENTOS : "registra"
    TUTORES ||--o{ EVENTOS : "realiza"
```

**Reglas destacadas:** un alumno tiene exactamente un tutor principal (índice único filtrado) y como máximo 3 tutores (trigger); los eventos y la auditoría **no usan borrado en cascada** para proteger el historial; la identificación 1:N usa plantillas fusionadas (`DBMerge`) almacenadas como `VARBINARY(2048)`.

### 3.4 Flujo del quiosco

1. El tutor coloca su dedo → identificación **1:N** con el lector ZK4500.
2. Se muestran su foto, su nombre y las tarjetas de sus alumnos activos, indicando si es tutor principal o autorizado para cada uno.
3. La acción se alterna **por alumno**: sin evento hoy o última acción `RECOGIDA` → **ENTREGA**; última acción `ENTREGA` → **RECOGIDA**.
4. El tutor selecciona a los alumnos y confirma → los eventos se guardan en una transacción atómica → pantalla de confirmación y regreso a la espera.

### 3.5 Seguridad y operación

- Contraseñas con **PBKDF2-HMAC-SHA256** (600 000 iteraciones, salt de 16 bytes) y roles **ADMIN / OPERADOR**.
- **Auditoría transaccional** de altas, bajas, registro de huellas, eventos manuales y sincronizaciones.
- Consultas **SQL parametrizadas** en toda la capa de persistencia.
- Retardo incremental tras intentos fallidos de inicio de sesión.
- **Reportes en Excel** con `openpyxl` y exportación opcional a **Google Sheets** mediante OAuth de escritorio.
- Documentación entregada: manual de usuario, manual de instalación, guía del quiosco, guía de operación en 2 laptops, documentación técnica y scripts de despliegue.

---

## 4. Stack tecnológico

| Componente | Docentes | Alumnos |
| :--- | :--- | :--- |
| Lenguaje | Python 3.11 | Python 3.11 |
| Interfaz | Tkinter | PySide6 (Qt 6) |
| Biometría | `ctypes` + `libzkfp.dll` (ZK4500) | `pyzkfp` 0.1.5 (SDK ZKFinger, ZK4500, 1:N) |
| Base de datos | SQL Server 2022 Express + `pyodbc` + ODBC 18 | SQL Server LocalDB / Express + `pyodbc` + ODBC 18 |
| Reportes | Reportes + respaldo a Google Drive/Sheets | Excel (`openpyxl`) + exportación opcional a Google Sheets |
| Otros | Instaladores PowerShell/Batch, respaldos programados | Pillow/QtMultimedia (fotos), hilos `QThread`, lector simulado |

---

## 5. Lo que demuestra este proyecto

- **Software en producción real**, no solo académico: requisitos, diseño de datos, desarrollo, pruebas de campo, despliegue y soporte.
- **Integración hardware-software** con un lector biométrico real y manejo de las limitaciones del SDK y del driver ODBC.
- **Diseño de datos y sincronización:** normalización, integridad referencial, transacciones atómicas, sincronización por diferencias y fusión idempotente por GUID en un escenario offline-first.
- **Seguridad aplicada:** hash de contraseñas, control de roles, auditoría, consultas parametrizadas y minimización de datos biométricos.
- **Criterio de producto:** quiosco para usuarios no técnicos, operación sin internet, instalación reproducible y documentación de entrega.

---

## 6. Proyectos relacionados

- [Capsule Corp Training Tracker](https://github.com/mariano-si7/capsule-corp-training-tracker) — Go (Fiber v3), Vue 3, Firebird 5/SQLite, Redis, Qdrant y RAG local.
- [CampusCloud](https://github.com/mariano-si7/CAMPUSCLOUD) — API REST con persistencia políglota (SQL Server, MongoDB, PostgreSQL, Cassandra, Neo4j) y Docker Compose.
- [CleanLogin](https://github.com/mariano-si7/ProyectoSeguridad) — .NET 8, Clean Architecture, EF Core, JWT, BCrypt, xUnit y React.

---

*Documento de portafolio. El código fuente de los sistemas biométricos es propiedad de la institución y no se distribuye públicamente.*
