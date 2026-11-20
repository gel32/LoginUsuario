# LoginUsuario

Sistema básico de inicio de sesión y manejo de sesiones de usuario desarrollado en **PHP** y **MySQL**.

> **Nota:** Este es uno de los primeros proyectos que desarrollé en PHP con fines de aprendizaje y práctica, enfocado en comprender la conexión a bases de datos con `mysqli`, la autenticación de usuarios y el manejo de sesiones en un entorno local (MAMP).

---

## Funcionalidades

- **Inicio de sesión (`login.php`):** Autenticación mediante correo electrónico y contraseña contra MySQL, con validación básica de campos vacíos en JavaScript.
- **Control de sesiones (`session.php`):** Verifica si existe una sesión activa (`$_SESSION['login_user']`), obtiene el nombre y apellido del usuario desde la base de datos y redirige al login en caso de acceso no autorizado.
- **Panel de bienvenida (`welcome.php`):** Vista protegida que saluda al usuario autenticado, muestra una maqueta de formulario de contacto y ofrece acceso para cerrar sesión.
- **Restablecimiento de contraseña (`reset-password.php`):** Permite actualizar la contraseña de un usuario a partir de su correo electrónico, validando una longitud mínima de 6 caracteres y confirmación, utilizando sentencias preparadas (`mysqli_prepare`).
- **Cierre de sesión (`logout.php`):** Destruye la sesión activa y redirige nuevamente a `login.php`.

---

## Tecnologías utilizadas

- **Backend:** PHP (`mysqli`, sesiones nativas)
- **Base de datos:** MySQL
- **Frontend:** HTML5, CSS3, [Bootstrap 3.3.7](https://getbootstrap.com/docs/3.3/), JavaScript y jQuery 1.12.4
- **Entorno de desarrollo original:** MAMP (Apache + MySQL en puerto `8889`)

---

## Estructura del proyecto

```text
LoginUsuario/
├── config.php           # Configuración y conexión a la base de datos MySQL
├── login.php            # Formulario y lógica de inicio de sesión
├── session.php          # Verificación de sesión activa y consulta de datos del usuario
├── welcome.php          # Página privada de bienvenida y formulario de contacto
├── reset-password.php   # Formulario para restablecer la contraseña
├── logout.php           # Cierre de sesión y redirección al login
├── index.php            # Página de prueba por defecto de MAMP
└── index (1).php        # Archivo de prueba inicial en PHP
```

---

## Instalación y uso local

### 1. Requisitos previos
- PHP 7.x o superior (con extensión `mysqli` habilitada)
- MySQL / MariaDB
- Servidor local como **MAMP**, **XAMPP** o **Laragon**

### 2. Clonar o copiar el proyecto
Coloca la carpeta del proyecto dentro del directorio raíz de tu servidor local (por ejemplo, `htdocs/` en MAMP o XAMPP):

```bash
git clone https://github.com/<tu-usuario>/LoginUsuario.git
```

### 3. Crear la base de datos
Ejecuta el siguiente script SQL en **phpMyAdmin** o en tu cliente MySQL para crear la base de datos `Clientes`, la tabla `PERSONAS` y un usuario de prueba:

```sql
CREATE DATABASE IF NOT EXISTS Clientes
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE Clientes;

CREATE TABLE IF NOT EXISTS PERSONAS (
  IDPERSONAS INT AUTO_INCREMENT PRIMARY KEY,
  NOMBRE VARCHAR(100) NOT NULL,
  APELLIDO VARCHAR(100) NOT NULL,
  CORREO VARCHAR(150) NOT NULL UNIQUE,
  `CONTRASEÑA` VARCHAR(255) NOT NULL
);

-- Usuario de prueba
INSERT INTO PERSONAS (NOMBRE, APELLIDO, CORREO, `CONTRASEÑA`)
VALUES ('Usuario', 'Demo', 'demo@correo.com', '123456');
```

### 4. Configurar la conexión
Revisa las credenciales en `config.php` y ajústalas según tu entorno local:

```php
<?php
   define('DB_SERVER', 'localhost:8889'); // En XAMPP suele ser 'localhost' o 'localhost:3306'
   define('DB_USERNAME', 'admin');        // Por defecto en MAMP/XAMPP suele ser 'root'
   define('DB_PASSWORD', 'admin123');     // Por defecto en MAMP es 'root' y en XAMPP es ''
   define('DB_DATABASE', 'Clientes');
   $db = mysqli_connect(DB_SERVER, DB_USERNAME, DB_PASSWORD, DB_DATABASE);
?>
```

### 5. Ejecutar en el navegador
Inicia los servicios de Apache y MySQL y abre la ruta correspondiente al login:

- **MAMP:** `http://localhost:8888/LoginUsuario/login.php`
- **XAMPP:** `http://localhost/LoginUsuario/login.php`

---

## Estado actual y posibles mejoras

Al tratarse de un proyecto inicial de aprendizaje, **no está pensado para entornos de producción**. Algunas mejoras pendientes o recomendadas para evolucionarlo son:

- **Seguridad en contraseñas:** Reemplazar el almacenamiento en texto plano por hashes seguros usando `password_hash()` y `password_verify()`.
- **Consultas preparadas en todo el proyecto:** Migrar las consultas de `login.php` y `session.php` a sentencias preparadas (como en `reset-password.php`).
- **Protección en restablecimiento de contraseña:** Validar sesión activa o implementar un flujo con token por correo antes de permitir actualizar la contraseña en `reset-password.php`.
- **Variables de entorno:** Sacar las credenciales de base de datos de `config.php` hacia un archivo `.env` ignorado por Git.
- **Funcionalidades pendientes:** Implementar `registro.php` (enlazado desde el botón de registro en `login.php`) y la lógica backend del formulario de contacto en `welcome.php`.
- **Limpieza:** Eliminar los archivos de prueba `index.php` e `index (1).php` o redirigir `index.php` directamente a `login.php`.
