### `DA-01`: Diagrama de Actividades - Registrar Administrador

* **Caso de Uso Relacionado:** `CU-01`: Registro Administrador
* **Actores Involucrados:** Superadministrador



**Descripción del Flujo:**

1. **Inicio:** El Superadministrador ingresa al panel de gestión de usuarios y roles y selecciona el registro de administrador.
2. **Formulario:** Completa el formulario de registro y decide la acción a realizar:
   * **Cancela (Excepción 1.b):** Finaliza el proceso.
   * **Confirma y Envía:** Pasa al procesamiento de datos y verificación de unicidad.
3. **Validación del Sistema:** El sistema evalúa si el nombre se encuentra duplicado:
   * **Sí (Excepción 1.a):** Retorna al actor para corregir el nombre duplicado y reenviar el formulario.
   * **No (Flujo Normal):** El sistema almacena los datos en la base de datos, muestra en pantalla el nuevo usuario y finaliza el proceso.