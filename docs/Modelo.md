# Modelo de Datos Relacional – SIERMA (Sprint 0)

Diseño normalizado en Tercera Forma Normal (3FN) correspondiente a la historia **HU-S0.2 (`SIERMA-10`)**, abarcando los módulos funcionales (**MF1–MF5**) y no funcionales (**MNF1–MNF2**).

## 1. Diagrama Entidad-Relación (DER)
<img width="5099" height="4617" alt="Modelo ERE" src="https://github.com/user-attachments/assets/e9946684-9400-4624-a33b-32b5113017c7" />

## 2. Especificación Relacional: Claves, Cardinalidades y Restricciones

| Módulo | Tabla | Clave Primaria (PK) | Claves Foráneas (FK) y Cardinalidad | Restricciones de Dominio (`UNIQUE` / `CHECK`) |
| :--- | :--- | :--- | :--- | :--- |
| **MF1** | `Configuracion_Taller` | `id_config` | Ninguna (entidad de configuración global única) | `UNIQUE (cif)`, `CHECK (iva_defecto > 0 AND iva_defecto <= 100)`, `CHECK (hora_cierre > hora_apertura)` |
| **MF2** | `Clientes` | `id_cliente` | Ninguna | `UNIQUE (dni_nif)` |
| **MF2** | `Marcas_Modelos` | `id_marca_modelo` | Ninguna | `UNIQUE (marca, modelo)`, `CHECK (tipo_vehiculo IN ('Coche', 'Motocicleta'))` |
| **MF2** | `Vehiculos` | `id_vehiculo` | `id_cliente` → `Clientes` (N:1)<br>`id_marca_modelo` → `Marcas_Modelos` (N:1) | `UNIQUE (matricula)`, `UNIQUE (bastidor_vin)`, `CHECK (kilometraje >= 0)` |
| **MF3** | `Especialidades` | `id_especialidad` | Ninguna | `UNIQUE (nombre)` |
| **MF3** | `Empleados` | `id_empleado` | `id_especialidad` → `Especialidades` (N:1) | `UNIQUE (dni)` |
| **MF3** | `Recursos_Fisicos` | `id_recurso` | Ninguna | `UNIQUE (nombre)`, `CHECK (estado IN ('Disponible', 'Ocupado', 'Mantenimiento'))` |
| **MF4** | `Citas` | `id_cita` | `id_cliente` → `Clientes` (N:1)<br>`id_vehiculo` → `Vehiculos` (N:1)<br>`id_empleado` → `Empleados` (N:1)<br>`id_recurso` → `Recursos_Fisicos` (N:1) | `CHECK (fecha_hora_fin > fecha_hora_inicio)`, `CHECK (estado IN ('Programada', 'Confirmada', 'Completada', 'Expirada - No Presentado', 'Cancelada'))` |
| **MF4** | `Ordenes_Trabajo` | `id_orden` | `id_cita` → `Citas` (0..1:1, nullable)<br>`id_vehiculo` → `Vehiculos` (N:1)<br>`id_empleado` → `Empleados` (N:1)<br>`id_recurso` → `Recursos_Fisicos` (N:1) | `CHECK (estado IN ('Pendiente', 'En Curso', 'Finalizada', 'Entregada'))` |
| **MF4** | `Detalle_Orden_Trabajo` | `id_detalle_ot` | `id_orden` → `Ordenes_Trabajo` (N:1)<br>`id_repuesto` → `Repuestos` (N:1, nullable si es mano de obra) | `CHECK (cantidad > 0)`, `CHECK (precio_unitario > 0)` |
| **MF5** | `Categorias_Repuestos` | `id_categoria` | Ninguna | `UNIQUE (nombre)` |
| **MF5** | `Proveedores` | `id_proveedor` | Ninguna | `UNIQUE (cif)` |
| **MF5** | `Repuestos` | `id_repuesto` | `id_categoria` → `Categorias_Repuestos` (N:1)<br>`id_proveedor_preferente` → `Proveedores` (N:1) | `UNIQUE (codigo_sku)`, `CHECK (precio_unitario > 0)`, `CHECK (stock_actual >= 0)`, `CHECK (stock_minimo >= 0)`, `CHECK (stock_maximo > stock_minimo)` |
| **MF5** | `Pedidos_Reposicion` | `id_pedido` | `id_proveedor` → `Proveedores` (N:1)<br>`id_usuario_creador` → `Usuarios` (N:0..1, nullable en disparo autónomo) | `CHECK (origen IN ('Automatico', 'Manual'))`, `CHECK (estado IN ('Generado Automáticamente', 'Borrador Manual', 'Emitido a Proveedor', 'Recibido', 'Cancelado'))` |
| **MF5** | `Detalle_Pedido_Reposicion` | `id_detalle_pedido` | `id_pedido` → `Pedidos_Reposicion` (N:1)<br>`id_repuesto` → `Repuestos` (N:1) | `CHECK (cantidad > 0)`, `CHECK (precio_unitario > 0)` |
| **MNF1** | `Roles` | `id_rol` | Ninguna | `UNIQUE (nombre)`, `CHECK (nombre IN ('Administrador', 'Recepcionista', 'Jefe de Taller', 'Mecánico'))` |
| **MNF1** | `Permisos_Rol` | `id_permiso` | `id_rol` → `Roles` (N:1) | `UNIQUE (id_rol, modulo)` (sustenta la salida Matriz de permisos por rol activo) |
| **MNF1** | `Usuarios` | `id_usuario` | `id_rol` → `Roles` (N:1)<br>`id_empleado` → `Empleados` (0..1:1, nullable) | `UNIQUE (nombre_usuario)`, `UNIQUE (email)` |
| **MNF2** | `Auditoria_Logs` | `id_log` | `id_usuario` → `Usuarios` (N:0..1, nullable para eventos automáticos del motor) | `CHECK (tipo_operacion IN ('LOGIN_OK', 'LOGIN_FAIL', 'INSERT', 'UPDATE', 'DELETE', 'PROCESO_AUTO'))` |

## 3. Validación del Modelo

* **Cobertura funcional y de datos fijos:** Soporta los 15 CRUDs definidos en el alcance global, la carga de datos fijos de MF2, MF3 y MF4 en el Sprint 1 y el disparo transaccional desde `Detalle_Orden_Trabajo` hacia `Repuestos`, `Pedidos_Reposicion`, `Detalle_Pedido_Reposicion` y `Auditoria_Logs`.
* **Integridad referencial:** Todas las claves foráneas apuntan a claves primarias del mismo tipo (`INT`) con `ON DELETE NO ACTION` para evitar borrados en cascada de categorías o proveedores con registros vinculados.
* **Reglas de negocio en base de datos:** Garantiza `stock_maximo > stock_minimo`, precios estrictamente positivos, stocks no negativos y el estado `"Generado Automáticamente"` en pedidos de reposición.
