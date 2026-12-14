# Presupuesto de VALL PALA

**Cliente:** VALL PALA (club de pádel)
**Equipo de desarrollo:** Marcos García, Miguel Ángel López, Daniel Marco y Roberto Redondo
**Fecha:** diciembre de 2026 · **Validez de la oferta:** 30 días

Este presupuesto valora el desarrollo de la aplicación web de reservas de VALL PALA tal como está planificado en nuestro [GitHub Project](https://github.com/users/RobertoRedondo84/projects/4/views/3): 48 tareas (issues #15 a #62) repartidas en 3 Sprints, con un total de **295 horas**. Todos los importes se expresan **sin IVA** salvo en el resumen final.

> **Tecnología presupuestada:** HTML, CSS y JavaScript en el frontend, **PHP 8** en el backend y **MySQL** como base de datos, tal como se definió en el estudio de viabilidad (`viabilidad.md`). Los costes de alojamiento se han calculado para un servidor compatible con PHP y MySQL.

---

## 1. Coste de desarrollo

### 1.1 Tarifa aplicada

Aplicamos una **tarifa única de 30 €/hora** para todo el equipo. Está en la mitad de la horquilla habitual para desarrolladores web junior/semi-senior en España (25 €–35 €/h). No distinguimos tarifa por perfil porque los cuatro integrantes trabajan en todas las capas (base de datos, backend, frontend, pruebas y despliegue).

### 1.2 Desglose por Sprint

| Sprint | Objetivo | Tareas | Horas | Coste (30 €/h) |
|---|---|:---:|---:|---:|
| **Sprint 1** | Base, acceso y reservas núcleo (HU01-HU07, HU16) | 18 (1.01-1.18) | 104 h | 3.120,00 € |
| **Sprint 2** | Frontend de reservas, panel de administración y partidas abiertas (HU05-HU17) | 14 (2.01-2.14) | 92 h | 2.760,00 € |
| **Sprint 3** | Cierre automático, pagos online, valoración y salida a producción (HU18-HU20) | 16 (3.01-3.16) | 99 h | 2.970,00 € |
| **Total** | | **48** | **295 h** | **8.850,00 €** |

### 1.3 Desglose por tipo de trabajo

Las mismas 295 horas, agrupadas por la capa de cada tarea:

| Capa | Sprint 1 | Sprint 2 | Sprint 3 | Total | Coste |
|---|---:|---:|---:|---:|---:|
| Base de datos | 14 h | 0 h | 10 h | 24 h | 720,00 € |
| Backend | 53 h | 36 h | 34 h | 123 h | 3.690,00 € |
| Frontend | 22 h | 46 h | 19 h | 87 h | 2.610,00 € |
| Pruebas | 5 h | 10 h | 23 h | 38 h | 1.140,00 € |
| Despliegue y documentación | 10 h | 0 h | 13 h | 23 h | 690,00 € |
| **Total** | **104 h** | **92 h** | **99 h** | **295 h** | **8.850,00 €** |

> **Nota sobre las horas.** La tabla de Historias de Usuario de la planificación suma 232 h (217 h de HU01-HU18 y 15 h de las tarjetas de despliegue DEP01-DEP04). Esa tabla no incluye la Fase 2 del Sprint 3 (pago online, HU19, y valoración automática, HU20), que sí está planificada en las tareas 3.03-3.10 y 3.12-3.13. Por eso el presupuesto parte de las **295 h de los Sprints**, que es lo que realmente se va a ejecutar.

---

## 2. Costes de infraestructura y servicios

Los servicios se contratan **a nombre del club**, que será su titular (ver apartado 4.3 de `plan_ejecucion.md`). Los precios se han consultado en las webs de los proveedores el **14 de diciembre de 2026** y están **sin IVA**. Para comparar usamos el **precio de renovación**, no el de la promoción del primer año, porque es lo que el club pagará de forma continuada.

### 2.1 Comparativa de dominio `.es`

| Proveedor | Primer año | Renovación anual | Fuente |
|---|---:|---:|---|
| **OVHcloud** ✅ | 5,99 € | 6,99 € | [ovhcloud.com](https://www.ovhcloud.com/es-es/domains/tld/es/) |
| Hostinger | 0,01 € (promoción) | 9,99 € | [hostinger.com](https://www.hostinger.com/es/dominio-es) |

**Elegimos OVHcloud** porque tiene la renovación más barata y el dominio queda independiente del hosting: si el club cambia de alojamiento, no tiene que trasladar el dominio.

### 2.2 Comparativa de hosting y servidores

La aplicación necesita PHP 8, MySQL, HTTPS y tareas programadas (cron) para el cierre automático de partidas (HU18, tarea DEP03).

| Proveedor y plan | Tipo | Precio | Renovación | Incluye | Fuente |
|---|---|---:|---:|---|---|
| **DonDominio Profesional** ✅ | Hosting compartido | 60 €/año (5 €/mes) | 60 €/año | PHP 8.0-8.5, 10 BD MySQL/MariaDB (400 MB), HTTPS, cron, 20 cuentas de correo | [dondominio.com](https://www.dondominio.com/en/products/hosting/) |
| DonDominio Básico | Hosting compartido | 39 €/año | 39 €/año | Igual, pero BD de solo 100 MB en total | [dondominio.com](https://www.dondominio.com/en/products/hosting/) |
| Hostinger Premium | Hosting compartido | 2,59 €/mes (pagando 48 meses) | 9,99 €/mes | PHP, MySQL, SSL gratis, cron, copias semanales, dominio 1 año | [hostinger.com](https://www.hostinger.com/es/precios) |
| Hostinger Unlimited | Hosting compartido | 3,79 €/mes (pagando 48 meses) | 16,99 €/mes | Lo anterior + copias diarias | [hostinger.com](https://www.hostinger.com/es/precios) |
| IONOS Essential | Hosting compartido | 1 €/mes (6 meses) | 3 €/mes | SSL, dominio 1 año. Plan retirado en noviembre de 2026 | [whtop.com](https://www.whtop.com/plans/ionos.es/64745) |
| OVHcloud VPS-1 | Servidor virtual (VPS) | 3,81 €/mes | 3,81 €/mes | 2 vCPU, 4 GB RAM, 40 GB NVMe, copia semanal. Sin panel: hay que instalar y mantener PHP, MySQL y SSL | [ovhcloud.com](https://www.ovhcloud.com/es-es/vps/cheap-vps/) |
| Hetzner CX23 | Servidor virtual (VPS) | 5,99 €/mes | 5,99 €/mes | 2 vCPU, 4 GB RAM, 40 GB NVMe. Sin panel; sin stock en diciembre de 2026 | [hetzner.com](https://www.hetzner.com/cloud/cost-optimized) |

**Elegimos DonDominio Profesional** por estas razones:
- Es el plan con todo lo necesario (PHP 8, MySQL, HTTPS y cron) con el precio de renovación más bajo: 5 €/mes frente a 9,99 €/mes de Hostinger Premium.
- No obliga a pagar 4 años por adelantado para tener un buen precio.
- Es una empresa española, con soporte en castellano y servidores en la UE, lo que facilita cumplir el RGPD.
- Sus 400 MB de base de datos sobran para un club de 7 pistas (usuarios, reservas y partidas ocupan pocos megas al año). El plan Básico (100 MB) se quedaría justo con varios años de historial.

Descartamos un **VPS**: aunque OVHcloud VPS-1 cuesta menos al mes, el equipo tendría que instalar, actualizar y asegurar el servidor por su cuenta. Esas horas de administración (unas 2-3 h al mes) costarían mucho más que la diferencia de precio.

### 2.3 Comparativa de pasarela de pago (HU19)

Ninguna cobra cuota fija: solo una comisión por cada pago. Es un coste variable que se descuenta de cada cobro y **lo asume el club**, por eso no se suma al presupuesto.

| Pasarela | Comisión por pago | Ejemplo: reserva de 20 € | Fuente |
|---|---|---:|---|
| **Stripe** ✅ | 1,5 % + 0,25 € (tarjetas europeas y Bizum) | 0,55 € | [stripe.com](https://stripe.com/es/pricing) |
| PayPal | 1,2 % + 0,35 € (tarjeta); 2,9 % + 0,35 € (saldo PayPal) | 0,59 € / 0,93 € | [paypal.com](https://www.paypal.com/es/business/fees) |
| TPV virtual Redsys (banco) | 0,30 %-1,50 %, según lo que negocie el club con su banco | 0,06 €-0,30 € | [sincomisiones.org](https://sincomisiones.org/tpv-virtual/tpv-virtual-redsys) |

**Elegimos Stripe** porque tiene entorno de pruebas (sandbox) gratuito, webhooks bien documentados (tareas 3.03-3.05) y acepta Bizum con la misma comisión. Redsys sale más barato por operación, pero exige contrato con un banco y su integración es más laboriosa; es una buena opción para el club si el volumen de pagos online crece.

### 2.4 Coste de infraestructura elegido

| Concepto | Proveedor | Primer año | Desde el segundo año |
|---|---|---:|---:|
| Dominio `vallpala.es` | OVHcloud | 5,99 € | 6,99 €/año |
| Hosting (PHP 8, MySQL, cron, correo) | DonDominio Profesional | 60,00 € | 60,00 €/año |
| Base de datos MySQL | Incluida en el hosting | 0,00 € | 0,00 € |
| Certificado SSL (HTTPS) | Incluido en el hosting (Let's Encrypt) | 0,00 € | 0,00 € |
| Entorno de pruebas | Subdominio `pruebas.vallpala.es` en el mismo hosting | 0,00 € | 0,00 € |
| Copias de seguridad externas (riesgo R1) | Backblaze B2: los primeros 10 GB son gratis ([backblaze.com](https://www.backblaze.com/cloud-storage/pricing)); las copias de la BD ocupan mucho menos | 0,00 € | 0,00 € |
| Pasarela de pago | Stripe (solo comisión por cobro) | 0,00 € | 0,00 € |
| Herramientas del equipo | GitHub, GitHub Actions, Figma y VS Code en sus planes gratuitos | 0,00 € | 0,00 € |
| **Total infraestructura** | | **65,99 €** | **66,99 €/año (5,58 €/mes)** |

---

## 3. Margen de imprevistos

Aplicamos un **15 % sobre el coste de desarrollo**. No lo aplicamos a la infraestructura porque sus precios son fijos.

El porcentaje sale de la matriz de riesgos de `plan_ejecucion.md` (apartado 5.1). Para cada riesgo técnico u organizativo estimamos las horas extra que costaría aplicar su plan de contingencia si ocurriera:

| Riesgo | Prob. / Impacto | Por qué puede costar horas | Horas de reserva |
|---|---|---|---:|
| R1. Pérdida de datos | Media / Alto | Restaurar una copia, comprobar los datos y repetir migraciones | 4 h |
| R2. Reservas duplicadas | Media / Alto | Depurar la concurrencia en reservas e inscripciones a partidas y repetir pruebas | 8 h |
| R3. Fallos en los pagos | Media / Alto | Integración nueva para el equipo (webhook, estados de pago); es la parte con más incertidumbre | 12 h |
| R4. Acceso no autorizado | Media / Alto | Revisar permisos por rol y corregir rutas expuestas | 8 h |
| R5. Retrasos en el proyecto | Media / Medio | Tareas que se alargan o bajas de un integrante; reorganización entre Sprints | 12 h |
| R6. Fatiga y problemas posturales | Alta / Medio | Se previene con descansos ya incluidos en la jornada; no añade horas | 0 h |
| **Total** | | | **44 h** |

44 h × 30 €/h = 1.320 €, que equivale a un **14,9 %** de las 295 h. Lo redondeamos al **15 %**, el máximo de la horquilla, porque cuatro de los seis riesgos tienen impacto alto y el Sprint 3 incluye integraciones (pagos y valoración) que el equipo no ha hecho antes.

**Imprevistos: 8.850,00 € × 15 % = 1.327,50 €**

Si no se usa, este margen no se factura: al cierre del proyecto se cobrarán solo las horas extra realmente justificadas.

---

## 4. Resumen final

| Concepto | Importe |
|---|---:|
| Desarrollo (295 h × 30 €/h) | 8.850,00 € |
| Infraestructura y servicios (primer año) | 65,99 € |
| Margen de imprevistos (15 % del desarrollo) | 1.327,50 € |
| **Subtotal (base imponible)** | **10.243,49 €** |
| IVA (21 %) | 2.151,13 € |
| **Precio total** | **12.394,62 €** |

### Forma de pago propuesta

| Momento | % | Importe (IVA incl.) |
|---|:---:|---:|
| Firma del contrato | 30 % | 3.718,39 € |
| Entrega del Sprint 2 (reservas y administración funcionando) | 40 % | 4.957,85 € |
| Puesta en producción (fin del Sprint 3) | 30 % | 3.718,38 € |

---

## 5. Cuota mensual de mantenimiento

Tras el lanzamiento, proponemos una cuota orientativa de **95 € al mes + IVA (114,95 €/mes)**, que se empieza a cobrar en el segundo año, cuando termina el año de infraestructura ya incluido en el presupuesto.

| Incluye | Coste mensual |
|---|---:|
| Infraestructura: renovación del dominio y del hosting (66,99 € / 12 meses) | 5,58 € |
| 3 horas al mes de soporte: actualizaciones de PHP y librerías, revisión de copias de seguridad, corrección de errores y pequeños ajustes (3 h × 30 €/h) | 90,00 € |
| Redondeo | −0,58 € |
| **Cuota mensual** | **95,00 € + IVA** |

Las horas no consumidas no se acumulan de un mes a otro. Las nuevas funcionalidades (por ejemplo, notificaciones automáticas o una app móvil) se presupuestarán aparte a la misma tarifa de 30 €/h. Las comisiones de Stripe siguen siendo un coste del club y no forman parte de la cuota.

---

## 6. Supuestos

1. Las horas son las estimadas en las tareas 1.01-3.16 del GitHub Project. Las tareas 1.01 (4 h) y 1.02 (8 h) se han tomado de la planificación porque sus issues (#15 y #16) no tienen horas escritas.
2. La tecnología es PHP 8 + MySQL, según `viabilidad.md`. Si se cambiara a Node.js (como cita el apartado 4.3 de `plan_ejecucion.md`), el hosting compartido no serviría y habría que pasar a un VPS (3,81-5,99 €/mes, ver 2.2) más las horas de administración del servidor.
3. El club aporta los contenidos (textos, fotos, tarifas reales) y una persona de contacto para validar cada Sprint.
4. Los precios de dominio, hosting y pasarela se consultaron el 14/12/2026 y pueden cambiar; se confirmarán al contratar. Hay que confirmar con DonDominio que el certificado Let's Encrypt va incluido gratis (su web indica HTTPS incluido).
5. Cualquier funcionalidad fuera del alcance de `alcance.md` se valorará como ampliación.
