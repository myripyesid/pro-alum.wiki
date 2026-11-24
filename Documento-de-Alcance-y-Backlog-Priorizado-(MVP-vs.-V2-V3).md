
**Proyecto:** Sistema de Gestión Operativa y Comercial  
**Autor:** Marbin Yesid Rivera Ciro  
**Fecha:** 24/11/2026  
**Versión:** 1.0 (Definición de Alcance Incremental)  

---

## 1. Propósito y Estrategia de Entrega Incremental
Para evitar retrasos en la salida a producción, sobre-ingeniería y resistencia al cambio por parte del equipo operativo, el desarrollo del sistema se divide en **tres versiones incrementales**. 

* **V1 (MVP - Núcleo Comercial y Taller):** Ataca inmediatamente la fuga de prospectos, los tiempos muertos de hasta 3 días en cotización y la falta de visibilidad sobre el estado de los pedidos en fabricación.
* **V2 (Operación Financiera, Caja Menor e Insumos):** Cierra las fugas de efectivo mediante el control de saldos pendientes, gastos diarios, alertas automáticas de seguimiento y abastecimiento de taller.
* **V3 (Inteligencia de Negocio y Analítica):** Consolida indicadores gerenciales en tiempo real para estabilizar el volumen de ventas mensuales y medir el retorno de inversión.

---

## 2. Alcance de la Versión 1 (MVP - Producto Mínimo Viable)

### Épica 1: Autenticación y Control de Acceso (RBAC)
* **HU-01 (Inicio de sesión móvil):** Como usuario del sistema, quiero iniciar sesión desde mi celular con mis credenciales para acceder rápidamente a mis funciones sin fricción.
  * *Criterios de aceptación:* Sesión persistente segura (JWT); interfaz adaptada a pantallas móviles (*Mobile-First*).
* **HU-02 (Restricción por rol):** Como administrador, quiero que cada usuario acceda únicamente a las vistas y acciones permitidas según su rol (`Gerente`, `Administrador`, `Vendedor`, `Fabricante`).
  * *Criterios de aceptación:* El `Fabricante` no visualiza precios, márgenes ni comisiones; el `Vendedor` no puede aprobar cotizaciones por debajo del piso mínimo.

### Épica 2: Gestión Centralizada de Clientes y Leads
* **HU-03 (Registro rápido de prospecto):** Como vendedor o gerente, quiero registrar un cliente potencial desde mi celular en menos de 30 segundos indicando su canal de contacto (`WhatsApp`, `Instagram`, `Local`, `Referido`) y su origen comercial (`Autónomo` vs. `Local`).
  * *Criterios de aceptación:* Validación de número de teléfono para evitar clientes duplicados; asignación automática de porcentaje de comisión base (7% Autónomo / 3.5% Local).
* **HU-04 (Historial unificado por cliente):** Como usuario comercial, quiero consultar todas las cotizaciones y pedidos asociados a un cliente en un solo lugar para evitar buscar en múltiples chats de WhatsApp.

### Épica 3: Cotizador Paramétrico Express
* **HU-05 (Cálculo automático por metro lineal):** Como vendedor, quiero ingresar las especificaciones técnicas de una vitrina (`Tipo`, `Alto`, `Frente`, `Fondo`, `Grosor de vidrio`, `Ruedas`, `Observaciones`) y que el sistema calcule automáticamente el precio de venta aplicando la fórmula de metro lineal y el redondeo vigente.
  * *Criterios de aceptación:* El sistema bloquea el guardado si el precio final es inferior al costo mínimo permitido por metro lineal (salvo autorización de rol `Gerente`).
* **HU-06 (Generación y envío de PDF en caliente):** Como vendedor, quiero generar un PDF profesional de la cotización con un toque y compartirlo directamente por WhatsApp al cliente en menos de 2 minutos.

### Épica 4: Gestión de Pedidos y Máquina de Estados
* **HU-07 (Conversión de cotización a pedido con anticipo):** Como vendedor, quiero convertir una cotización aprobada en pedido registrando el valor del anticipo, método de pago, fecha compromiso de entrega y adjuntando la foto del comprobante.
  * *Criterios de aceptación:* El pedido no pasa a estado `EN_PRODUCCION` si falta el comprobante o si el anticipo es `$0`; el saldo pendiente se calcula automáticamente.
* **HU-08 (Tablero visual de estado de pedidos):** Como gerente o vendedor, quiero filtrar y ver en tiempo real en qué estado está cada pedido (`COTIZADO`, `PENDIENTE_ANTICIPO`, `EN_PRODUCCION`, `LISTO_ENTREGA`, `ENTREGADO_SALDO_PENDIENTE`, `CERRADO`) sin tener que llamar al taller.
* **HU-09 (Vista técnica limpia para taller):** Como fabricante, quiero ver mi cola de pedidos activos únicamente con las medidas, especificaciones técnicas, observaciones y fecha límite de entrega, y marcar con un botón cuando una vitrina está `LISTO_ENTREGA`.
* **HU-10 (Registro de novedades y anulaciones):** Como gerente o administrador, quiero marcar un pedido como `EN_NOVEDAD` o `CANCELADO` registrando un motivo obligatorio para mantener trazabilidad de cambios o retrasos.

---

## 3. Alcance de la Versión 2 (Control Financiero, Caja e Insumos)

### Épica 5: Cartera, Caja Menor y Comisiones
* **HU-11 (Registro de abonos y liquidación de saldo):** Como vendedor o gerente, quiero registrar pagos parciales o el pago final contra entrega adjuntando el comprobante hasta llevar el saldo pendiente a `$0` para cerrar el pedido.
* **HU-12 (Registro de gastos operativos y caja menor):** Como miembro del equipo autorizado, quiero registrar gastos diarios (fletes, compras urgentes, caja menor) indicando categoría, monto y foto de factura/recibo.
* **HU-13 (Liquidación automática de comisiones):** Como administrador o gerente, quiero visualizar el reporte mensual de ventas cerradas por vendedor con el cálculo exacto de su comisión (7% vs. 3.5%).

### Épica 6: Automatización de Seguimiento y Abastecimiento
* **HU-14 (Alertas de seguimiento comercial 48h):** Como vendedor, quiero recibir alertas visuales de las cotizaciones que llevan más de 48 horas sin respuesta para contactar al cliente a tiempo y evitar pérdida de ventas.
* **HU-15 (Solicitud digital de insumos desde taller):** Como fabricante, quiero reportar mediante un botón rápido qué insumo está por agotarse para notificar al gerente y al administrador y registrar posteriormente el costo de compra.

---

## 4. Alcance de la Versión 3 (Analítica y Control Gerencial)

### Épica 7: Dashboard Ejecutivo y KPIs
* **HU-16 (Tablero de flujo de caja y utilidad real):** Como gerente o administrador, quiero ver en tiempo real los ingresos recaudados vs. egresos (insumos, caja menor y comisiones) del mes en curso.
* **HU-17 (Métricas de conversión y retorno por canal):** Como gerente, quiero visualizar cuántos prospectos llegan por cada plataforma (`Instagram`, `WhatsApp`, `Local`), qué porcentaje se convierte en venta real y el ranking de desempeño por vendedor.
* **HU-18 (Monitor de cumplimiento de entregas):** Como gerente, quiero identificar rápidamente pedidos próximos a vencer o atrasados y los tiempos promedio de fabricación.

---

## 5. Exclusiones Explícitas (Fuera de Alcance Inicial)
Para proteger los tiempos de entrega y la simplicidad operativa, quedan explícitamente fuera del alcance de las versiones V1, V2 y V3:
* Facturación electrónica DIAN directa (se mantiene el flujo actual de soporte/facturación externa).
* Contabilidad fiscal compleja o cálculo automatizado de deducciones legales de nómina (solo se reportan comisiones comerciales).
* App nativa publicada en Google Play Store o Apple App Store (se distribuye como PWA instalable directamente desde navegador).