## GESTIÓN DE USUARIOS
### `DA-01`: Registrar Administrador

* **Caso de Uso Relacionado:** `CU-01`: Registro Administrador
* **Actores Involucrados:** Superadministrador
<img width="477" height="1712" alt="DA01" src="https://github.com/user-attachments/assets/d4c1ce26-9094-4ff8-b370-da6465547f32" />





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
<img width="476" height="1755" alt="DA02" src="https://github.com/user-attachments/assets/0bdbd9c8-93d0-485e-ac85-0590a23daa71" />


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
<img width="477" height="1712" alt="DA03" src="https://github.com/user-attachments/assets/3099222a-e88f-46ef-98ea-4a9af9b13964" />



**Descripción del Flujo:**

1. **Inicio:** El Superadministrador ingresa al panel de gestión de usuarios y roles y selecciona un usuario para modificar.
2. **Acción:** Cambia el rol según convenga y decide la acción a realizar en el punto de decisión:
   * **Cancela(Excepción 1.a):** Finaliza el proceso sin guardar los cambios.
   * **Confirma y Guarda:** Envía la solicitud para actualizar el rol directamente en la base de datos.
3. **Respuesta del Sistema:** El sistema procesa la actualización, carga el nuevo rol del usuario en pantalla y finaliza el proceso con éxito.
## LOGIN Y AUTENTICACIÓN
### `DA-01`: Iniciar Sesión

* **Caso de Uso Relacionado:** `CU-01`: Iniciar Sesión
* **Actores Involucrados:** Superadmin / Admin / Empleado

<img width="457" height="1580" alt="DA01" src="https://github.com/user-attachments/assets/89e3152f-301e-463f-a40c-58482f9b5f1a" />


**Descripción del Flujo:**

1. **Inicio:** El usuario ingresa al software y visualiza el formulario de autenticación, procediendo a rellenarlo.
2. **Validación de Campos:** El sistema evalúa si existen campos vacíos:
   * **Sí (Excepción 1.a):** Muestra una alerta indicando que hay campos vacíos y que no podrá entrar, retornando al formulario.
   * **No / Datos completos:** El sistema procede a validar las credenciales ingresadas.
3. **Validación de Credenciales:** El sistema comprueba si las credenciales son válidas:
   * **No:** Muestra un error de autenticación y devuelve el flujo al llenado del formulario.
   * **Sí:** Permite el ingreso, carga el rol correspondiente según el usuario y finaliza el proceso con éxito.

### `DA-02`: Cerrar Sesión

* **Caso de Uso Relacionado:** `CU-02`: Cerrar Sesión
* **Actores Involucrados:** Superadmin / Admin / Empleado

<img width="378" height="1098" alt="DA02" src="https://github.com/user-attachments/assets/affd50a8-cfa3-4396-bf61-fde1da082feb" />


**Descripción del Flujo:**

1. **Inicio:** El usuario con sesión activa se dirige hacia el panel de perfil y selecciona la opción de cerrar sesión.
2. **Confirmación:** El sistema plantea una compuerta de decisión sobre la confirmación del cierre de sesión:
   * **Cancela / Excepción 1.a:** El usuario cancela la acción y finaliza el proceso sin alterar la sesión.
   * **Confirma:** El sistema procede a destruir la sesión activa del usuario.
3. **Respuesta del Sistema:** El sistema ejecuta la redirección, retornando al usuario al formulario de inicio de sesión y finalizando el flujo.

## INVENTARIO Y COTIZACIONES
### `DA-01`: Crear Inventario

* **Caso de Uso Relacionado:** `CU-01`: Crear Inventario
* **Actores Involucrados:** Admin
<img width="585" height="1763" alt="DA01" src="https://github.com/user-attachments/assets/b4829636-4971-4c56-ac7f-3794f8a40499" />



**Descripción del Flujo:**

1. **Inicio:** El Administrador ingresa al sistema para registrar nuevos productos y el sistema carga el formulario de registro.
2. **Formulario:** El usuario completa el formulario con Nombre, Código, Cantidad y Precio, decidiendo la acción a realizar:
   * **Cancela / Excepción 1.b:** El usuario cancela el registro y finaliza el proceso.
   * **Confirma inserción:** Pasa a validar el ID y verificar la unicidad del código en el sistema.
3. **Validación del Sistema:** El sistema evalúa si el código se encuentra duplicado:
   * **Sí / Excepción 1.a:** Aborta la inserción, muestra un error de código, permitiendo al administrador corregir los datos del producto y repetir el llenado del formulario.
   * **No / Código Único:** Almacena los datos, despliega el producto en pantalla haciéndolo visible, genera un registro automático en la bitácora de auditoría y finaliza con éxito. 
 
### `DA-02`: Editar Inventario

* **Caso de Uso Relacionado:** `CU-02`: Editar Inventario
* **Actores Involucrados:** Administrador / Empleado

<img width="444" height="1206" alt="DA02" src="https://github.com/user-attachments/assets/a0b9d4b4-1349-47b2-8fb2-6ae7dc3a8ffc" />


**Descripción del Flujo:**

1. **Inicio:** El Administrador o Empleado ingresa al sistema para editar el producto, y el sistema carga el formulario con campos bloqueados y modificables.
2. **Formulario:** El usuario cambia los campos requeridos en el formulario y confirma la edición, evaluando la acción a realizar:
   * **Cancela / Excepción 1.a:** El usuario cancela la edición y finaliza el proceso.
   * **Confirma edición:** Pasa a almacenar los nuevos datos, validar el ID y desplegar el producto actualizado en pantalla.
3. **Respuesta del Sistema:** El sistema almacena los cambios, genera un registro de la acción de edición en la bitácora y finaliza el flujo con éxito.


### `DA-03`: Eliminar Inventario

* **Caso de Uso Relacionado:** `CU-03`: Eliminar Inventario
* **Actores Involucrados:** Administrador

<img width="472" height="1101" alt="DA03" src="https://github.com/user-attachments/assets/d7de6813-6aed-415e-9dce-98d876f970d8" />


**Descripción del Flujo:**

1. **Inicio:** El Administrador ingresa a la sección de inventario para eliminar un producto, y el sistema carga la lista de productos disponibles.
2. **Selección y Advertencia:** El administrador selecciona el botón de acción de eliminación, y el sistema muestra una advertencia evaluando la decisión:
   * **Cancela / Excepción 1.a:** El administrador cancela la alerta de eliminación y finaliza el proceso.
   * **Confirma advertencia:** El administrador acepta la acción.
3. **Respuesta del Sistema:** El sistema guarda un registro log con el historial del producto, procede a eliminar el producto de la base de datos y confirma el éxito de la operación en pantalla, finalizando el flujo.

### `DA-04`: Revisar Inventario

* **Caso de Uso Relacionado:** `CU-04`: Revisar Inventario
* **Actores Involucrados:** Admin / Empleado

<img width="531" height="1231" alt="DA04" src="https://github.com/user-attachments/assets/8a539625-f949-40b6-9f7b-5cfcf8fe8f19" />


**Descripción del Flujo:**

1. **Inicio:** El usuario entra al panel de productos y el sistema carga todos los productos registrados.
2. **Visualización y Consulta:** El Administrador o Empleado visualiza los datos detallados, evaluando si se aplica algún filtro de búsqueda:
   * **Sí / Sin resultados / Excepción 1.a:** El sistema muestra un mensaje de "No retornaron resultados" y permite volver a la visualización de datos.
   * **No / Visualización normal:** El usuario finaliza la consulta, cerrando el panel de productos o destruyendo la sesión para dar por concluido el flujo.


### `DA-05`: Crear Cotización

* **Caso de Uso Relacionado:** `CU-05`: Crear Cotización
* **Actores Involucrados:** Admin / Empleado

<img width="451" height="1249" alt="DA05" src="https://github.com/user-attachments/assets/b47ba0f2-1ee6-4dc1-9305-9c1d90651e50" />


**Descripción del Flujo:**

1. **Inicio:** El usuario ingresa al módulo de creación de cotizaciones, y el sistema presenta el formulario de entrada (Nombre, Producto, Cantidad, Precio, Dirección y Teléfono).
2. **Formulario y Decisión:** El Administrador o Empleado completa el formulario y envía la información, evaluando la acción a realizar:
   * **Cancela / Excepción 1.a:** El usuario cancela el llenado del formulario y finaliza el proceso.
   * **Envía información:** Pasa a almacenar los datos y cargar la nueva cotización en el listado general.
3. **Respuesta del Sistema:** El sistema almacena los datos, los carga en el listado general, genera el historial de la cotización para rastrear futuras modificaciones y finaliza con éxito.

### `DA-06`: Revisar Cotizaciones

* **Caso de Uso Relacionado:** `CU-06`: Revisar Cotizaciones
* **Actores Involucrados:** Admin / Empleado

<img width="568" height="1274" alt="DA06" src="https://github.com/user-attachments/assets/d2b32ff6-e0d0-4925-b46e-042ff11f7db6" />


**Descripción del Flujo:**

1. **Inicio:** El usuario ingresa al módulo de cotizaciones y el sistema carga las cotizaciones que no estén archivadas.
2. **Selección y Evaluación:** El Administrador o Empleado selecciona y expande cotizaciones con "Ver más detalles", evaluando si existe un filtro de búsqueda aplicado:
   * **Sí / Sin resultados / Excepción 1.a:** El sistema muestra un mensaje de "No retornaron resultados" y permite reintentar la selección.
   * **No / Visualización normal:** El sistema despliega la cotización completa y el usuario revisa los datos y el estado de la cotización, finalizando el flujo con éxito.

### `DA-07`: Editar Cotización

* **Caso de Uso Relacionado:** `CU-07`: Editar Cotización
* **Actores Involucrados:** Admin / Empleado

<img width="597" height="1094" alt="DA07" src="https://github.com/user-attachments/assets/f2ab3f7c-d9f0-4463-855c-5fef7c1943a8" />


**Descripción del Flujo:**

1. **Inicio:** El usuario ingresa al módulo de cotizaciones, y el sistema carga las cotizaciones activas pendientes por revisión.
2. **Selección y Formulario:** El Administrador o Empleado selecciona la opción de editar, y el sistema muestra el formulario con campos bloqueados y disponibles para edición.
3. **Modificación y Decisión:** El usuario modifica los campos permitidos y confirma la operación, evaluando si cancela la acción:
   * **Sí / Excepción 1.a:** El usuario cancela la operación y finaliza el proceso.
   * **No / Confirma:** El sistema aplica, persiste los cambios y muestra un aviso de validación, concluyendo el flujo con éxito.

### `DA-08`: Confirmar Cotización

* **Caso de Uso Relacionado:** `CU-08`: Confirmar Cotización
* **Actores Involucrados:** Admin / Empleado

<img width="725" height="1464" alt="DA08" src="https://github.com/user-attachments/assets/8196aaf2-3469-481b-a5e2-50497f4ec07d" />



**Descripción del Flujo:**

1. **Inicio:** El usuario ingresa al módulo de cotizaciones, y el sistema carga las cotizaciones activas pendientes por revisión.
2. **Selección y Detalles:** El Administrador o Empleado selecciona "Ver más detalles", y el sistema despliega la cotización completa.
3. **Acción y Confirmación:** El usuario presiona el botón de confirmación, el sistema despliega un modal de advertencia confirmando la acción, y el usuario evalúa si cancela manualmente:
   * **Sí / Excepción 1.a:** El usuario cancela de forma manual la operación y finaliza el proceso.
   * **No / Confirma acción:** La cotización cambia su estado a **Confirmado** y entra en la categoría de **Cerradas**, concluyendo el flujo con éxito.


### `DA-09`: Rechazar Cotización

* **Caso de Uso Relacionado:** `CU-09`: Rechazar Cotización
* **Actores Involucrados:** Admin / Empleado

<img width="724" height="1444" alt="DA09" src="https://github.com/user-attachments/assets/43923586-8a0c-4850-8576-76ce84a7c040" />


**Descripción del Flujo:**

1. **Inicio:** El usuario ingresa al módulo de cotizaciones, y el sistema carga las cotizaciones activas pendientes por revisión.
2. **Selección y Detalles:** El Administrador o Empleado selecciona "Ver más detalles", y el sistema despliega la cotización completa.
3. **Acción y Decisión:** El usuario presiona el botón de rechazo, el sistema despliega un modal de advertencia confirmando la acción, y el usuario evalúa si cancela manualmente la operación:
   * **Sí / Excepción 1.a:** El usuario cancela de forma manual la operación y finaliza el proceso.
   * **No / Confirma acción:** La cotización cambia su estado a **Rechazado** y entra en la categoría de **Cerradas**, concluyendo el flujo con éxito.


### `DA-10`: Eliminar Cotización

* **Caso de Uso Relacionado:** `CU-10`: Eliminar Cotización
* **Actores Involucrados:** Admin / Empleado

<img width="725" height="1423" alt="DA10" src="https://github.com/user-attachments/assets/905d7dca-57e2-4b36-b7c5-f0d223cd95fc" />


**Descripción del Flujo:**

1. **Inicio:** El usuario ingresa al módulo de cotizaciones, y el sistema carga las cotizaciones activas pendientes por revisión.
2. **Selección y Detalles:** El Administrador o Empleado selecciona "Ver más detalles", y el sistema despliega la cotización completa.
3. **Acción y Decisión:** El usuario presiona el botón de eliminación, el sistema despliega un modal de advertencia confirmando la acción, y el usuario evalúa si cancela manualmente la operación:
   * **Sí / Excepción 1.a:** El usuario cancela de forma manual la operación y finaliza el proceso.
   * **No / Confirma acción:** La cotización es borrada del sistema y se actualizará el módulo, concluyendo el flujo con éxito.