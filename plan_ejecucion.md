4. Permisos, autorizaciones y requisitos legales
4.1 Protección de datos (RGPD / LOPDGDD)
Aspecto	Qué hay que hacer
Roles	Responsable del tratamiento: VALL PALA (el club). Encargado del tratamiento: el equipo de desarrollo/mantenimiento, con un contrato de encargado (art. 28 RGPD).
Datos que se tratan	Nombre, email, teléfono, historial de reservas, nivel de juego/valoración y datos de partidas abiertas. Los pagos los gestiona la pasarela, no guardamos datos de tarjeta.
Base jurídica	Ejecución del servicio (reserva de pistas) y consentimiento explícito para comunicaciones y valoraciones públicas.
Consentimiento	Casilla de aceptación no premarcada en el registro, con enlace a la política de privacidad. Consentimiento de marketing separado.
Política de privacidad	Página accesible desde el pie de web: identidad del responsable, finalidad, plazo de conservación, destinatarios y derechos.
Derechos ARCO+	Procedimiento para acceso, rectificación, supresión, oposición, limitación y portabilidad (email de contacto + funcionalidad de borrar cuenta).
Medidas de seguridad	Contraseñas con hash (bcrypt), HTTPS, acceso por roles, copias de seguridad cifradas.
Registro de actividades	Documento interno de tratamientos que mantiene el club.
4.2 Normativa web (LSSI-CE y cookies)
Aviso legal con datos del titular (denominación, NIF, domicilio, contacto), según el art. 10 LSSI-CE.
Política de cookies y banner de consentimiento con opciones "Aceptar", "Rechazar" y "Configurar". Solo se cargan cookies no técnicas tras aceptar.
Condiciones de uso/reserva: política de cancelación y reglas de uso de las pistas.
Si se envían emails comerciales: consentimiento previo y enlace de baja (art. 21 LSSI-CE).
4.3 Licencias de software y permisos de acceso
Elemento	Licencia / permiso	Observaciones
Node.js, Express	MIT	Uso comercial permitido.
MySQL Community / MariaDB	GPL v2	Uso como servicio sin problema; no se redistribuye.
Librerías npm (bcrypt, JWT, etc.)	MIT / Apache 2.0	Revisar con npm audit y license-checker.
Frameworks CSS/JS del front	MIT	Mantener los avisos de copyright.
Imágenes e iconos	Creative Commons / licencias libres	Citar autoría cuando lo exija la licencia.
Dominio	Registro a nombre del club	El club debe ser el titular, no el equipo.
Hosting/VPS	Contrato a nombre del club	El equipo recibe acceso delegado.
Pasarela de pago (HU19)	Cuenta de empresa del club + claves API	Claves en variables de entorno, nunca en el repositorio.
GitHub	Repositorio privado de la organización	Roles: Admin (1 persona), Write (resto).
