# WashFlow: historias de usuario

> **Estado:** borrador para revisión y aprobación de los dos integrantes.
> **Formato:** *Como [rol], quiero [acción] para [beneficio].*

## Roles

| Rol | Quién es |
|---|---|
| **Administrador** | Dueño o encargado del lavadero. Configura el sistema y revisa el dinero. |
| **Operario** | Empleado que atiende vehículos y registra el trabajo del día. |

## Resumen

| # | Historia | Prioridad | ¿Etapa 1? |
|---|---|---|---|
| HU-01 | Administrar el catálogo de servicios y precios | Alta | Sí |
| HU-02 | Administrar empleados | Media | Sí |
| HU-03 | Registrar clientes y vehículos | Alta | Sí |
| HU-04 | Registrar un servicio (crear orden) | Alta | Sí |
| HU-05 | Ver las órdenes del día | Alta | Sí |
| HU-06 | Cambiar el estado de una orden | Alta | Sí |
| HU-07 | Registrar el pago de una orden | Alta | Sí |
| HU-08 | Hacer el cierre de caja del día | Alta | Sí |
| HU-09 | Consultar el historial de un cliente o vehículo | Media | No |
| HU-10 | Ver un reporte de ventas | Baja | No |

**Criterio para la etapa 1:** entra todo lo necesario para completar el ciclo básico *registrar servicio → seguir la orden → cobrar → cerrar caja*. El historial y los reportes quedan para una etapa posterior.

---

## Historias de la etapa 1

### HU-01: Administrar el catálogo de servicios y precios
**Prioridad:** Alta

**Como** administrador, **quiero** crear, editar y desactivar los servicios con su precio **para** que los operarios solo elijan servicios vigentes y con el precio correcto.

**Criterios de aceptación**
- [ ] Puedo crear un servicio con nombre y precio.
- [ ] Puedo editar el precio sin que cambie el valor de las órdenes ya registradas.
- [ ] Puedo desactivar un servicio y deja de aparecer al registrar nuevas órdenes.

---

### HU-02: Administrar empleados
**Prioridad:** Media

**Como** administrador, **quiero** registrar y desactivar empleados **para** poder asignarles órdenes y saber quién hizo cada trabajo.

**Criterios de aceptación**
- [ ] Puedo crear un empleado con su nombre.
- [ ] Puedo desactivar un empleado y deja de aparecer para asignar, pero se conserva en las órdenes anteriores.

---

### HU-03: Registrar clientes y vehículos
**Prioridad:** Alta

**Como** operario, **quiero** buscar un vehículo por su placa y, si no existe, registrarlo junto con su cliente **para** no volver a escribir los datos en cada visita.

**Criterios de aceptación**
- [ ] Al escribir una placa se muestra el vehículo y su cliente si ya existen.
- [ ] Si la placa no existe, puedo crear el vehículo y su cliente en la misma pantalla.
- [ ] No pueden existir dos vehículos con la misma placa.

---

### HU-04: Registrar un servicio (crear una orden)
**Prioridad:** Alta

**Como** operario, **quiero** registrar un servicio para un vehículo, eligiendo uno o varios servicios y al empleado responsable, **para** dejar constancia del trabajo y su valor desde que el vehículo ingresa.

**Criterios de aceptación**
- [ ] Puedo crear una orden con un vehículo, uno o más servicios y un empleado asignado.
- [ ] El total se calcula automáticamente con los precios vigentes.
- [ ] La orden nace en estado *Pendiente*.
- [ ] El flujo se completa en pocos toques desde el celular.

---

### HU-05: Ver las órdenes del día
**Prioridad:** Alta

**Como** operario, **quiero** ver la lista de órdenes de hoy con su estado **para** saber qué vehículos faltan por atender y cuáles ya se pueden cobrar.

**Criterios de aceptación**
- [ ] La lista muestra placa, servicio(s), empleado, estado y total de cada orden.
- [ ] Puedo filtrar por estado.
- [ ] Por defecto se muestran las órdenes de hoy.

---

### HU-06: Cambiar el estado de una orden
**Prioridad:** Alta

**Como** operario, **quiero** cambiar el estado de una orden **para** reflejar en qué punto del proceso está cada vehículo.

**Criterios de aceptación**
- [ ] Una orden pasa por los estados *Pendiente → En proceso → Terminada → Pagada*.
- [ ] Una orden solo avanza en ese orden (no se salta pasos).
- [ ] Se puede cancelar una orden que aún no está pagada.

---

### HU-07: Registrar el pago de una orden
**Prioridad:** Alta

**Como** operario, **quiero** registrar el pago de una orden terminada con su método de pago **para** cerrar el servicio y que el dinero quede contabilizado.

**Criterios de aceptación**
- [ ] Puedo registrar un pago con monto y método (efectivo, transferencia u otro).
- [ ] Al registrar el pago completo, la orden pasa a *Pagada*.
- [ ] No se puede cobrar una orden cancelada.

---

### HU-08: Hacer el cierre de caja del día
**Prioridad:** Alta

**Como** administrador, **quiero** ver el resumen del día y confirmar el cierre de caja **para** saber cuánto se vendió y cuadrar el dinero con lo que hay en caja.

**Criterios de aceptación**
- [ ] Veo el total del día por método de pago y el número de servicios realizados.
- [ ] Puedo comparar el total esperado contra el dinero contado.
- [ ] Al confirmar el cierre, queda registrado con su fecha.

---

## Historias para una etapa posterior

### HU-09: Consultar el historial de un cliente o vehículo
**Prioridad:** Media

**Como** administrador, **quiero** ver los servicios anteriores de un cliente o vehículo **para** conocer su frecuencia y atenderlo mejor.

**Criterios de aceptación**
- [ ] Al buscar por placa veo las órdenes anteriores con fecha, servicios y total.
- [ ] El historial está ordenado de lo más reciente a lo más antiguo.

---

### HU-10: Ver un reporte de ventas
**Prioridad:** Baja

**Como** administrador, **quiero** ver las ventas por día o por semana **para** entender cómo va el negocio.

**Criterios de aceptación**
- [ ] Puedo elegir un rango de fechas.
- [ ] Veo el total vendido y el número de servicios en ese rango.

---
