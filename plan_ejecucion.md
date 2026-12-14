## 4. Permisos, autorizaciones y requisitos legales

### 4.1 Protección de datos (RGPD / LOPDGDD)

| Aspecto | Qué hay que hacer |
|---|---|
| Roles | Responsable del tratamiento: VALL PALA (el club). Encargado del tratamiento: el equipo de desarrollo/mantenimiento, con un contrato de encargado (art. 28 RGPD). |
| Datos que se tratan | Nombre, email, teléfono, historial de reservas, nivel de juego/valoración y datos de partidas abiertas. Los pagos los gestiona la pasarela, no guardamos datos de tarjeta. |
| Base jurídica | Ejecución del servicio (reserva de pistas) y consentimiento explícito para comunicaciones y valoraciones públicas. |
| Consentimiento | Casilla de aceptación no premarcada en el registro, con enlace a la política de privacidad. Consentimiento de marketing separado. |
| Política de privacidad | Página accesible desde el pie de web: identidad del responsable, finalidad, plazo de conservación, destinatarios y derechos. |
| Derechos ARCO+ | Procedimiento para acceso, rectificación, supresión, oposición, limitación y portabilidad (email de contacto + funcionalidad de borrar cuenta). |
| Medidas de seguridad | Contraseñas con hash (bcrypt), HTTPS, acceso por roles, copias de seguridad cifradas. |
| Registro de actividades | Documento interno de tratamientos que mantiene el club. |

### 4.2 Normativa web (LSSI-CE y cookies)

- Aviso legal con datos del titular (denominación, NIF, domicilio, contacto), según el art. 10 LSSI-CE.
- Política de cookies y banner de consentimiento con opciones "Aceptar", "Rechazar" y "Configurar". Solo se cargan cookies no técnicas tras aceptar.
- Condiciones de uso/reserva: política de cancelación y reglas de uso de las pistas.
- Si se envían emails comerciales: consentimiento previo y enlace de baja (art. 21 LSSI-CE).

### 4.3 Licencias de software y permisos de acceso

| Elemento | Licencia / permiso | Observaciones |
|---|---|---|
| Node.js, Express | MIT | Uso comercial permitido. |
| MySQL Community / MariaDB | GPL v2 | Uso como servicio sin problema; no se redistribuye. |
| Librerías npm (bcrypt, JWT, etc.) | MIT / Apache 2.0 | Revisar con npm audit y license-checker. |
| Frameworks CSS/JS del front | MIT | Mantener los avisos de copyright. |
| Imágenes e iconos | Creative Commons / licencias libres | Citar autoría cuando lo exija la licencia. |
| Dominio | Registro a nombre del club | El club debe ser el titular, no el equipo. |
| Hosting/VPS | Contrato a nombre del club | El equipo recibe acceso delegado. |
| Pasarela de pago (HU19) | Cuenta de empresa del club + claves API | Claves en variables de entorno, nunca en el repositorio. |
| GitHub | Repositorio privado de la organización | Roles: Admin (1 persona), Write (resto). |

## 5. Plan de gestión y prevención de riesgos

Durante el desarrollo de VALL PALA pueden surgir problemas técnicos, de organización o relacionados con la seguridad y la salud. Para evitar que afecten al proyecto, hemos identificado los siguientes riesgos y las medidas que aplicaríamos en cada caso.

### 5.1 Matriz de riesgos

| Riesgo y descripción | Probabilidad | Impacto | Medidas de prevención | Plan de contingencia | Medios o equipos |
|---|---|---|---|---|---|
| **R1. Pérdida de datos:** un fallo en la base de datos podría provocar la pérdida de usuarios, reservas u otra información. | Media | Alto | Realizar copias de seguridad periódicas y antes de cambios importantes. | Restaurar la última copia disponible y comprobar que los datos se han recuperado correctamente. | Servidor, base de datos y almacenamiento para copias. |
| **R2. Reservas duplicadas:** dos usuarios podrían intentar reservar la misma pista en el mismo horario. | Media | Alto | Comprobar la disponibilidad antes de confirmar cada reserva y realizar pruebas simultáneas. | Revisar las reservas afectadas, solucionar el conflicto y corregir el error en la aplicación. | Base de datos y entorno de pruebas. |
| **R3. Fallos en los pagos:** un problema de conexión con la pasarela podría impedir confirmar un pago correctamente. | Media | Alto | Probar la integración antes de utilizarla y verificar las respuestas de la pasarela. | Comprobar el estado del pago antes de repetirlo y actualizar la reserva si corresponde. | Pasarela de pruebas, servidor y conexión a Internet. |
| **R4. Acceso no autorizado:** una mala configuración de seguridad podría permitir el acceso a cuentas o datos privados. | Media | Alto | Utilizar contraseñas cifradas mediante hash, HTTPS y permisos según el tipo de usuario. | Bloquear las cuentas afectadas, cambiar credenciales y revisar los accesos realizados. | Sistema de autenticación, HTTPS y control de permisos. |
| **R5. Retrasos en el proyecto:** una tarea puede llevar más tiempo del previsto o algún integrante puede tener dificultades para terminar su parte. | Media | Medio | Repartir las tareas, controlar su estado en GitHub Projects y revisar el avance de cada Sprint. | Reorganizar el trabajo y dar prioridad a las tareas que bloqueen el desarrollo. | GitHub Projects, calendario y herramientas de comunicación. |
| **R6. Problemas posturales y fatiga visual:** pasar muchas horas delante del ordenador puede provocar molestias de espalda, cuello o vista. | Alta | Medio | Mantener una postura correcta, utilizar una iluminación adecuada y realizar descansos. | Detener el trabajo si aparecen molestias y corregir las condiciones del puesto antes de continuar. | Silla adecuada, monitor, teclado, ratón e iluminación. |

### 5.2 Seguimiento de los riesgos

El equipo revisará estos riesgos al finalizar cada Sprint para comprobar si han aparecido nuevos problemas o si alguno necesita medidas adicionales. En caso de producirse un incidente, se aplicará el plan de contingencia correspondiente para reducir sus consecuencias y evitar que vuelva a ocurrir.
