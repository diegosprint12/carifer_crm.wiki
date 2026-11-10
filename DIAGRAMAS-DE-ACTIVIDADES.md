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

### `DA-02`: Diagrama de Actividades - Registrar Empleado

* **Caso de Uso Relacionado:** `CU-02`: Registrar Empleado[cite: 6]
* **Actores Involucrados:** Superadministrador / Administrador, Sistema (CARIFER CRM)[cite: 6]

<img width="477" height="1754" alt="DA02" src="https://github.com/user-attachments/assets/8eebb6b7-99c3-4527-a9d1-840a92f8cb67" />


**Descripción del Flujo:**

1. **Inicio:** El Superadministrador o Administrador ingresa al panel de gestión de usuarios y roles y selecciona el registro de Empleado[cite: 6].
2. **Formulario:** Completa el formulario de registro del empleado y decide la acción a realizar[cite: 6]:
   * **Cancela(Excepción 1.b):** Finaliza el proceso[cite: 6].
   * **Confirma y Envía:** Pasa al procesamiento de datos y verificación de unicidad[cite: 6].
3. **Validación del Sistema:** El sistema evalúa si el nombre se encuentra duplicado[cite: 6]:
   * **Sí (Excepción 1.a):** Retorna al actor para corregir el nombre duplicado y volver a completar el formulario[cite: 6].
   * **No (Flujo Normal):** El sistema almacena los datos en la base de datos, muestra en pantalla al nuevo usuario tipo Empleado y finaliza el proceso[cite: 6].