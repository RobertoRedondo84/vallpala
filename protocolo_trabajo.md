# VALL PALA · Protocolo de trabajo

## 1. Reglas técnicas

### 1.1 Estrategia de Git

#### Ramas

| Rama | Para qué sirve | Quién la actualiza |
|---|---|---|
| `main` | Código estable y desplegable. Es la versión de producción. | Solo mediante PR desde `develop` al cerrar cada sprint, con las pruebas pasadas. |
| `develop` | Rama de integración. Aquí se juntan las funcionalidades terminadas y es lo que se despliega en el servidor de pruebas. | Solo mediante PR desde `feature/*` o `fix/*`. |
| `feature/*` | Una rama por tarea del tablero. Sale de `develop` y vuelve a `develop`. | La persona responsable de la tarea. |
| `fix/*` | Corrección de errores detectados en `develop` o en las pruebas. Sale de `develop`. | La persona que corrige el error. |
| `hotfix/*` | Error urgente en producción. Sale de `main` y se fusiona en `main` y en `develop`. | La persona responsable del despliegue. |

No se hace push directo a `main` ni a `develop`. Ambas ramas estarán protegidas en GitHub para que solo se pueda fusionar mediante Pull Request.

#### Nombres de ramas

Formato: `tipo/id-tarea-descripcion-corta`, en minúsculas, con guiones y sin tildes.
El ID es el de la tarea del tablero de GitHub Projects.

Ejemplos:

- `feature/1.14-crear-reserva`
- `feature/2.09-inscripcion-partidas`
- `fix/1.04-correo-duplicado-registro`
- `hotfix/3.15-fallo-https`

#### Mensajes de commit

Se usa el formato Conventional Commits:

`tipo(ámbito): descripción en imperativo (ID de tarea)`

Tipos permitidos:

| Tipo | Uso |
|---|---|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de un error |
| `test` | Pruebas nuevas o modificadas |
| `docs` | Documentación |
| `refactor` | Cambio de código que no altera el comportamiento |
| `chore` | Configuración, dependencias, scripts |

Ejemplos:

- `feat(reservas): validar límite de 14 días (1.14)`
- `fix(auth): rechazar correo duplicado en el registro (1.04)`
- `test(partidas): probar la última plaza con solicitudes simultáneas (2.13)`
- `docs: añadir plan_ejecucion.md`

Reglas:

- La primera línea tiene un máximo de 72 caracteres, va en imperativo y sin punto final.
- Un commit por cambio lógico. No se mezclan cambios sin relación.
- Todo commit referencia el ID de su tarea siempre que exista.
- No se suben secretos ni archivos `.env`. Solo `.env.example`.

#### Flujo de trabajo

1. Se actualiza `develop` y se crea la rama `feature/...` desde ella.
2. Se trabaja con commits pequeños siguiendo el formato anterior.
3. Antes de abrir el PR, se actualiza la rama con los últimos cambios de `develop` y se resuelven los conflictos.
4. Se abre un PR hacia `develop` enlazado a la tarea del tablero.
5. Tras la revisión (apartado 1.2), se fusiona con *squash merge* y se borra la rama.
6. Al final de cada sprint, con las pruebas pasadas, `develop` se fusiona en `main` mediante PR.

### 1.3 Definition of Done (DoD)

Para considerar que una tarea está terminada y poder moverla a la columna `Done` de GitHub Projects, deberá cumplir los siguientes requisitos:

| **N.º** | **Requisito** | **Condición para darlo por terminado** |
|---------|---------------|----------------------------------------|
| 1 | Funcionalidad completada | La tarea cumple lo que se había definido y funciona como se esperaba. |
| 2 | Código revisado | Se ha abierto una Pull Request y ha sido revisada y aprobada siguiendo el procedimiento del apartado 1.2. |
| 3 | Pruebas superadas | Se han realizado las pruebas necesarias y no se han encontrado errores pendientes. |
| 4 | Integración realizada | Los cambios se han fusionado correctamente en la rama `develop` y no quedan conflictos. |
| 5 | Documentación actualizada | Se ha actualizado la documentación cuando los cambios realizados lo requieren. |

**Regla:** una tarea no podrá pasar a `Done` hasta que cumpla todos los requisitos anteriores. Si se detecta algún fallo durante las pruebas o la revisión, deberá corregirse antes de darla por terminada.
