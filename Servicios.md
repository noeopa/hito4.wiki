| ID | Servicio | Método | Ruta | HU(s) | Estado |
|---|---|---|---|---|---|
| S-01 | Consultar seguimiento del Trabajo de Título | GET | `/api/trabajos/:id/seguimiento`  | HU-01 | Implementado |
| S-02 | Listar versiones del Trabajo de Título | GET | `/api/trabajos/:id/versiones`  | HU-02 | Implementado |
| S-03 | Consultar detalle de una versión y sus anotaciones | GET | `/api/versiones/:id`  | HU-02 | Implementado |
| S-04 | Registrar anotación sobre una versión	 | POST | `/api/versiones/:id/anotaciones`  | HU-02 | Implementado |
| S-05 | Listar propuestas                  | GET    | `/api/propuestas`              | HU-04 | Implementado  |
| S-06 | Consultar detalle de una propuesta | GET    | `/api/propuestas/:id`          | HU-04 | Implementado  |
| S-07 | Aprobar propuesta`                  | PUT    | `/api/propuestas/:id/aprobar` | HU-04 | Implementado |
| S-08 | Registrar nueva versión del Trabajo de Título | POST | `/api/trabajos/:id/versiones` | HU-11 | Implementado |
| S-09 | Registrar anotación sobre una versión de propuesta | POST | `/api/version-propuesta/:id/anotaciones` | HU-03 | Documentado |
| S-10 | Listar versiones de una propuesta | GET | `/api/propuestas/:id/versiones` | HU-03 | Documentado |
| S-11 | Consultar detalle de una versión de propuesta y sus anotaciones | GET | `/api/version-propuesta/:id` | HU-03 | Documentado |