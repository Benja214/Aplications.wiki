# Documentación del Proyecto: Aplicación Vanner

## Tabla de Contenidos
1. Objetivo del Programa y Estructura General  
2. Documentación del Frontend  
3. Documentación del Backend    
4. Sistema de Postulaciones  
5. Avances

---

## 1. Objetivo del Programa y Estructura General
El propósito de esta aplicación es ofrecer una plataforma que funcione como buscador tanto para empleos como para trabajadores, según lo que el usuario requiera.

### Características principales:
- **Autenticación de Usuarios**: Inicio de sesión y registro mediante correo y contraseña.  
- **Personalización de Preferencias**: Al ingresar, el usuario selecciona si busca trabajo o trabajadores.  
- **Perfil Personalizable**: Los usuarios pueden completar su perfil con información relevante como CV, número de contacto y correo electrónico.  
- **Pantalla de Inicio con Diferenciación de Roles**: La pantalla principal ahora distingue entre **Admin**, **Trabajador** y **Empresa**, personalizando las funcionalidades y la experiencia de usuario según el tipo de cuenta.
- **Sistema de Postulaciones**: Implementación que permite a los usuarios trabajadores aplicar a las ofertas de empleo y gestionar sus solicitudes.

*Nota: Incluir un esquema o diagrama de flujo que muestre las interacciones generales de la aplicación.*

---

## 2. Documentación del Frontend

### Registro Mejorado
- Se implementó la confirmación de contraseña en el registro y la opción de subir una imagen de perfil.  
- Este cambio mejora la seguridad y personalización del registro.

![image](https://github.com/user-attachments/assets/91313621-f29b-47d7-b25b-080977784ac5)

---

### Postulación con Información Adicional
- Ahora, antes de enviar una postulación, los trabajadores deben completar un formulario adicional con información clave para las empresas.

![390648975-e4e23922-0623-4161-bd17-9d7e60300b52](https://github.com/user-attachments/assets/9fb268cd-2e78-4cf7-aa23-78e4c8f843c6)

---

### Gestión de Postulaciones para Empresas
- Se añadió una sección que permite a las empresas visualizar la información del postulante antes de aceptar o rechazar su solicitud.

![390649863-186f135b-ae52-4286-8683-198ca4b0bdae](https://github.com/user-attachments/assets/a18b09a9-59dc-4cae-87a5-7f4e1e6a2afa)

---

## 3. Documentación del Backend

### Código del Inicio de Sesión y Registro

#### Funciones Principales:
- **Login**: Validación de credenciales y autenticación segura.  
- **Registro**: Gestión de nuevas cuentas y almacenamiento seguro de credenciales.  
- **CRUD para Gestión de Usuarios**: Permitir a los usuarios actualizar su información de perfil si se detectan errores.

### Arquitectura y Lógica del Backend:
La aplicación sigue una arquitectura **MVC** (Modelo-Vista-Controlador) que permite separar las responsabilidades de la lógica de negocio, la visualización y la gestión de datos.
 
![diagrama UML](https://github.com/user-attachments/assets/27d41046-a1e8-42e1-9011-7f898109ac86)

#### Pantalla de Inicio con Diferenciación de Roles
Dependiendo del rol del usuario, la aplicación ofrece una interfaz personalizada:  
- **Admin**: Gestión de usuarios y publicaciones.  
- **Trabajador**: Visualización y aplicación a ofertas de empleo.  
- **Empresa**: Publicación y gestión de ofertas de empleo.  


---

## 4. Sistema de Postulaciones

El sistema de postulaciones es una de las características más recientes y destacadas del proyecto. Permite a los usuarios trabajadores:

* **Aplicar a ofertas de trabajo** con un solo clic.
* **Gestionar el estado de sus solicitudes**: Los usuarios pueden ver si su postulación está pendiente, ha sido aceptada o rechazada.
* **Recibir notificaciones** en caso de cambios en el estado de sus aplicaciones, lo cual mantiene a los usuarios informados en todo momento.

### Detalles Técnicos:

* **Gestión en la base de datos**: Se utilizan tablas específicas para almacenar las solicitudes de los trabajadores y sus estados.
* **Notificaciones**: Implementación de notificaciones en tiempo real para cambios de estado.
* **Seguridad**: Las interacciones se protegen mediante autenticación y validaciones de roles para evitar accesos indebidos.

![diagrama q va al final](https://github.com/user-attachments/assets/352940dc-ed9b-44f6-9bbe-4e76ce590b06)

---

## 5. Avances

### Avance n°1:
**Funcionalidad del Login**: El login fue implementado con parámetros de validación en campos clave:  
- Validación de mayúsculas, campos vacíos y conexión a base de datos.

![Funcionalidad del Login](https://github.com/user-attachments/assets/948e50c6-d02a-4adf-9027-a39b17dd6f3e)

---

### Avance n°2:
**Mejoras en el Login**: Se mejoró la interfaz de inicio de sesión para que sea más amigable y profesional.

#### Nuevas validaciones:
- Formato de correo electrónico.
- Longitud mínima y seguridad de la contraseña.
- Autenticación.

![Mejoras en el Login](https://github.com/user-attachments/assets/9ce45f24-9bd6-4514-ac95-b1f729e4a5ca)

---

### Avance n°3:
**Implementación del CRUD para Usuarios**: Los usuarios ahora pueden modificar sus datos de perfil.  
- **Resultado**: Los cambios se reflejan en tiempo real en Firebase, facilitando la corrección de errores en el perfil sin crear una nueva cuenta.

![Implementación del CRUD para Usuarios](https://github.com/user-attachments/assets/948e50c6-d02a-4adf-9027-a39b17dd6f3e)

---

### Avance n°4:
**Pantalla de Inicio con Diferenciación de Roles y Visualización de Ofertas de Empleo**  
Se desarrolló la funcionalidad que permite a los usuarios acceder a diferentes opciones según su rol:

![image](https://github.com/user-attachments/assets/b5af94d6-bdc3-48b9-a781-bc11557d9d47)
![image](https://github.com/user-attachments/assets/944be2fe-91b2-4afa-a744-fdeb1ab2ca1d)

---

### Avance n°5:

**Sistema de Postulaciones Implementado**: Los trabajadores ahora pueden aplicar a las ofertas de empleo y ver el estado de sus solicitudes.

* **Resultado**: Las postulaciones se procesan en tiempo real, permitiendo que los usuarios apliquen y reciban notificaciones de las empresas.

![postulacion trabajador](https://github.com/user-attachments/assets/634b089e-aa06-481f-b0d4-6de3ce24164f)

---

### Avance n°6: Sistema de Notificaciones y Mejoras en el Registro

#### **6.1 Sistema de Notificaciones**
Se desarrolló e implementó un sistema de notificaciones para mejorar la interacción y la comunicación entre trabajadores y empresas dentro de la plataforma.

##### **Descripción**
El sistema de notificaciones permite:
- Informar a los trabajadores sobre el estado de sus postulaciones (aceptadas o rechazadas).
- Facilitar los próximos pasos tras una aceptación mediante mensajes claros.
- Proveer una experiencia en tiempo real utilizando un sistema de notificaciones push.

##### **Estado Actual**
- El sistema está funcional y listo para pruebas adicionales.
- *Imágenes pendientes de incluir.*

---

#### **6.2 Mejoras en el Registro de Usuario**

##### **Descripción**
El módulo de registro fue optimizado para garantizar una experiencia más segura y eficiente. Los cambios realizados mejoran la validación de datos, la seguridad y la claridad del formulario, asegurando la integridad de la información ingresada por los usuarios.

##### **Nuevas Funcionalidades**
- **Validaciones Avanzadas**:
  - Verificación automática de campos obligatorios como nombre, apellido, número de teléfono, correo electrónico, RUT y contraseña.
  - Validación de formato del correo electrónico y estructura del RUT, incluyendo guion y dígito verificador.
  - Contraseñas con requisitos de seguridad: letras mayúsculas, minúsculas, números y símbolos.

- **Mejoras en la Interfaz**:
  - Optimización del diseño para una experiencia de usuario más intuitiva.
  - Mensajes de error descriptivos que guían al usuario en caso de validaciones fallidas.

##### **Estado Actual**
- El formulario de registro es completamente funcional y se encuentra integrado en la aplicación.

##### **Ejemplo del Formulario Mejorado**


![WhatsApp Image 2024-11-22 at 2 37 04 PM](https://github.com/user-attachments/assets/095bc1ec-69d2-44b1-9680-f83027a57a58)



##### **Impacto**
Las mejoras en el registro han reducido los errores de ingreso de datos y mejorado la seguridad general del sistema.

---


![image](https://github.com/user-attachments/assets/fb14125d-1674-4b25-b1d2-0a80ae3500ae)

---

### Avance n°7: Mejoras en Registro, Postulaciones y Gestión de Cuentas

#### Registro con Confirmación de Contraseña y Actualización de Imagen
- Se ha añadido un campo de **confirmación de contraseña** en el formulario de registro para reforzar la seguridad y evitar errores tipográficos.  
- Además, los usuarios ahora tienen la opción de **subir o actualizar su imagen de perfil** directamente desde el formulario de registro.

![9240f483-5a8e-4898-bb63-d3dcfa3fec01](https://github.com/user-attachments/assets/1ba8f014-9480-4126-80ac-db6cf8daaa24)


---

#### Datos Previos a la Postulación
- Antes de enviar una postulación, los trabajadores ahora deben **llenar información adicional** que incluye:
  - Motivación.
  - Experiencia previa.
  - Disponibilidad horaria.
  - Ubicación.

Este paso garantiza que las empresas reciban postulaciones completas y útiles.  

![390648975-e4e23922-0623-4161-bd17-9d7e60300b52](https://github.com/user-attachments/assets/f6f0402e-b770-4db1-84c0-333a6cfe7f33)

---

#### Eliminación de Cuenta con Contraseña
- Para reforzar la seguridad, se requiere que los usuarios ingresen su contraseña antes de proceder a eliminar su cuenta. Esto asegura que solo el propietario legítimo de la cuenta pueda realizar esta acción.

---

#### Gestión de Postulaciones para Empresas
- Antes de aceptar o rechazar una postulación, las empresas ahora pueden visualizar **información detallada del postulante**, que incluye:
  - Nombre, correo y teléfono.
  - Motivación.
  - Experiencia previa.
  - Disponibilidad.
  - Ubicación.
- Después de revisar la información, las empresas pueden **aceptar o rechazar** la postulación desde la misma interfaz.




![390649863-186f135b-ae52-4286-8683-198ca4b0bdae](https://github.com/user-attachments/assets/84cf3600-8c7c-47ac-944c-fa2e887d92ef)


