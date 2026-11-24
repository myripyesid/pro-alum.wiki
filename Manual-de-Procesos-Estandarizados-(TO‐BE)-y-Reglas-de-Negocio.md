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

```

---

## 3. Especificación de Máquina de Estados del Pedido (Entregable 1.3)

Ningún registro podrá transicionar de estado sin cumplir las reglas de validación (guardas) definidas a continuación:

| Estado Actual | Acción / Evento | Nuevo Estado | Rol Autorizado | Condiciones Obligatorias (Validaciones Backend) |
| --- | --- | --- | --- | --- |
| *(Inicio)* | Generar cotización | `COTIZADO` | Vendedor, Gerente, Admin | Cliente creado + Parámetros técnicos completos + `Precio_Venta >= Precio_Minimo_ML`. |
| `COTIZADO` | Cliente confirma compra | `PENDIENTE_ANTICIPO` | Vendedor, Gerente, Admin | Fecha compromiso de entrega definida. |
| `PENDIENTE_ANTICIPO` | Registrar pago inicial | `EN_PRODUCCION` | Vendedor, Gerente, Admin | `Anticipo > 0` + Método de pago + Imagen de comprobante adjunta. |
| `EN_PRODUCCION` | Finalizar fabricación | `LISTO_ENTREGA` | Fabricante, Gerente, Admin | Confirmación de fabricación terminada. |
| `LISTO_ENTREGA` | Entregar con saldo pendiente | `ENTREGADO_SALDO_PENDIENTE` | Vendedor, Gerente, Admin | Fecha/hora de entrega registrada y `Saldo_Pendiente > 0` (autorizado). |
| `LISTO_ENTREGA` / `ENTREGADO_SALDO_PENDIENTE` | Registrar pago total | `CERRADO` | Vendedor, Gerente, Admin | `Saldo_Pendiente == 0` y comprobante de pago final adjunto. |
| *(Cualquier estado activo)* | Reportar novedad / Anular | `EN_NOVEDAD` / `CANCELADO` | Gerente, Admin | Observación obligatoria explicando el motivo (retraso, cambio o anulación). |

---

## 4. Reglas de Cálculo, Precios y Comisiones (Entregable 1.4)

### 4.1 Cálculo de Cotización y Piso Mínimo

* **Base de cálculo:** Se calcula mediante la fórmula parametrizada de **metro lineal** según el tipo de vitrina, dimensiones (`Alto`, `Frente`, `Fondo`), grosor de vidrio y adicionales (`Ruedas`), aplicando la regla de redondeo establecida por la empresa.
* **Bloqueo de margen (Piso Mínimo):** El sistema calculará el `Valor_Base_Minimo` (costo metro lineal). Los usuarios con rol `Vendedor` **no pueden** guardar ni emitir cotizaciones con un precio final inferior a dicho piso mínimo. Solo el rol `Gerente` puede autorizar excepciones.

### 4.2 Cálculo de Comisiones Comerciales

Las comisiones se calculan automáticamente sobre el **Valor Total Vendido** (sin incluir fletes/domicilios si aplican por separado) según el atributo `origen_lead` registrado al crear el cliente/oportunidad:

| Origen del Cliente (`origen_lead`) | Porcentaje de Comisión | Regla de Causación |
| --- | --- | --- |
| **Autónomo** (Prospección propia, redes gestionadas por el vendedor, referidos propios) | **7.0%** | Se pre-calcula al pasar a `EN_PRODUCCION` y se consolida para pago al llegar a `CERRADO` (100% recaudado). |
| **Punto Físico / Local** (Cliente atendido directamente en sala de ventas o canal institucional) | **3.5%** | Se pre-calcula al pasar a `EN_PRODUCCION` y se consolida para pago al llegar a `CERRADO` (100% recaudado). |

### 4.3 Trazabilidad Financiera (Flujo de Caja)

* **Ingresos:** Todo abono o pago de saldo exige monto, fecha, cuenta destino (`Efectivo`, `Nequi`, `Bancolombia`, etc.) y foto de soporte.
* **Egresos:** Registro obligatorio de compras de insumos y gastos de caja menor para calcular utilidad operativa real (`Ingresos Recaudados - Insumos - Caja Menor - Comisiones`).

---

## 5. Matriz de Roles, Permisos y Visibilidad (Entregable 1.5)

Para la fase inicial del sistema, se establecen **4 perfiles operativos** con reglas estrictas de acceso a datos:

| Módulo / Capacidad | Gerente | Administrador / Dev | Vendedor | Fabricante |
| --- | --- | --- | --- | --- |
| **Gestión de Clientes y Leads** | Ver / Crear / Editar | Ver / Crear / Editar | Ver / Crear / Editar | Sin acceso |
| **Cotizador y Piso Mínimo** | Crear / Editar / Autorizar bajo piso | Crear / Editar / Configurar fórmulas | Crear / Editar (bloqueado bajo piso) | Sin acceso |
| **Visibilidad de Ventas y Desempeño** | Ve todo el equipo y métricas globales | Ve todo el equipo y métricas globales | **Ve el desempeño de todos los vendedores** (transparencia inicial) | Sin acceso a precios ni ventas |
| **Pedidos y Máquina de Estados** | Acceso total a todos los estados | Acceso total a todos los estados | Avanza estados comerciales y de entrega | Solo ve ficha técnica, fecha entrega y avanza a `LISTO_ENTREGA` |
| **Pagos, Abonos y Comisiones** | Ver / Registrar / Aprobar | Ver / Registrar / Auditar | Registrar abonos y ver sus comisiones | Sin acceso |
| **Insumos y Caja Menor** | Ver / Registrar / Aprobar | Ver / Registrar / Gestionar inventario | Registrar gastos de caja menor propios (con soporte) | Solo botón de alerta de insumos faltantes |
| **Dashboard Financiero y KPIs** | Acceso total | Acceso total | Solo métricas comerciales y ranking | Sin acceso |

```

---



