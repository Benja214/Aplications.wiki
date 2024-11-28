# Informe de Pruebas QA para la Aplicación de VÁNER
## Índice
1. [Pruebas Semanales](#pruebas-semanales)
   - [Semana 13](#Informe-de-Pruebas-qa-semana-13)
   - [Semana 14](#informe-de-pruebas-qa-semana-14)
2. [Resumen de Mejoras Solicitadas](#resumen-de-mejoras-solicitadas)

---

# Pruebas Semanales

## Informe de Pruebas QA semana 13

### Prueba 1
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

### Prueba 2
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

### Prueba 3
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

### Prueba 4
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

### Prueba 5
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

### Prueba 6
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

### Prueba 7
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

### Prueba 8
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

### Prueba 9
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

### Prueba 10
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

-----

## Informe de Pruebas QA semana 14.

### Prueba 1: Confirmación de eliminación de cuenta
**Objetivo:** Verificar que se utilice BiometricPrompt o KeyguardManager para confirmar la eliminación de cuentas.  
**Precondiciones:** Usuario autenticado y en la pantalla de perfil.  
**Pasos de Prueba:**  
1. Seleccionar la opción "Eliminar cuenta".  
2. Observar si se solicita confirmación biométrica o mediante contraseña.  
**Resultado Esperado:** El sistema debe solicitar confirmación mediante BiometricPrompt o KeyguardManager.  
**Resultado Observado:** El sistema elimina la cuenta sin confirmación adicional.  
**Conclusión:** Prueba fallida. Falta la implementación de confirmación de eliminación de cuentas.  
**Solución:** Agregar confirmación biométrica o mediante contraseña para mayor seguridad.  

---

### Prueba 2: Confirmación de correo al registrar cuenta nueva
**Objetivo:** Confirmar el correo electrónico al registrar una nueva cuenta.  
**Precondiciones:** Pantalla de registro accesible.  
**Pasos de Prueba:**  
1. Registrar una nueva cuenta con un correo electrónico válido.  
2. Observar si el sistema envía un correo de confirmación.  
**Resultado Esperado:** El sistema debe enviar un correo electrónico con un enlace de confirmación.  
**Resultado Observado:** No se envía ningún correo de confirmación al registrar una cuenta.  
**Conclusión:** Prueba fallida. Falta la confirmación de correo para cuentas nuevas.  
**Solución:** Implementar envío de correos de confirmación durante el registro.  

---

### Prueba 3: Mostrar contraseña en registro e inicio de sesión
**Objetivo:** Verificar que el ojo para mostrar la contraseña funcione en los campos de registro e inicio de sesión.  
**Precondiciones:** Pantalla de registro y login accesibles.  
**Pasos de Prueba:**  
1. Ingresar texto en el campo de contraseña.  
2. Activar el ícono de "ojo" para mostrar la contraseña.  
**Resultado Esperado:** El texto de la contraseña debe ser visible al activar el ícono de "ojo".  
**Resultado Observado:** No hay un ícono de "ojo" disponible en el registro ni en el login.  
**Conclusión:** Prueba fallida. Falta implementar la funcionalidad de mostrar/ocultar contraseña.  
**Solución:** Agregar el ícono de "ojo" para los campos de contraseña en registro e inicio de sesión.

![WhatsApp Image 2024-11-22 at 15 53 59](https://github.com/user-attachments/assets/10307b49-f91c-4d81-83c8-55319b7fadd2)

  

---

### Prueba 4: Confirmación de clave en el registro
**Objetivo:** Verificar que exista un campo para confirmar la contraseña al registrarse.  
**Precondiciones:** Pantalla de registro accesible.  
**Pasos de Prueba:**  
1. Intentar registrarse con contraseñas diferentes en los campos.  
2. Observar si el sistema valida correctamente ambas contraseñas.  
**Resultado Esperado:** El sistema debe requerir que ambas contraseñas coincidan.  
**Resultado Observado:** No existe un campo para confirmar la contraseña en el registro.  
**Conclusión:** Prueba fallida. Falta un campo para confirmar la contraseña.  
**Solución:** Agregar un campo de confirmación de contraseña en el formulario de registro.  

---

### Prueba 5: Confirmación para eliminar trabajos como empleador
**Objetivo:** Verificar que se solicite confirmación al eliminar trabajos creados como empleador.  
**Precondiciones:** Usuario autenticado como empleador y con trabajos creados.  
**Pasos de Prueba:**  
1. Intentar eliminar un trabajo publicado.  
2. Observar si se solicita confirmación antes de eliminar.  
**Resultado Esperado:** El sistema debe solicitar confirmación antes de eliminar trabajos.  
**Resultado Observado:** Los trabajos se eliminan sin confirmación.  
**Conclusión:** Prueba fallida. Falta la confirmación al eliminar trabajos.  
**Solución:** Agregar un cuadro de diálogo de confirmación para eliminar trabajos.  

---

### Prueba 6: Modificación de correo electrónico
**Objetivo:** Verificar que se envíe un mensaje de confirmación al correo nuevo antes de actualizarlo.  
**Precondiciones:** Usuario autenticado y en la pantalla de perfil.  
**Pasos de Prueba:**  
1. Intentar cambiar el correo electrónico.  
2. Observar si se envía un mensaje de confirmación al nuevo correo.  
**Resultado Esperado:** El sistema debe enviar un mensaje al nuevo correo para confirmar el cambio.  
**Resultado Observado:** No se envía ningún mensaje de confirmación al nuevo correo.  
**Conclusión:** Prueba fallida. Falta la confirmación del cambio de correo electrónico.  
**Solución:** Implementar envío de mensajes de confirmación al cambiar el correo electrónico.  

---

### Prueba 7: Cambiar imagen de perfil
**Objetivo:** Verificar que los usuarios puedan cambiar su imagen de perfil.  
**Precondiciones:** Usuario autenticado y en la pantalla de perfil.  
**Pasos de Prueba:**  
1. Intentar cambiar la imagen de perfil.  
2. Observar si el sistema permite subir y guardar una nueva imagen.  
**Resultado Esperado:** El sistema debe permitir cambiar la imagen de perfil.  
**Resultado Observado:** No existe una opción para cambiar la imagen de perfil.  
**Conclusión:** Prueba fallida. Falta la funcionalidad de cambio de imagen de perfil.  
**Solución:** Agregar una opción para cambiar la imagen de perfil.  

---

### Prueba 8: Logo en modo oscuro
**Objetivo:** Verificar que el logo cambie de color en modo oscuro.  
**Precondiciones:** Modo oscuro activado en el dispositivo.  
**Pasos de Prueba:**  
1. Activar el modo oscuro.  
2. Navegar por la aplicación y observar el logo.  
**Resultado Esperado:** El logo debe ser visible (color blanco) en modo oscuro.  
**Resultado Observado:** El logo permanece negro y se pierde en modo oscuro.  
**Conclusión:** Prueba fallida. Falta un vector para el logo en modo oscuro.  
**Solución:** Agregar un vector del logo en blanco para el modo oscuro.

![WhatsApp Image 2024-11-22 at 15 56 49](https://github.com/user-attachments/assets/0e78bd6b-8867-4a33-9f4b-adc790ac5509)

  

---

### Prueba 9: Confirmaciones para eliminar usuarios y trabajos como administrador
**Objetivo:** Confirmar eliminación de usuarios y trabajos como administrador.  
**Precondiciones:** Usuario autenticado como administrador.  
**Pasos de Prueba:**  
1. Seleccionar la opción para eliminar un usuario o trabajo.  
2. Observar si se solicita confirmación.  
**Resultado Esperado:** El sistema debe solicitar confirmación antes de eliminar usuarios o trabajos.  
**Resultado Observado:** Los elementos se eliminan sin confirmación.  
**Conclusión:** Prueba fallida. Falta la confirmación al eliminar usuarios y trabajos.  
**Solución:** Implementar cuadros de diálogo para confirmar estas acciones críticas.  

---

### Prueba 10: Error al postularse a un trabajo
**Objetivo:** Solucionar el cierre inesperado al postularse a un trabajo.  
**Precondiciones:** Usuario autenticado como trabajador y selecciona una oferta de empleo.  
**Pasos de Prueba:**  
1. Aplicar a una oferta de trabajo.  
2. Observar el comportamiento de la aplicación.  
**Resultado Esperado:** La aplicación debe procesar la postulación sin errores.  
**Resultado Observado:** La aplicación se cierra con un error de Looper.prepare() en Logcat.  
**Conclusión:** Prueba fallida. Error crítico al procesar la postulación.  
**Solución:** Revisar el uso del Toast en hilos secundarios y agregar Looper.prepare() donde sea necesario.

![image](https://github.com/user-attachments/assets/4ef3091a-8500-42e2-822e-49311ed79757)
 

---

### Prueba 11: Error al aceptar una postulación como empleador
**Objetivo:** Solucionar el cierre inesperado al aceptar una postulación.  
**Precondiciones:** Usuario autenticado como empleador y con solicitudes de trabajo pendientes.  
**Pasos de Prueba:**  
1. Aceptar una postulación de trabajo.  
2. Observar el comportamiento de la aplicación.  
**Resultado Esperado:** La aplicación debe procesar la acción sin errores.  
**Resultado Observado:** La aplicación se cierra con un error de Looper.prepare() en Logcat.  
**Conclusión:** Prueba fallida. Error crítico al aceptar postulaciones.  
**Solución:** Revisar el uso del Toast en hilos secundarios y agregar Looper.prepare() donde sea necesario.

![image](https://github.com/user-attachments/assets/bcfff011-c5b2-4603-abbf-dfc51c5ec8ea)

-----

## Informe de Pruebas QA Actualizado semana 15.

---

### Prueba 1: Modificación de correo electrónico
**Objetivo:** Verificar que se pueda modificar el correo con un mensaje de confirmación enviado al nuevo correo.  
**Precondiciones:** Usuario autenticado y en la pantalla de perfil.  
**Pasos de Prueba:**  
1. Intentar cambiar el correo electrónico en el perfil.  
2. Observar si el sistema envía un mensaje de confirmación al nuevo correo.  
3. Confirmar el cambio desde el nuevo correo electrónico.  
**Resultado Esperado:** El sistema debe enviar un mensaje al nuevo correo para confirmar el cambio y, tras la confirmación, actualizar el correo en la base de datos.  
**Resultado Observado:** No se envía ningún mensaje de confirmación al nuevo correo ni se actualiza el correo electrónico en la cuenta.  
**Conclusión:** Prueba fallida. Falta la funcionalidad de confirmación al modificar el correo.  
**Solución:** Implementar el envío de mensajes de confirmación al nuevo correo electrónico y actualizar la lógica para manejar la confirmación correctamente. 

 
![Screenshot_20241128_164836_Vner](https://github.com/user-attachments/assets/d839c8b1-2082-432a-b6b9-bc2ad13bea53)

---

### Prueba 2: Notificación específica de aceptación de postulación
**Objetivo:** Verificar que las notificaciones de aceptación de postulaciones especifiquen el nombre del trabajo al cual el usuario aplicó.  
**Precondiciones:** Usuario autenticado como trabajador y con una postulación activa.  
**Pasos de Prueba:**  
1. Realizar una postulación a un trabajo.  
2. Recibir la notificación de aceptación de la postulación.  
3. Observar el contenido de la notificación.  
**Resultado Esperado:** La notificación debe mostrar el nombre del trabajo, por ejemplo: "¡Tu postulación como Kinesiólogo fue aceptada!".  
**Resultado Observado:** La notificación solo indica que la postulación fue aceptada, sin mencionar el nombre del trabajo.  
**Conclusión:** Prueba fallida. Falta personalizar el mensaje de la notificación.  
**Solución:** Actualizar el contenido de las notificaciones para incluir el nombre del trabajo al que se postuló.


![Screenshot_20241128_164431_Vner](https://github.com/user-attachments/assets/66a59dc0-8c82-45fa-b945-d41248ab8137)

---

### Prueba 3: Switch Buttons de "Notificaciones de trabajos"
**Objetivo:** Verificar la funcionalidad de los Switch Buttons de "Notificaciones de trabajos".  
**Precondiciones:** Usuario autenticado como trabajador y en la pantalla de configuración.  
**Pasos de Prueba:**  
1. Navegar a la configuración de notificaciones.  
2. Activar/desactivar el Switch Button de "Notificaciones de trabajos".  
3. Observar si hay cambios en las notificaciones recibidas.  
**Resultado Esperado:** El Switch Button debe permitir activar o desactivar las notificaciones de trabajos.  
**Resultado Observado:** El Switch Button no realiza ninguna acción observable.  
**Conclusión:** Prueba fallida. El Switch Button no tiene funcionalidad.  
**Solución:** Eliminar el Switch Button o implementar la funcionalidad para activar/desactivar las notificaciones de trabajos.  

---

### Prueba 4: Botón para agregar archivos en postulaciones
**Objetivo:** Verificar que exista un botón para adjuntar archivos (currículum) al realizar una postulación.  
**Precondiciones:** Usuario autenticado como trabajador y en la pantalla de postulación.  
**Pasos de Prueba:**  
1. Navegar a la pantalla de postulación.  
2. Intentar adjuntar un archivo desde la interfaz.  
3. Observar si existe un botón para adjuntar el archivo y si este se carga correctamente.  
**Resultado Esperado:** Debe haber un botón para adjuntar un archivo, y este debe permitir cargar el archivo correctamente.  
**Resultado Observado:** No existe un botón para adjuntar archivos en la pantalla de postulación.  
**Conclusión:** Prueba fallida. Falta la funcionalidad para adjuntar archivos en las postulaciones.  
**Solución:** Agregar un botón que permita adjuntar archivos como currículums en el formulario de postulación.  

---

### Prueba 5: Buscador con filtros para trabajos
**Objetivo:** Verificar que los trabajadores puedan buscar trabajos con filtros específicos.  
**Precondiciones:** Usuario autenticado como trabajador y con ofertas de trabajo disponibles.  
**Pasos de Prueba:**  
1. Navegar a la pantalla de trabajos.  
2. Intentar buscar trabajos mediante un buscador o filtros (por ejemplo, ubicación, tipo de trabajo).  
3. Observar si se muestran resultados filtrados.  
**Resultado Esperado:** La pantalla de trabajos debe incluir un buscador con filtros para facilitar la búsqueda de trabajos específicos.  
**Resultado Observado:** No existe un buscador ni filtros en la pantalla de trabajos.  
**Conclusión:** Prueba fallida. Falta la funcionalidad de buscador y filtros.  
**Solución:** Implementar un buscador con filtros para buscar trabajos en la interfaz de trabajador.

---

## Resumen de Mejoras Solicitadas
1. Implementar confirmación mediante contraseña para eliminar cuentas.
2. Enviar correos de confirmación al registrar cuentas y cambiar correos.
3. Agregar un campo para confirmar contraseñas en el registro.
4. Añadir funcionalidad al botón "Notificaciones de trabajos" o eliminarlo.
5. Crear un botón para adjuntar archivos en el formulario de postulación.
6. Personalizar las notificaciones para incluir el nombre del trabajo postulado.
7. Actualizar el diseño del logo para modo oscuro.
8. Desarrollar un buscador con filtros específicos en la pantalla de trabajos.

---