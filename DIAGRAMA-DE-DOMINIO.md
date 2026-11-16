# DIAGRAMA DE DOMINIO - CARIFER CRM

## 1. Propósito del Diagrama
Este diagrama representa los conceptos principales del dominio del negocio de **CARIFER CRM**, sus atributos esenciales y las reglas que rigen sus relaciones. El modelo es completamente independiente de tecnologías de implementación, motores de bases de datos o lenguajes de programación, enfocándose exclusivamente en la lógica operativa de gestión de inventario de calzado, cotizaciones, clientes y auditoría de usuarios.

---

## 2. Glosario de Notación UML Utilizada

Para la correcta lectura e interpretación de este diagrama, se emplean los siguientes elementos estándar del Lenguaje Unificado de Modelado (UML):

### A. Entidades y Atributos
* **Rectángulo (Clase Conceptual):** Representa un concepto o entidad clave dentro del negocio (ej. `Producto`, `Cotizacion`, `Cliente`).
* **Compartimento Superior:** Contiene el nombre de la entidad en singular y formato *PascalCase*.
* **Compartimento Inferior:** Lista los atributos propios que describen a la entidad en el mundo real.

### B. Tipos de Relaciones (Conectores)
* **Asociación Simple (`——`):** Línea continua que indica una relación estructural o de colaboración entre dos entidades independientes. Cada asociación incluye un verbo o frase descriptiva que permite leer la regla de negocio.
* **Composición (`◆——`):** Línea continua con un **rombo relleno** en uno de sus extremos. Representa una relación fuerte de *"Todo y sus Partes"*. El rombo señala a la entidad contenedora -el todo-. Si la entidad principal es eliminada, sus partes dependientes desaparecen con ella.
* **Asociación Reflexiva:** Relación de una entidad consigo misma. Se utiliza en `Usuario` para modelar la jerarquía administrativa mediante la cual un usuario con privilegios (Superadministrador) registra nuevas cuentas de usuario en el sistema.

### C. Multiplicidades
Indican el número mínimo y máximo de instancias de una entidad que pueden asociarse con una instancia de la entidad relacionada (`mínimo..máximo`):

| Símbolo | Lectura | Significado en el Dominio | Ejemplo en el Sistema |
| :---: | :--- | :--- | :--- |
| **`1`** | Uno y solo uno | **Obligatoriedad estricta.** Debe existir exactamente una instancia asociada (abreviatura de `1..1`). | Todo `Usuario` tiene asignado exactamente **1** `Rol`. |
| **`0..*`** | Cero a muchos | **Opcionalidad múltiple.** Una instancia puede no tener elementos asociados inicialmente (`0`), o puede relacionarse con múltiples elementos (`*`). | Un `Producto` puede estar incluido en **0** cotizaciones (si es nuevo) o en **muchas** (`*`). |
| **`1..*`** | Uno a muchos | **Obligatoriedad múltiple.** Debe existir como mínimo una instancia asociada (`1`), pudiendo escalar a múltiples (`*`). | Una `Cotizacion` debe contener al menos **1** `DetalleCotizacion` (sin cotizaciones vacías) |

---

## 3. Reglas de Negocio Modeladas

1. **Control de Acceso y Jerarquía (`Rol` - `Usuario`):** La identidad del personal se separa de sus permisos mediante la entidad `Rol`, permitiendo la reasignación dinámica de privilegios sin perder el historial operativo del usuario.
2. **Independencia del `Cliente`:** El cliente se modela como una entidad autónoma para evitar duplicidad de información y garantizar integridad cuando un mismo comprador solicita múltiples cotizaciones a lo largo del tiempo.
3. **Cotizaciones Multi-Producto (`Cotizacion` - `DetalleCotizacion`):** Mediante composición, una cotización actúa como cabecera general (`codigoCotizacion`, `precioTotal`, `estado`) y se desglosa en uno o más detalles que vinculan cada referencia de calzado (`Producto`), su cantidad y precio unitario.
4. **Trazabilidad y Auditoría (`HistorialProducto`, `HistorialCotizacion`, `LogEliminacionProducto`):**
   * Toda creación o modificación sobre productos y cotizaciones genera un registro de historial vinculado explícitamente al `Usuario` ejecutor.
   * Cuando un producto es eliminado del catálogo activo, su historial previo se preserva de forma independiente en `LogEliminacionProducto` asociado al administrador responsable, garantizando auditoría permanente.

<img width="936" height="1155" alt="DD01" src="https://github.com/user-attachments/assets/1d938ede-21ad-4a7c-a67d-db533df34bd3" />
