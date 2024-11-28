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

### Inicio de Sesión y Registro
- Estado visual: **Completado**.  
- Validaciones: **Finalizadas y funcionando correctamente**.  
- Observaciones: Aunque el registro y el inicio de sesión están operativos, se han identificado algunos puntos de mejora que serán implementados en futuras actualizaciones.

### Mejoras Implementadas:
- **Login y Registro Sólido**: Sistema robusto con validaciones avanzadas y diseño mejorado.
- **Cierre de sesión con confirmación y mensaje de éxito**: Implementado un diálogo de confirmación al cerrar sesión.
- **Visualización de Ofertas de Empleo y creación de empleo**: Se añadió una sección que muestra las ofertas disponibles según el rol del usuario, con opciones específicas para el admin y empresas.

![image](https://github.com/user-attachments/assets/4601aa7f-cbb3-4c22-8e56-aea64694a395)

- **Visualización de Ofertas de Empleo y creación de empleo**: Se añadió una sección que muestra las ofertas disponibles según el rol del usuario y para el admin la opción de creación de algún empleo .

![image](https://github.com/user-attachments/assets/23770663-ed8c-43fe-b35b-3a89561c9eb3)
![image](https://github.com/user-attachments/assets/6bacbe62-7266-498a-b042-61fe6be4ae8a)

- **Aceptar o rechazar las postulaciones de trabajadores: se añadio una seccion que permite al usuario aceptar o rechazar las postulaciones del trabajador 

![aceptar o rechazar](https://github.com/user-attachments/assets/0df472f0-5204-4691-b55d-f3c7db4c4fc7)
![postulado](https://github.com/user-attachments/assets/3be99057-d261-4d4f-a852-61590b40b70f)

---

### Registro de Usuario

#### Descripción del Registro
El módulo de registro en la aplicación permite a los usuarios crear una cuenta proporcionando información personal clave y credenciales de acceso. Este proceso es fundamental para garantizar que cada usuario cuente con un perfil único y seguro.

El formulario de registro incluye los siguientes campos requeridos:
- **Nombre y Apellido**: Identificación del usuario.
- **Número de Teléfono**: Contacto principal, recomendado para fines laborales.
- **Correo Electrónico**: Punto de acceso al sistema y comunicación, con validación del formato.
- **Contraseña**: Credenciales de acceso, con requisitos de seguridad avanzados (longitud mínima, uso de caracteres especiales, etc.).

Además, el sistema requiere la aceptación de los términos y condiciones para proceder con la creación de la cuenta. Este mecanismo asegura el cumplimiento normativo y protege tanto al usuario como a los desarrolladores frente a posibles malentendidos.

#### Interfaz del Formulario
- **diseño del formulario**:  fue concebido para ofrecer una experiencia de usuario fluida e intuitiva. Cada campo incluye una etiqueta clara y mensajes de error descriptivos en caso de validaciones fallidas.


##### Ejemplo del Formulario:

![WhatsApp Image 2024-11-22 at 2 37 04 PM](https://github.com/user-attachments/assets/808a7e2c-3d33-47e7-a209-d1107e0a9547)



### Estructura del Frontend:
- **Componentes**:
  - `LoginComponent`: Maneja la lógica de autenticación.
  - `ProfileComponent`: Permite la visualización y edición del perfil.
  - `JobListComponent`: Muestra las ofertas de trabajo disponibles.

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


