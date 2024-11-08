# Documentación del Proyecto: Aplicación Workching

## Tabla de Contenidos
1. Objetivo del Programa y Estructura General  
2. Documentación del Frontend  
3. Documentación del Backend  
4. Validaciones  
5. Avances  

---

## 1. Objetivo del Programa y Estructura General
El propósito de esta aplicación es ofrecer una plataforma que funcione como buscador tanto para empleos como para trabajadores, según lo que el usuario requiera.

### Características principales:
- **Autenticación de Usuarios**: Inicio de sesión y registro mediante correo y contraseña.  
- **Personalización de Preferencias**: Al ingresar, el usuario selecciona si busca trabajo o trabajadores.  
- **Perfil Personalizable**: Los usuarios pueden completar su perfil con información relevante como CV, número de contacto y correo electrónico.  
- **Pantalla de Inicio con Diferenciación de Roles**: La pantalla principal ahora distingue entre **Admin**, **Trabajador** y **Empresa**, personalizando las funcionalidades y la experiencia de usuario según el tipo de cuenta.

---

## 2. Documentación del Frontend

### Inicio de Sesión y Registro
- Estado visual: **Completado**.  
- Validaciones: **Finalizadas y funcionando correctamente**.  
- Observaciones: Aunque el registro y el inicio de sesión están operativos, se han identificado algunos puntos de mejora que serán implementados en futuras actualizaciones.



### Mejoras Implementadas:
- **Login y Registro Sólido**: Sistema robusto con validaciones avanzadas y diseño mejorado.
- ****cierre de sección y autocompletar de los datos**.

![image](https://github.com/user-attachments/assets/4601aa7f-cbb3-4c22-8e56-aea64694a395) 


- **Visualización de Ofertas de Empleo y creación de empleo**: Se añadió una sección que muestra las ofertas disponibles según el rol del usuario y para el admin la opción de creación de algún empleo .

![image](https://github.com/user-attachments/assets/23770663-ed8c-43fe-b35b-3a89561c9eb3)
![image](https://github.com/user-attachments/assets/6bacbe62-7266-498a-b042-61fe6be4ae8a)

---

## 3. Documentación del Backend

### Código del Inicio de Sesión y Registro

#### Funciones Principales:
- **Login**: Validación de credenciales y autenticación segura.  
- **Registro**: Gestión de nuevas cuentas y almacenamiento seguro de credenciales.  
- **CRUD para Gestión de Usuarios**: Permitir a los usuarios actualizar su información de perfil si se detectan errores.

#### Pantalla de Inicio con Diferenciación de Roles
Dependiendo del rol del usuario, la aplicación ofrece una interfaz personalizada:  
- **Admin**: Gestión de usuarios y publicaciones.  
- **Trabajador**: Visualización y aplicación a ofertas de empleo.  
- **Empresa**: Publicación y gestión de ofertas de empleo.  


---

## 4. Validaciones
Se realizaron las siguientes validaciones en el sistema de autenticación:

### Inicio de Sesión:
- Validación de credenciales y campos vacíos.

### Registro:
- Validación de formato de correo electrónico.
- Restricciones en campos numéricos (ej. teléfono), asegurando solo la entrada de números.
- Validación de contraseñas seguras.

PRUEBAS DEL TESTER:

* **Prueba 1**: Confirmación de eliminación de cuenta
Error: El sistema elimina la cuenta sin pedir confirmación.
Solución: Implementar un cuadro de diálogo para confirmar la acción antes de eliminar la cuenta.

* **Prueba 2**: Identificación del tipo de cuenta en el perfil
Error: No se muestra el tipo de cuenta (trabajador o empresa) en el perfil.
Solución: Añadir una etiqueta en el perfil que indique claramente el tipo de cuenta.

* **Prueba 3**: Restricción de acceso a funciones por rol
Resultado Observado: Prueba exitosa. Cada rol tiene acceso solo a sus funciones específicas.

* **Prueba 4**: Carga de datos de perfil
Resultado Observado: Prueba exitosa. Los datos del perfil se muestran correctamente.

* **Prueba 5**: Mensaje de error en inicio de sesión fallido
Resultado Observado: Prueba exitosa. El sistema informa claramente sobre credenciales incorrectas.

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


- **Admin**: Acceso a la gestión de usuarios y publicaciones.
- **Trabajador**: Visualización de ofertas de empleo y postulación.
- **Empresa**: Publicación de nuevas ofertas.






