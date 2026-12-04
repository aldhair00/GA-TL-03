# Servicio de Postulaciones — Contrato OpenAPI 3

**GA-TL-03 · Taller de diseño y documentación del API REST con OpenAPI 3**
Aplicaciones Distribuidas (ISR-701) · Universidad Técnica Estatal de Quevedo · SPA 2026–2027, 7.º semestre, paralelo A

| | |
| --- | --- |
| **Autor** | Humberto Aldair Herrera Barco |
| **Repositorio** | https://github.com/aldhair00/GA-TL-03 |
| **Proyecto Fin de Curso** | [SSDC distribuido — equipo CHRS](https://github.com/Johnst2000/pfc-ssdc-distribuido) |
| **Especificación** | OpenAPI 3.0.3 |

## Contexto

El SSDC distribuido es el sistema de selección docente y convocatorias de la Facultad de Ciencias de la Computación. Este repositorio documenta el contrato de su servicio de **Postulaciones**, que atiende el proceso central del negocio: el docente envía su hoja de vida a una convocatoria publicada, el sistema verifica los requisitos mínimos y los evaluadores llevan la postulación por cada etapa hasta el informe final.

El cliente nunca llama al servicio directamente. Toda solicitud entra por el API Gateway (`http://localhost:8000`), que verifica el JWT emitido por Identidad y reenvía el usuario y su rol en las cabeceras `X-Usuario-Id` y `X-Usuario-Rol`.

## Operaciones

| Método | Ruta | Descripción | Rol | RF |
| --- | --- | --- | --- | --- |
| `POST` | `/api/v1/postulaciones` | Enviar una postulación con la hoja de vida en PDF | `POSTULANTE` | RF-01 |
| `GET` | `/api/v1/postulaciones` | Listar postulaciones con paginación | Autenticado | RF-02, RF-11 |
| `GET` | `/api/v1/postulaciones/{id}` | Consultar una postulación | Autenticado | RF-03 |
| `PUT` | `/api/v1/postulaciones/{id}/estado` | Cambiar la etapa de una postulación | `EVALUADOR` | RF-03, RF-04 |
| `GET` | `/api/v1/postulaciones/{id}/historial` | Ver los cambios de estado con su fecha | Autenticado | RF-03 |

Un usuario con rol `POSTULANTE` solo ve sus propias postulaciones.

## Convenciones del contrato

- **Autenticación:** Bearer JWT (RS256), con vigencia de 15 minutos.
- **Errores:** un solo formato para todo el API, `application/problem+json` (RFC 9457).
- **Paginación:** `page` desde 1 y `size` entre 1 y 50 (10 por defecto).
- **Fechas:** ISO 8601 en UTC, con sufijo `Z`.

## Estructura del repositorio

```text
GA-TL-03/
├── README.md
└── docs/
    ├── api/
    │   ├── openapi.yaml                      # contrato del servicio
    │   ├── postulaciones.postman_collection.json
    │   └── ssdc-local.postman_environment.json
    ├── evidencias/
    │   └── validacion-swagger.png            # validación con fecha y hora
    ├── main.tex                              # informe breve
    └── main.pdf
```

## Cómo revisar el contrato

1. Abre [Swagger Editor](https://editor.swagger.io) y carga `docs/api/openapi.yaml` con *File → Import file*.
2. Comprueba que el panel de validación no muestre errores.
3. Para probar las solicitudes, importa en Postman la colección y el entorno de `docs/api/`, y completa las variables `baseUrl` y `token`. No subas tokens reales al repositorio.

## Estado

- [x] Información del API, servidor, esquema Bearer JWT y formato de error
- [x] Esquemas de datos
- [ ] Endpoints
- [ ] Validación en Swagger Editor
- [ ] Colección de Postman
- [ ] Informe en LaTeX