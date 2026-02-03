# 📦 Sistema de Gestión de Inventario – Pañol Agroindustrial

## 📌 Contexto
Sistema desarrollado para la gestión de inventario de un pañol en una empresa
agroindustrial dedicada a la producción frutícola (Agrocomercial Quillota / Propal).

El pañol administra insumos como mallas, etiquetas, films, cajas, PLU y materiales
de apoyo a producción y embalaje.

---

## 🎯 Problema
- Control manual del inventario mediante planillas
- Falta de trazabilidad de entradas y salidas
- Riesgo de quiebres de stock
- Dificultad para identificar mermas y necesidades de reposición

---

## ✅ Solución
Sistema desarrollado en **Visual Basic .NET (consola)** que permite:

- Gestión de inventario persistente mediante archivos CSV
- Registro de movimientos (ENTRADA, SALIDA, DEVOLUCIÓN, MERMA)
- Actualización automática de stock
- Control de stock mínimo
- Generación automática de reporte de reposición
- Integración directa con Excel mediante Power Query

---

## 🧩 Arquitectura del sistema
El sistema está organizado en capas simples:

### 📁 Modelos
- `ItemInventario`: estructura de cada material
- `MovimientoInventario`: estructura de los movimientos (kardex)

### 📁 Servicios
- `InventarioService`: carga, guardado y registro de datos

### 📁 Aplicación
- `Program.vb`: menú, validaciones y flujo principal

La persistencia se realiza mediante archivos CSV, permitiendo integración directa
con E
