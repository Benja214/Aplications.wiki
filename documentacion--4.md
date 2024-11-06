# Documentación del Proyecto: Aplicación Workching

## Tabla de Contenidos
1. [Objetivo del Programa y Estructura General](#objetivo-del-programa-y-estructura-general)
2. [Documentación del Frontend](#documentación-del-frontend)
3. [Documentación del Backend](#documentación-del-backend)
4. [Validaciones](#validaciones)
5. [Avances](#avances)

---

## Objetivo del Programa y Estructura General
El propósito de esta aplicación es ofrecer una plataforma que funcione como buscador tanto para empleos como para trabajadores, según lo que el usuario requiera.

**Características principales**:
- **Autenticación de Usuarios**: Inicio de sesión y registro mediante correo y contraseña.
- **Personalización de Preferencias**: Al ingresar, el usuario selecciona si busca trabajo o trabajadores.
- **Perfil Personalizable**: Los usuarios pueden completar su perfil con información relevante como CV, número de contacto y correo electrónico.

---

## Documentación del Frontend

### Inicio de Sesión y Registro
- **Estado visual**: Completado.
- **Validaciones**: Finalizadas y funcionando correctamente.
- **Observaciones**: Aunque el registro y el inicio de sesión están operativos, se han identificado algunos puntos de mejora que serán implementados en futuras actualizaciones.

**Validaciones incluidas**:
- Campos obligatorios y mayúsculas para campos específicos.
- Validación de campos vacíos.

---

## Documentación del Backend

### Código del Inicio de Sesión y Registro

**Funciones Principales**:
- **Login**: Validación de credenciales y autenticación segura.
- **Registro**: Gestión de nuevas cuentas y almacenamiento seguro de credenciales.

### CRUD para Gestión de Usuarios

**Objetivo**: Permitir a los usuarios actualizar su información de perfil si se detectan errores.

**Actividades**:
- Implementación de un CRUD para editar y gestionar datos de usuario.
- Pruebas para asegurar la correcta actualización de la base de datos en Firebase.

**Resultado**: Los usuarios pueden corregir información sin necesidad de crear una cuenta nueva.

---

## Validaciones

Se realizaron las siguientes validaciones en el sistema de autenticación:

### Inicio de Sesión:
- Validación de credenciales y campos vacíos.

### Registro:
- Validación de credenciales.
- Restricciones en campos numéricos (ej. teléfono), asegurando solo la entrada de números.

---

## Avances

### Avance n°1
Funcionalidad del Login: El login fue implementado con parámetros de validación en campos clave:
- Validación de mayúsculas, campos vacíos y conexión a base de datos.

![Pantalla del Avance 1](https://github.com/user-attachments/assets/0e55527e-b491-4641-83e3-2842c08831ab)

---

### Avance n°2
Mejoras en el Login: Se mejoró la interfaz de inicio de sesión para que sea más amigable y profesional.

**Nuevas validaciones**:
- Formato de correo electrónico.
- Longitud mínima y seguridad de la contraseña.
- Autenticación.

![Interfaz de Login Nueva](https://github.com/user-attachments/assets/2e262560-a802-4f40-a2b4-b287931c3c79)
![Validaciones del Login](https://github.com/user-attachments/assets/a9e6055c-b1f2-4ee3-8d64-d8bc6ad4b52f)

---

### Avance n°3
Implementación del CRUD para Usuarios: Los usuarios ahora pueden modificar sus datos de perfil.

**Resultado**: Los cambios se reflejan en tiempo real en Firebase, facilitando la corrección de errores en el perfil sin crear una nueva cuenta.

![Interfaz de CRUD Usuario 1](https://github.com/user-attachments/assets/948e50c6-d02a-4adf-9027-a39b17dd6f3e)
![Interfaz de CRUD Usuario 2](https://github.com/user-attachments/assets/9ce45f24-9bd6-4514-ac95-b1f729e4a5ca)



