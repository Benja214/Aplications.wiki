# Informe de Pruebas QA para la Aplicación VANNER

## Índice
1. [Pruebas Semanales](#pruebas-semanales)
   - [Semana 14](#informe-de-pruebas-qa-actualizado-semana-14)
   - [Semana 15](#informe-de-pruebas-qa-actualizado-semana-15)
2. [Resumen de Mejoras Solicitadas](#resumen-de-mejoras-solicitadas)

---

## Pruebas Semanales

### Informe de Pruebas QA Actualizado Semana 14

#### Prueba 1: Confirmación de eliminación de cuenta
**Objetivo:** Verificar que se utilice BiometricPrompt o KeyguardManager para confirmar la eliminación de cuentas.  
**Precondiciones:** Usuario autenticado y en la pantalla de perfil.  
**Pasos de Prueba:**  
1. Seleccionar la opción "Eliminar cuenta".  
2. Observar si se solicita confirmación biométrica o mediante contraseña.  
**Resultado Esperado:** El sistema debe solicitar confirmación mediante BiometricPrompt o KeyguardManager.  
**Resultado Observado:** El sistema elimina la cuenta sin confirmación adicional.  
**Conclusión:** Prueba fallida.  
**Solución:** Agregar confirmación biométrica o mediante contraseña para mayor seguridad.  

---

#### Prueba 2: Confirmación de correo al registrar cuenta nueva
**Objetivo:** Confirmar el correo electrónico al registrar una nueva cuenta.  
**Precondiciones:** Pantalla de registro accesible.  
**Pasos de Prueba:**  
1. Registrar una nueva cuenta con un correo electrónico válido.  
2. Observar si el sistema envía un correo de confirmación.  
**Resultado Esperado:** El sistema debe enviar un correo electrónico con un enlace de confirmación.  
**Resultado Observado:** No se envía ningún correo de confirmación al registrar una cuenta.  
**Conclusión:** Prueba fallida.  
**Solución:** Implementar envío de correos de confirmación durante el registro.  

---

#### Prueba 3: Mostrar contraseña en registro e inicio de sesión
**Objetivo:** Verificar que el ojo para mostrar la contraseña funcione en los campos de registro e inicio de sesión.  
**Precondiciones:** Pantalla de registro y login accesibles.  
**Pasos de Prueba:**  
1. Ingresar texto en el campo de contraseña.  
2. Activar el ícono de "ojo" para mostrar la contraseña.  
**Resultado Esperado:** El texto de la contraseña debe ser visible al activar el ícono de "ojo".  
**Resultado Observado:** No hay un ícono de "ojo" disponible en el registro ni en el login.  
**Conclusión:** Prueba fallida.  
**Solución:** Agregar el ícono de "ojo" para los campos de contraseña en registro e inicio de sesión.  

---

#### Prueba 4: Confirmación de clave en el registro
**Objetivo:** Verificar que exista un campo para confirmar la contraseña al registrarse.  
**Precondiciones:** Pantalla de registro accesible.  
**Pasos de Prueba:**  
1. Intentar registrarse con contraseñas diferentes en los campos.  
2. Observar si el sistema valida correctamente ambas contraseñas.  
**Resultado Esperado:** El sistema debe requerir que ambas contraseñas coincidan.  
**Resultado Observado:** No existe un campo para confirmar la contraseña en el registro.  
**Conclusión:** Prueba fallida.  
**Solución:** Agregar un campo de confirmación de contraseña en el formulario de registro.  

---

#### Prueba 5: Confirmación para eliminar trabajos como empleador
**Objetivo:** Verificar que se solicite confirmación al eliminar trabajos creados como empleador.  
**Precondiciones:** Usuario autenticado como empleador y con trabajos creados.  
**Pasos de Prueba:**  
1. Intentar eliminar un trabajo publicado.  
2. Observar si se solicita confirmación antes de eliminar.  
**Resultado Esperado:** El sistema debe solicitar confirmación antes de eliminar trabajos.  
**Resultado Observado:** Los trabajos se eliminan sin confirmación.  
**Conclusión:** Prueba fallida.  
**Solución:** Agregar un cuadro de diálogo de confirmación para eliminar trabajos.  

---

### Informe de Pruebas QA Actualizado Semana 15

#### Prueba 1: Modificación de correo electrónico
**Objetivo:** Verificar que se pueda modificar el correo con un mensaje de confirmación enviado al nuevo correo.  
**Precondiciones:** Usuario autenticado y en la pantalla de perfil.  
**Pasos de Prueba:**  
1. Intentar cambiar el correo electrónico en el perfil.  
2. Observar si el sistema envía un mensaje de confirmación al nuevo correo.  
3. Confirmar el cambio desde el nuevo correo electrónico.  
**Resultado Esperado:** El sistema debe enviar un mensaje al nuevo correo para confirmar el cambio y, tras la confirmación, actualizar el correo en la base de datos.  
**Resultado Observado:** No se envía ningún mensaje de confirmación al nuevo correo ni se actualiza el correo electrónico en la cuenta.  
**Conclusión:** Prueba fallida.  
**Solución:** Implementar el envío de mensajes de confirmación al nuevo correo electrónico y actualizar la lógica para manejar la confirmación correctamente.  

---

#### Prueba 2: Notificación específica de aceptación de postulación
**Objetivo:** Verificar que las notificaciones de aceptación de postulaciones especifiquen el nombre del trabajo al cual el usuario aplicó.  
**Precondiciones:** Usuario autenticado como trabajador y con una postulación activa.  
**Pasos de Prueba:**  
1. Realizar una postulación a un trabajo.  
2. Recibir la notificación de aceptación de la postulación.  
3. Observar el contenido de la notificación.  
**Resultado Esperado:** La notificación debe mostrar el nombre del trabajo, por ejemplo: "¡Tu postulación como Kinesiólogo fue aceptada!".  
**Resultado Observado:** La notificación solo indica que la postulación fue aceptada, sin mencionar el nombre del trabajo.  
**Conclusión:** Prueba fallida.  
**Solución:** Actualizar el contenido de las notificaciones para incluir el nombre del trabajo al que se postuló.  

---

#### Prueba 3: Switch Buttons de "Notificaciones de trabajos"
**Objetivo:** Verificar la funcionalidad de los Switch Buttons de "Notificaciones de trabajos".  
**Precondiciones:** Usuario autenticado como trabajador y en la pantalla de configuración.  
**Pasos de Prueba:**  
1. Navegar a la configuración de notificaciones.  
2. Activar/desactivar el Switch Button de "Notificaciones de trabajos".  
3. Observar si hay cambios en las notificaciones recibidas.  
**Resultado Esperado:** El Switch Button debe permitir activar o desactivar las notificaciones de trabajos.  
**Resultado Observado:** El Switch Button no realiza ninguna acción observable.  
**Conclusión:** Prueba fallida.  
**Solución:** Eliminar el Switch Button o implementar la funcionalidad para activar/desactivar las notificaciones de trabajos.  

---

#### Prueba 4: Botón para agregar archivos en postulaciones
**Objetivo:** Verificar que exista un botón para adjuntar archivos (currículum) al realizar una postulación.  
**Precondiciones:** Usuario autenticado como trabajador y en la pantalla de postulación.  
**Pasos de Prueba:**  
1. Navegar a la pantalla de postulación.  
2. Intentar adjuntar un archivo desde la interfaz.  
3. Observar si existe un botón para adjuntar el archivo y si este se carga correctamente.  
**Resultado Esperado:** Debe haber un botón para adjuntar un archivo, y este debe permitir cargar el archivo correctamente.  
**Resultado Observado:** No existe un botón para adjuntar archivos en la pantalla de postulación.  
**Conclusión:** Prueba fallida.  
**Solución:** Agregar un botón que permita adjuntar archivos como currículums en el formulario de postulación.  

---

## Resumen de Mejoras Solicitadas
1. Implementar confirmación biométrica o mediante contraseña para eliminar cuentas.
2. Enviar correos de confirmación al registrar cuentas y cambiar correos.
3. Agregar un campo para confirmar contraseñas en el registro.
4. Añadir funcionalidad al botón "Notificaciones de trabajos" o eliminarlo.
5. Crear un botón para adjuntar archivos en el formulario de postulación.
6. Personalizar las notificaciones para incluir el nombre del trabajo postulado.
7. Desarrollar un buscador con filtros específicos en la pantalla de trabajos.
8. Actualizar el diseño del logo para modo oscuro.

---

Este documento ahora está ordenado, incluye un índice y un resumen final. Puedes adaptarlo o integrarlo según tus necesidades.
