# MISW4202 · Arquitecturas Ágiles de Software

## Proyecto Solventa - Grupo 1

### Conformación equipo

|Apellidos|Nombres|email uniandes|Usuario github|
|:----|:----|:----|:----|
|Varon Guzman|Fredy Alberto|f.varon@uniandes.edu.co|fredy-alberto-varonguzman|
|Ramirez Paez|Javier Felipe|jf.ramirezp12@uniandes.edu.co|jframirezp|
|Guerrero Diaz|Sebastián|s.guerrero3@uniandes.edu.co|sguerrero3|
|Villamil Avellaneda|Eduard Alonso|e.villamila@uniandes.edu.co|EduardVillamiUA|

### Historias de Usuario de Arquitectura

|   ID   | ASR | Atributo | Fuente | Ambiente | Medida |
|:------:|:------:|:------:|:------:|:------:|:------:|
| ASR-01 | Como cliente de Solventa, necesito obtener una cotización en tiempo real para recibir una respuesta rápida y evitar el abandono del proceso de compra. | Latencia | Cotización embebida | Horario pico, socio solicitando cotización | p95 ≤ 250 ms y p99 ≤ 500 ms E2E |
| ASR-02 | Como cliente, necesito que el perfilamiento para el seguro de vida hipotecario se realice rápidamente después de otorgar mi consentimiento, para recibir una oferta personalizada dentro del mismo flujo. | Latencia | Perfilamiento en línea | Originación de crédito con Open Finance/Open Data      | p95 ≤ 400 ms y p99 ≤ 800 ms |
| ASR-03 | Como cliente, necesito que la suscripción y emisión de mi póliza se realicen rápidamente después de aceptar la oferta, para completar la contratación sin interrupciones. | Latencia | Suscripción y emisión automática | Cliente acepta una oferta | p95 ≤ 1,5 s y p99 ≤ 3 s |
| ASR-04 | Como socio de distribución, necesito que Solventa pueda aumentar su capacidad de procesamiento de cotizaciones de forma automática ante campañas masivas, para mantener el servicio disponible sin degradar su desempeño. | Escalabilidad | Campaña masiva de socio | Incremento de tráfico de 500 a 50.000 cotizaciones/min | Escalar 100×, manteniendo el p95 y con autoescalado ≤ 60 s |
| ASR-05 | Como Solventa, necesito procesar grandes volúmenes de eventos paramétricos sin perder información, para poder ejecutar pagos automáticos ante eventos masivos. | Escalabilidad | Evento paramétrico masivo | Evento climático que genera gran cantidad de eventos   | Procesar ≥ 1.000.000 eventos en 10 min, sin pérdida y con contrapresión |
| ASR-06 | Como cliente, necesito que los procesos críticos de venta y gestión de siniestros estén disponibles permanentemente, para poder utilizar los servicios de Solventa cuando los necesite. | Disponibilidad | Journeys críticos | Operación normal 24/7 | Disponibilidad ≥ 99,97 % mensual |
| ASR-07 | Como cliente, necesito que mis transacciones de pago y cobro sean procesadas sin pérdida ni duplicación, incluso ante fallos, para garantizar la integridad de mis operaciones financieras. | Disponibilidad / Integridad | Recaudo y pago de indemnizaciones | Flujo de dinero con fallos o reintentos                | Disponibilidad ≥ 99,99 %, idempotencia y cero pérdida de transacciones confirmadas |
| ASR-08 | Como Solventa, necesito continuar operando cuando un proveedor externo de Open Finance no esté disponible, para evitar que una falla externa interrumpa completamente la venta. | Disponibilidad | Dependencia externa caída | Proveedor externo caído o degradado | Mantener la venta mediante caché y disponibilidad del journey ≥ 99,9 % |
| ASR-09 | Como cliente, necesito que mis datos personales y financieros estén protegidos durante su almacenamiento y procesamiento, para evitar accesos o divulgaciones no autorizadas. | Seguridad | Datos personales y financieros | Datos sensibles almacenados y transmitidos | Cifrado en tránsito y reposo, tokenización de PII y controles PCI-DSS en pagos |
| ASR-10 | Como cliente, necesito que mi consentimiento para utilizar datos de Open Finance sea verificable, auditable y revocable, para mantener el control sobre mi información financiera. | Seguridad | Consentimiento Open Finance | Otorgamiento o revocación del consentimiento | Revocación efectiva ≤ 5 min, trazabilidad y mínimo privilegio |
| ASR-11 | Como equipo de producto, necesito incorporar nuevos productos de seguros modificando componentes acotados, para reducir el tiempo necesario para evolucionar el negocio. | Facilidad de modificación | Nuevo ramo de seguro | Incorporación de un nuevo producto | Incorporar un nuevo ramo en ≤ 2 semanas-equipo, sin modificar el núcleo |
| ASR-12 | Como equipo de integración, necesito incorporar nuevos socios mediante contratos y mecanismos de integración estandarizados, para reducir el esfuerzo requerido para ampliar el ecosistema de distribución. | Facilidad de integración | Alta de nuevo socio embebido | Nuevo retailer, banco, fintech u otro socio | Integración de un nuevo socio en ≤ 1 semana, sin cambios en el núcleo |
| ASR-13 | Como equipo de arquitectura, necesito aislar las integraciones con proveedores externos detrás de interfaces y adaptadores estables, para poder reemplazar un proveedor de KYC, pagos, Open Finance u otra dependencia sin propagar cambios al resto de la solución. | Facilidad de modificación / Facilidad de integración | Reemplazo de proveedor | Solventa reemplaza un proveedor externo de KYC o pagos | El proveedor debe poder sustituirse detrás de una interfaz estable sin propagar cambios al resto del sistema |

