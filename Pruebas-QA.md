# Informe de Pruebas QA para la Aplicación de VANNER

## Prueba 1
**Objetivo**: Verificar que se muestre un mensaje de bienvenida al iniciar sesión como empresa.  
**Precondiciones**: Usuario autenticado como empresa y en la pantalla de inicio.  
**Pasos de Prueba**:
1. Iniciar sesión como empresa.
2. Observar si se muestra un mensaje de bienvenida.

**Resultado Esperado**: El sistema debe mostrar un mensaje de bienvenida al iniciar sesión.  
**Resultado Observado**: No se muestra ningún mensaje de bienvenida.  
**Conclusión**: Prueba fallida. Falta el mensaje de bienvenida al iniciar sesión como empresa.  
**Solución**: Agregar un mensaje de bienvenida que se despliegue al iniciar sesión como empresa.

![Prueba 1](https://github.com/user-attachments/assets/074ddfd6-bf79-4c32-a386-dfa8260920a7)


---

## Prueba 2
**Objetivo**: Verificar el funcionamiento de las funciones en 'fragment_settings', especialmente el toggle switch de modo oscuro.  
**Precondiciones**: Usuario autenticado y en la pantalla de configuración.  
**Pasos de Prueba**:
1. Navegar a 'fragment_settings'.
2. Probar el toggle switch de modo oscuro.
3. Verificar si el modo oscuro se activa/desactiva correctamente.

**Resultado Esperado**: El modo oscuro debe activarse/desactivarse correctamente al usar el toggle switch.  
**Resultado Observado**: El toggle switch no funciona y ninguna función de la pantalla parece operar correctamente.  
**Conclusión**: Prueba fallida. Las funciones en 'fragment_settings' no operan como se espera.  
**Solución**: Revisar y corregir la lógica de activación del modo oscuro y otras funciones en 'fragment_settings'.

![prueba 2](https://github.com/user-attachments/assets/c898b092-808d-4c41-a31f-58337da8c8f7)

![prueba 2 1](https://github.com/user-attachments/assets/aa987e8b-1145-44e3-ac87-3fbbd547038a)



---

## Prueba 3
**Objetivo**: Verificar que el campo de fecha de vencimiento en 'create_job' esté configurado como tipo Date.  
**Precondiciones**: Usuario autenticado como empresa y en la pantalla de creación de empleo.  
**Pasos de Prueba**:
1. Iniciar sesión como empresa.
2. Navegar a la pantalla 'create_job'.
3. Verificar el tipo de campo de fecha de vencimiento.

**Resultado Esperado**: El campo debe ser de tipo Date y permitir la selección con un componente de calendario.  
**Resultado Observado**: El campo de fecha está definido como string.  
**Conclusión**: Prueba fallida. El campo de fecha no es del tipo correcto.  
**Solución**: Cambiar el campo a tipo Date e implementar un componente como JCalendar.

![prueba 5](https://github.com/user-attachments/assets/96746914-ab9d-4bbc-8e90-03d1976f8726)


---

## Prueba 4
**Objetivo**: Verificar la confirmación al cerrar sesión y mostrar un mensaje de cierre exitoso.  
**Precondiciones**: Usuario autenticado.  
**Pasos de Prueba**:
1. Iniciar sesión.
2. Seleccionar 'Cerrar sesión'.
3. Observar si hay confirmación y mensaje de cierre.

**Resultado Esperado**: El sistema debe pedir confirmación y mostrar un mensaje de cierre exitoso.  
**Resultado Observado**: No se muestra confirmación ni mensaje de cierre de sesión.  
**Conclusión**: Prueba fallida. Falta confirmación y mensaje de cierre.  
**Solución**: Agregar una confirmación y mensaje de cierre exitoso.

---

## Prueba 5
**Objetivo**: Verificar la validación de modificación de correo y el uso de un token de confirmación.  
**Precondiciones**: Usuario autenticado como empresa y en la pantalla de perfil.  
**Pasos de Prueba**:
1. Modificar el correo.
2. Comprobar si se pide un token de confirmación.
3. Intentar iniciar sesión con el nuevo correo.

**Resultado Esperado**: El sistema debe pedir un token de confirmación y permitir el inicio de sesión con el nuevo correo.  
**Resultado Observado**: No se pide token y no se puede iniciar sesión con el correo actualizado.  
**Conclusión**: Prueba fallida. Falta validación y sincronización del correo.  
**Solución**: Implementar solicitud de token y actualizar la lógica de validación del correo.

---

## Prueba 6
**Objetivo**: Verificar que se pida confirmación al eliminar un usuario.  
**Precondiciones**: Usuario autenticado y en la pantalla de perfil.  
**Pasos de Prueba**:
1. Seleccionar 'Eliminar cuenta'.
2. Observar si se pide confirmación.

**Resultado Esperado**: El sistema debe pedir confirmación antes de eliminar un usuario.  
**Resultado Observado**: La cuenta se elimina sin confirmación.  
**Conclusión**: Prueba fallida. No hay confirmación al eliminar usuario.  
**Solución**: Agregar un cuadro de diálogo de confirmación antes de eliminar la cuenta.

---

## Prueba 7
**Objetivo**: Verificar la validación de correos y contraseñas durante el registro.  
**Precondiciones**: Pantalla de registro accesible.  
**Pasos de Prueba**:
1. Ingresar un correo erróneo y una contraseña de 3 caracteres.
2. Intentar registrarse.
3. Observar el mensaje de error.

**Resultado Esperado**: El sistema debe mostrar un mensaje de error apropiado.  
**Resultado Observado**: El sistema muestra 'El correo indicado ya se encuentra registrado', lo cual es incorrecto.  
**Conclusión**: Prueba fallida. La validación del correo y contraseña es inadecuada.  
**Solución**: Corregir la validación para mostrar mensajes de error precisos.

![prueba 3](https://github.com/user-attachments/assets/ffa986d6-3609-4d15-8614-03a449f326d5)


---

## Prueba 8
**Objetivo**: Verificar que el 'nav_header_main' indique el tipo de cuenta.  
**Precondiciones**: Usuario autenticado y en el menú principal.  
**Pasos de Prueba**:
1. Iniciar sesión.
2. Verificar el encabezado del menú ('nav_header_main').

**Resultado Esperado**: El encabezado debe mostrar el tipo de cuenta junto al nombre.  
**Resultado Observado**: No se muestra el tipo de cuenta en el encabezado.  
**Conclusión**: Prueba fallida. Falta el indicador de tipo de cuenta.  
**Solución**: Agregar un indicador visible del tipo de cuenta.

![prueba 4](https://github.com/user-attachments/assets/6614ae21-8b73-4fcc-bee7-0e3bd8ab66a2)

![prueba 4 1](https://github.com/user-attachments/assets/f5695557-1efd-4082-be67-647109c68c05)



---

## Prueba 9
**Objetivo**: Verificar la carga de datos del perfil al iniciar sesión.  
**Precondiciones**: Usuario autenticado.  
**Pasos de Prueba**:
1. Iniciar sesión.
2. Navegar al perfil.
3. Verificar la carga de datos como nombre, correo y tipo de cuenta.

**Resultado Esperado**: Los datos deben cargarse correctamente al iniciar sesión.  
**Resultado Observado**: Los datos se cargan correctamente.  
**Conclusión**: Prueba exitosa. Los datos se cargan adecuadamente.  
**Solución**: No se requiere acción.

---

## Prueba 10
**Objetivo**: Verificar que los roles tengan acceso solo a sus funciones específicas.  
**Precondiciones**: Usuario autenticado como Admin, Trabajador o Empresa.  
**Pasos de Prueba**:
1. Iniciar sesión con cada tipo de usuario.
2. Navegar por la aplicación.
3. Intentar acceder a funciones de otro rol.

**Resultado Esperado**: Cada rol solo debe acceder a sus funciones.  
**Resultado Observado**: Cada rol tiene acceso solo a sus funciones específicas.  
**Conclusión**: Prueba exitosa. Las restricciones de acceso están bien implementadas.  
**Solución**: No se requiere acción.
