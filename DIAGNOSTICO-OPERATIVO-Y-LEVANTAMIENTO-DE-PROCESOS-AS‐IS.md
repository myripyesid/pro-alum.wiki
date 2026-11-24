# Manual de Procesos Estandarizados (TO-BE) y Reglas de Negocio

**Proyecto:** Sistema de Gestión Operativa y Comercial  
**Autor:** Marbin Yesid Rivera Ciro  
**Fecha:** 24/11/2026  
**Versión:** 1.0 (Especificación Funcional de Procesos)  

---

## 1. Propósito del Documento (Entregable 1.2)
Este documento define el modelo operativo objetivo (*TO-BE*) que regirá la operación comercial, financiera y de fabricación a través de la aplicación. Establece un flujo único y obligatorio para eliminar la fragmentación de información, garantizar tiempos de respuesta inmediatos en cotizaciones y asegurar la trazabilidad total de pedidos y flujo de caja.

---

## 2. Flujo Operativo Estandarizado (TO-BE)

### Etapa A: Captación y Cotización Express ("En Caliente")
1. **Registro Único de Prospecto (Lead):** Todo cliente potencial que contacte por WhatsApp (Gerente, Vendedor, Admin), Instagram o punto físico debe registrarse inmediatamente en la aplicación antes de cotizar.
   * *Campos mínimos:* Nombre/Empresa, Teléfono, Canal de contacto (`WhatsApp`, `Instagram`, `Local`, `Referido`), **Origen Comercial** (`Autónomo` vs. `Local`) y Vendedor asignado.
2. **Cotizador Paramétrico por Metro Lineal:** Para eliminar los cálculos manuales y demoras de hasta 3 días, el vendedor ingresa únicamente las especificaciones técnicas de la vitrina (`Tipo`, `Alto`, `Frente`, `Fondo`, `Grosor de vidrio`, `Ruedas`, `Observaciones`).
   * El sistema ejecuta automáticamente la fórmula de metro lineal y redondeo, bloqueando cualquier precio por debajo del **piso mínimo permitido**.
   * Genera un **PDF estandarizado** listo para compartir por WhatsApp en menos de 2 minutos.
3. **Cola de Seguimiento Automático:** Toda cotización enviada entra en seguimiento activo con recordatorios automáticos a las **48 horas** si no ha cambiado de estado, atacando la caída de ventas en meses bajos.

### Etapa B: Cierre de Venta y Orden de Producción
4. **Conversión a Pedido y Registro de Anticipo:** Cuando el cliente aprueba, la cotización se convierte en Pedido heredando todos los datos técnicos. Para pasar a fabricación, el vendedor debe registrar:
   * Monto del anticipo recibido, método de pago y foto del comprobante.
   * Fecha compromiso de entrega.
5. **Orden de Producción Digital (Vista Taller):** Al validarse el anticipo, el pedido aparece automáticamente en la pantalla del **Fabricante** mostrando únicamente la ficha técnica limpia y la fecha límite, eliminando notas de voz dispersas.
6. **Alerta de Insumos:** El fabricante dispone de un botón rápido de *"Solicitar Insumo / Faltante"* dentro de su vista que notifica inmediatamente al Gerente y al Administrador, dejando trazabilidad de qué se pidió y cuándo.

### Etapa C: Ejecución, Entrega, Caja Menor y Cierre
7. **Actualización de Estado en Taller:** El fabricante cambia el estado del pedido con un clic (`EN_PRODUCCION` $\rightarrow$ `LISTO_ENTREGA`), eliminando los tiempos muertos de 30-60 minutos consultando avances.
8. **Despacho y Liquidación de Saldo:** Al estar listo, el vendedor coordina la entrega y registra el pago del saldo restante (con comprobante). El sistema cierra el pedido únicamente cuando el saldo pendiente es `$0`.
9. **Registro de Egresos y Caja Menor:** Todo gasto operativo diario (domicilios, compras urgentes, caja menor e insumos) se registra en el módulo de movimientos financieros con categoría, monto y soporte fotográfico para garantizar el cuadre de caja real.

```mermaid
flowchart TD
    A[Lead / Prospecto] -->|Registro + Origen Comercial| B(Cotizador Metro Lineal)
    B -->|Valida Piso Mínimo + PDF| C{¿Cliente Aprueba?}
    C -->|Pendiente| D[Alerta Seguimiento 48h]
    D --> C
    C -->|Sí + Comprobante Anticipo| E[Orden de Producción Digital]
    E -->|Vista Técnica Taller| F[Fabricación]
    F -.->|Alerta Faltante| I[Solicitud de Insumos]
    F -->|Terminada| G[Lista para Entrega]
    G -->|Entrega + Cobro Saldo 100%| H([Pedido Cerrado & Comisión Causada])