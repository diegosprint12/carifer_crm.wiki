## GESTIÓN DE USUARIOS
### `DA-01`: Registrar Administrador

* **Caso de Uso Relacionado:** `CU-01`: Registro Administrador
* **Actores Involucrados:** Superadministrador
<img width="477" height="1711" alt="DA01" src="https://github.com/user-attachments/assets/7cb143bf-f968-4d0a-8b10-60f9c1fff9da" />



**Descripción del Flujo:**

1. **Inicio:** El Superadministrador ingresa al panel de gestión de usuarios y roles y selecciona el registro de administrador.
2. **Formulario:** Completa el formulario de registro y decide la acción a realizar:
   * **Cancela (Excepción 1.b):** Finaliza el proceso.
   * **Confirma y Envía:** Pasa al procesamiento de datos y verificación de unicidad.
3. **Validación del Sistema:** El sistema evalúa si el nombre se encuentra duplicado:
   * **Sí (Excepción 1.a):** Retorna al actor para corregir el nombre duplicado y reenviar el formulario.
   * **No (Flujo Normal):** El sistema almacena los datos en la base de datos, muestra en pantalla el nuevo usuario y finaliza el proceso.

### `DA-02`: Registrar Empleado

* **Caso de Uso Relacionado:** `CU-02`: Registro Empleado
* **Actores Involucrados:** Superadministrador / Administrador

<img width="477" height="1754" alt="DA02" src="https://github.com/user-attachments/assets/8eebb6b7-99c3-4527-a9d1-840a92f8cb67" />


**Descripción del Flujo:**

1. **Inicio:** El Superadministrador o Administrador ingresa al panel de gestión de usuarios y roles y selecciona el registro de Empleado.
2. **Formulario:** Completa el formulario de registro del empleado y decide la acción a realizar:
   * **Cancela(Excepción 1.b):** Finaliza el proceso.
   * **Confirma y Envía:** Pasa al procesamiento de datos y verificación de unicidad.
3. **Validación del Sistema:** El sistema evalúa si el nombre se encuentra duplicado:
   * **Sí (Excepción 1.a):** Retorna al actor para corregir el nombre duplicado y volver a completar el formulario.
   * **No (Flujo Normal):** El sistema almacena los datos en la base de datos, muestra en pantalla al nuevo usuario tipo Empleado y finaliza el proceso.

### `DA-03`: Modificar de Roles

* **Caso de Uso Relacionado:** `CU-03`: Modificación de Roles
* **Actores Involucrados:** Superadministrador

![DA-03 Modificación de Roles](

**Descripción del Flujo:**

1. **Inicio:** El Superadministrador ingresa al panel de gestión de usuarios y roles y selecciona un usuario para modificar[cite: 7].
2. **Acción:** Cambia el rol según convenga y decide la acción a realizar en el punto de decisión[cite: 7]:
   * **Cancela / Excepción 1.a:** Finaliza el proceso sin guardar los cambios[cite: 7].
   * **Confirma y Guarda:** Envía la solicitud para actualizar el rol directamente en la base de datos[cite: 7].
3. **Respuesta del Sistema:** El sistema (CARIFER CRM) procesa la actualización, carga el nuevo rol del usuario en pantalla y finaliza el proceso con éxito[cite: 7].