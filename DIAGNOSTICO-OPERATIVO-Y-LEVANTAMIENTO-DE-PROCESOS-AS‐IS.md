# Diagnóstico Operativo y Levantamiento de Procesos (AS-IS)

**Proyecto:** Sistema de Gestión Operativa y Comercial  
**Autor:** Marbin Yesid Rivera Ciro  
**Fecha:** 24/11/2026  
**Versión:** 1.0 (Borrador de Levantamiento)  

---

## 1. Contexto y Objetivo del Documento
Este documento recoge el estado actual (*AS-IS*) de los flujos comerciales, operativos y administrativos de la empresa. Su objetivo es identificar los puntos de fragmentación de información, cuellos de botella y tareas repetitivas para diseñar una solución de software que estandarice la operación y brinde visibilidad en tiempo real sobre el estado del negocio.

---

## 2. Actores y Roles Actuales

| Rol / Cargo | Responsabilidades Principales Hoy | Herramientas que Usa Hoy |
| :--- | :--- | :--- |
| **Gerente** | Vender vitrinas, comunicar pedidos, llevar cuentas, pedir material, coordinar entregas, coordinar pagos de nómina y aprobar publicidades. | WhatsApp, cuadernos, llamadas, boca a boca. |
| **Vendedor** | Buscar prospectos, concretar ventas, hacer facturaciones, coordinar entregas y realizar publicidad. | WhatsApp y cuaderno. |
| **Fabricante** | Recibir medidas, fabricar vitrinas, pedir insumos y realizar diseños. | Notas de voz, fotos en WhatsApp y tablero físico. |
| **Administrador / Desarrollador** | Realizar publicidades, llevar inventario, calcular nómina, pedir insumos, gestionar redes sociales, reportar informes y diseñar marca. | Excel, Canva, Módulo Digital, Suite de Meta. |

---

## 3. Flujo Operativo Actual (Paso a Paso)

### Etapa A: Captación y Cotización
1. **Canales de llegada:** WhatsApp del Gerente, WhatsApp del Vendedor, WhatsApp del Administrador/Desarrollador e Instagram.
2. **Registro de prospectos:** Se guardan en contactos del celular; no se registran como contacto persistente hasta que se concreta una venta. No existe seguimiento monitoreado.
3. **Cálculo y generación de cotizaciones:** Se calcula a mano. Se puede generar en Excel cuando hay tiempo, pero usualmente no alcanza para una venta "en caliente".
4. **Seguimiento a cotizaciones:** Se realiza de forma manual, dependiendo de la memoria del encargado sobre a quién contactar y en qué etapa de negociación se encuentra.

### Etapa B: Cierre de Venta y Paso a Producción
5. **Aprobación y anticipo:** El cliente paga un anticipo porcentual de la vitrina. La factura se elabora manualmente y se envía una foto al grupo de WhatsApp de facturación junto con el comprobante y el método de pago.
6. **Notificación a taller:** Se envían los requerimientos por WhatsApp, describiendo la vitrina de forma verbal o escrita.
7. **Información técnica requerida para fabricar:**
   * Tipo de vitrina
   * Alto
   * Frente
   * Fondo
   * Ruedas
   * Grosor del vidrio
   * Fecha de entrega
   * Observaciones

### Etapa C: Ejecución, Entrega y Cierre Financiero
8. **Estado de fabricación:** Se consulta yendo físicamente al taller o preguntando al encargado por WhatsApp o llamada.
9. **Entrega y cobro de saldo:** Se gestiona directamente en la conversación con el cliente intentando recordar la fecha y hora pactadas. El cobro del saldo restante es responsabilidad del vendedor.
10. **Cambios, retrasos o garantías:** Se informa al gerente o vendedor encargado, quienes comunican la novedad al cliente y reagendan.

---

## 4. Inventario de Fricciones y Puntos de Dolor

* **Fragmentación de la información (Datos aislados):**
  * Fechas de entrega, medidas de vitrinas, facturas, saldos restantes, manejo de dinero, catálogo e inventario, clientes sin responder y cotizaciones sin seguimiento dispersos en chats o memoria individual.
* **Inconsistencia en los flujos (Variabilidad operativa):**
  * Pasos no estandarizados aún por documentar formalmente en detalle.
* **Repetición de tareas (Trabajo manual innecesario):**
  * Redigitación constante de medidas de vitrinas, precios de venta, nombres/contactos de clientes, pagos/saldos pendientes y revisión manual de cotizaciones sin seguimiento.
* **Ceguera operativa y financiera (Falta de trazabilidad):**
  * Dificultad o imposibilidad de responder rápidamente preguntas críticas:
    * *¿Cuánto nos deben?*
    * *¿Cuántos pedidos están atrasados?*
    * *¿Cuánto vendimos este mes vs. lo cotizado?*
    * *¿Cuál fue el flujo de caja?*
    * *¿Cuánto costaron los insumos del mes?*
    * *¿Cuántos clientes se alcanzaron por cada plataforma?*
    * *¿Cuáles fueron las inversiones y cuál fue el retorno?*
    * *¿Cuáles fueron las ventas por vendedor y a qué porcentaje?*
    * *¿Qué clientes están pendientes de contactar?*

---

## 5. Artefactos y Documentos Existentes (Insumos)
* [ ] Formato actual de cotización (Excel/Word/PDF).