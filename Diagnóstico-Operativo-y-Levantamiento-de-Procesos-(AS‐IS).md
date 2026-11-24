# Diagnóstico Operativo y Levantamiento de Procesos (AS-IS)

**Proyecto:** Sistema de Gestión Operativa y Comercial  
**Autor:** Marbin Yesid Rivera Ciro  
**Fecha:** 24/11/2026  
**Versión:** 1.1 (Diagnóstico Consolidado con Línea Base y Reglas Financieras)  

---

## 1. Contexto y Objetivo del Documento
Este documento recoge el estado actual (*AS-IS*) de los flujos comerciales, operativos y administrativos de la empresa. Su objetivo es establecer una línea base medible, identificar los puntos de fragmentación de información, cuellos de botella y riesgos financieros para diseñar una solución de software que estandarice la operación y brinde visibilidad en tiempo real sobre el estado del negocio.

---

## 2. Actores y Roles Actuales

| Rol / Cargo | Responsabilidades Principales Hoy | Herramientas que Usa Hoy |
| :--- | :--- | :--- |
| **Gerente** | Vender vitrinas, comunicar pedidos, llevar cuentas, pedir material, coordinar entregas, coordinar pagos de nómina y aprobar publicidades. | WhatsApp, cuadernos, llamadas, boca a boca. |
| **Vendedor** | Buscar prospectos, concretar ventas, hacer facturaciones, coordinar entregas y realizar publicidad. | WhatsApp y cuaderno. |
| **Fabricante** | Recibir medidas, fabricar vitrinas, pedir insumos y realizar diseños. | Notas de voz, fotos en WhatsApp y tablero físico. |
| **Administrador / Desarrollador** | Realizar publicidades, llevar inventario, calcular nómina, pedir insumos, gestionar redes sociales, reportar informes y diseñar marca. | Excel, Canva, Módulo Digital, Suite de Meta. |

---

## 3. Línea Base Operativa y Métricas Actuales
* **Volumen de ventas:** Alta volatilidad mensual, oscilando entre **$8.000.000 - $9.000.000 COP** en meses bajos y **$60.000.000 COP** en meses pico (evidencia falta de seguimiento comercial constante).
* **Tiempo de respuesta en cotización:** Entre **5 minutos y 3 días** debido a falta de gestión y centralización.
* **Tiempo de consulta de estado de pedido:** Entre **30 minutos y 1 hora** esperando respuesta verbal o por chat del gerente o fabricante.
* **Cierre y cuadre de caja:** Imposible realizar cuadres exactos hoy por ausencia de trazabilidad financiera.

---

## 4. Flujo Operativo Actual (Paso a Paso)

### Etapa A: Captación y Cotización
1. **Canales de llegada:** WhatsApp del Gerente, WhatsApp del Vendedor, WhatsApp del Administrador/Desarrollador, Instagram y atención física en local.
2. **Registro de prospectos:** Se guardan en contactos del celular; no se registran como contacto persistente hasta que se concreta una venta. No existe seguimiento monitoreado.
3. **Cálculo y generación de cotizaciones:** Aunque existe una fórmula establecida basada en el **valor por metro lineal** (con redondeo posterior), en la práctica se calcula a mano por falta de agilidad en ventas "en caliente" (Excel solo se usa cuando hay tiempo).
4. **Seguimiento a cotizaciones:** Se realiza de forma manual, dependiendo de la memoria del encargado sobre a quién contactar y en qué etapa de negociación se encuentra.

### Etapa B: Cierre de Venta, Reglas Financieras y Paso a Producción
5. **Aprobación y anticipo:** El cliente paga un anticipo porcentual de la vitrina. La factura se elabora manualmente y se envía una foto al grupo de WhatsApp de facturación junto con el comprobante y el método de pago.
6. **Reglas comerciales y comisiones vigentes:**
   * **Piso mínimo de venta:** Ningún vendedor puede vender una vitrina por debajo del costo base calculado por metro lineal.
   * **Esquema de comisiones:** Se calcula sobre el **total vendido** según el origen del cliente:
     * **7%** si el cliente fue conseguido de forma autónoma por el vendedor.
     * **3.5%** si el cliente fue atendido directamente en el local.
7. **Notificación a taller:** Se envían los requerimientos por WhatsApp, describiendo la vitrina de forma verbal o escrita.
8. **Información técnica requerida para fabricar:**
   * Tipo de vitrina
   * Alto, Frente y Fondo
   * Ruedas (Sí/No)
   * Grosor del vidrio
   * Fecha de entrega
   * Observaciones

### Etapa C: Ejecución, Insumos, Entrega y Cierre Financiero
9. **Abastecimiento e insumos:** Se mantiene stock básico para fabricación diaria, pero las compras específicas se realizan bajo demanda cuando el **fabricante avisa por llamada o mensaje** que falta un insumo.
10. **Estado de fabricación:** Se consulta yendo físicamente al taller o preguntando al encargado por WhatsApp o llamada.
11. **Entrega y cobro de saldo:** Se gestiona directamente en la conversación con el cliente intentando recordar la fecha y hora pactadas. El cobro del saldo restante es responsabilidad del vendedor.
12. **Gastos operativos y caja menor:** No existe registro ni documentación de gastos diarios o de caja menor.
13. **Cambios, retrasos o garantías:** Se informa al gerente o vendedor encargado, quienes comunican la novedad al cliente y reagendan.

---

## 5. Inventario de Fricciones y Puntos de Dolor

* **Fragmentación de la información (Datos aislados):**
  * Fechas de entrega, medidas de vitrinas, facturas, saldos restantes, manejo de dinero, catálogo e inventario, clientes sin responder y cotizaciones sin seguimiento dispersos en chats o memoria individual.
* **Repetición de tareas (Trabajo manual innecesario):**
  * Redigitación constante de medidas de vitrinas, precios de venta, nombres/contactos de clientes, pagos/saldos pendientes y revisión manual de cotizaciones sin seguimiento.
* **Ceguera operativa y financiera (Falta de trazabilidad):**
  * Dificultad o imposibilidad de responder rápidamente:
    * *¿Cuánto nos deben (cartera pendiente)?*
    * *¿Cuántos pedidos están atrasados?*
    * *¿Cuánto vendimos este mes vs. lo cotizado?*
    * *¿Cuál fue el flujo de caja real (ingresos vs. insumos y caja menor)?*
    * *¿Cuánto costaron los insumos del mes?*
    * *¿Cuántos clientes se alcanzaron por cada plataforma y cuál fue el retorno de inversión en pauta?*
    * *¿Cuáles fueron las ventas por vendedor y su comisión correspondiente (7% vs. 3.5%)?*
    * *¿Qué clientes están pendientes de contactar?*

---

## 6. Matriz de Riesgos Operativos Materializados (Impacto en el Negocio)

| Riesgo Identificado | Causa Raíz Actual | Impacto Directo en la Empresa |
| :--- | :--- | :--- |
| **Fuga de clientes y ventas perdidas** | Demoras de hasta 3 días en cotizar y falta de recordatorios de seguimiento. | Alta caída en ventas en meses bajos ($8M-$9M COP) y desperdicio de inversión publicitaria. |
| **Pérdida de margen financiero** | Cálculos manuales "en caliente" y ausencia de registro de caja menor/insumos. | Riesgo de vender por debajo del metro lineal mínimo y desconocimiento de utilidad neta real. |
| **Retrasos y errores en fabricación** | Comunicación por notas de voz/chats dispersos y falta de alertas de stock. | Reprocesos de material, incumplimiento en fechas de entrega y desgaste con el cliente. |
| **Cartera sin cobrar o descontrolada** | Saldos pendientes gestionados de memoria por cada vendedor sin cruce contable. | Fugas de efectivo y desfase en el flujo de caja diario. |

---

## 7. Artefactos y Documentos Existentes (Insumos)
* [ ] Formato actual de cotización (Excel/Word/PDF).
* [ ] Fórmula establecida de cálculo por metro lineal y reglas de redondeo.