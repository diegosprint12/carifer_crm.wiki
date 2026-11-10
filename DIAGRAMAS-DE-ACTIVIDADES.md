`DA-01`: Registro de Usuario
Caso de Uso Relacionado: CU-05: Crear Cotización

Actores Involucrados: Empleado, Administrador

Descripción del Flujo:
Este diagrama detalla el proceso secuencial y las compuertas de decisión (decision nodes) para registrar una cotización en el sistema:

El usuario inicia el proceso desde el módulo de ventas.

El sistema valida las credenciales y el estado de la sesión.

El usuario completa los datos del formulario (Cliente, Productos, Cantidades).

Punto de Validación: El sistema comprueba la disponibilidad de los datos y la unicidad del identificador autogenerado.

Si hay un error o colisión: El flujo se desvía por la excepción, mostrando un mensaje de error y abortando el registro.

Si es exitoso: Los datos se almacenan en la base de datos, se genera el registro histórico y la cotización queda guardada en estado Pendiente.
