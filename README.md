# 📚 TESA Syllabus Monitor

Sistema web de monitoreo de syllabus para el Instituto Superior Tecnológico San Antonio (TESA), que consume las APIs de Brightspace mediante OAuth 2.0 para obtener y visualizar información de clases, calificaciones y documentos por período y carrera.

---

## 🌐 URL de Producción

```
https://api.tesa.edu.ec
```

---

## 🏗️ Estructura del Proyecto

```
tesa-syllabus-monitor/
│
├── config/
│   ├── config.php                    # Configuración general, constantes y credenciales
│   └── database.php                  # Conexión a la base de datos (PDO)
│
├── includes/
│   ├── oauth_handler.php             # Manejo de OAuth 2.0 (obtener/renovar token)
│   ├── api_brightspace.php           # Funciones para consumir APIs de Brightspace
│   ├── functions.php                 # Funciones auxiliares generales
│   ├── cache_manager.php             # Manejo de caché (guardar/obtener desde DB)
│   └── auth.php                      # Verificación de sesión y permisos por rol
│
├── api/                              # Endpoints internos (llamados vía AJAX)
│   ├── get_periodos.php              # Obtener períodos para dropdown
│   ├── get_carreras.php              # Obtener carreras de un período
│   ├── get_clases.php                # Obtener clases con todos los datos
│   ├── actualizar_cache.php          # Forzar actualización de caché
│   └── usuarios/
│       ├── crear_usuario.php         # Crear nuevo usuario
│       ├── listar_usuarios.php       # Obtener lista de usuarios
│       ├── actualizar_usuario.php    # Editar usuario (activar/desactivar/cambiar password)
│       ├── eliminar_usuario.php      # Eliminar usuario permanentemente
│       └── obtener_log.php           # Obtener historial de acciones
│
├── assets/
│   ├── css/
│   │   ├── style.css                 # Estilos principales del dashboard
│   │   └── login.css                 # Estilos para página de login
│   ├── js/
│   │   ├── main.js                   # JavaScript principal (AJAX, eventos del dashboard)
│   │   ├── usuarios.js               # JS para gestión de usuarios
│   │   └── jquery.min.js             # jQuery
│   └── img/
│       └── logo-tesa.png             # Logo de TESA
│
├── index.php                         # Dashboard principal (requiere autenticación)
├── login.php                         # Página de inicio de sesión
├── logout.php                        # Cerrar sesión
├── usuarios.php                      # Panel de gestión de usuarios (solo ADMIN)
└── auth_manual.php                   # Para pegar tokens manualmente desde Postman
```

---

## ⚙️ Requisitos

- PHP 8.0 o superior
- MySQL / MariaDB
- Servidor web Apache (con mod_rewrite habilitado)
- Acceso a las APIs de Brightspace con credenciales OAuth 2.0

---

## 🚀 Instalación en Producción

### 1. Clonar el repositorio

```bash
git clone https://github.com/Jeremyslen/tesa-syllabus-monitor.git
```

### 2. Configurar el archivo `.env`

Copiar el archivo de ejemplo y completar con los valores reales:

```bash
cp .env.example .env
```

Editar `.env` con los datos del servidor:

```dotenv
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=nombre_base_de_datos
DB_USERNAME=usuario_db
DB_PASSWORD=password_db

OAUTH_CLIENT_ID=tu_client_id
OAUTH_CLIENT_SECRET=tu_client_secret
OAUTH_REDIRECT_URI=https://api.tesa.edu.ec/oauth/callback

API_BASE_URL=https://tesa.brightspace.com
API_VERSION=1.43

BASE_URL=https://api.tesa.edu.ec
DEBUG_MODE=false
LOG_LEVEL=ERROR
```

### 3. Importar la base de datos

Importar el archivo `database/init.sql` desde phpMyAdmin o por consola:

```bash
mysql -u usuario -p nombre_base_de_datos < database/init.sql
```

### 4. Verificar permisos de carpetas

```bash
chmod 755 logs/
chmod 755 cache/
```

---

## 🗄️ Base de Datos

**Servidor:** GreenGeeks (Hosting compartido)  
**Nombre:** `carruaje_tesa`  
**Usuario:** `carruaje_tesauser`  

### Tablas principales

| Tabla | Descripción |
|-------|-------------|
| `usuarios` | Usuarios del sistema con roles |
| `usuarios_log` | Historial de acciones sobre usuarios |
| `periodos` | Períodos académicos de Brightspace |
| `carreras` | Carreras por período |
| `clases` | Clases con datos de syllabus y calificaciones |
| `calificaciones_cache` | Caché de calificaciones por clase |
| `contenido_cache` | Caché de contenido/documentos por clase |
| `configuracion` | Configuración general del sistema |
| `logs_sincronizacion` | Logs de sincronización con Brightspace |

### Vista

| Vista | Descripción |
|-------|-------------|
| `vista_clases_resumen` | Clases activas con datos de período y carrera |

---

## 🔐 Autenticación y Roles

El sistema usa sesiones PHP con dos roles:

| Rol | Permisos |
|-----|----------|
| `ADMIN` | Acceso total: dashboard, gestión de usuarios, actualización de caché |
| `USUARIO` | Solo acceso al dashboard de visualización |



> ⚠️ **Cambiar la contraseña del super admin inmediatamente en producción.**

---

## 🔄 Flujo de la Aplicación

### 1. Autenticación OAuth 2.0 con Brightspace

```
Usuario accede → login.php → Sesión iniciada → index.php
                                                     ↓
                                          oauth_handler.php
                                          (obtiene/renueva token)
                                                     ↓
                                          api_brightspace.php
                                          (consume APIs)
```

### 2. Carga del Dashboard

```
index.php → get_periodos.php → [usuario selecciona período]
                                         ↓
                              get_carreras.php → [usuario selecciona carrera]
                                                          ↓
                                               get_clases.php
                                               (verifica caché → si vencido, consulta APIs)
                                                          ↓
                                               Retorna JSON → main.js renderiza tabla
```

### 3. Gestión de Usuarios (solo ADMIN)

```
usuarios.php → usuarios.js → api/usuarios/[acción].php → DB
```

---

## 📡 APIs de Brightspace Consumidas

| Función | Endpoint | Descripción |
|---------|----------|-------------|
| `getPeriodos()` | `/d2l/api/lp/{ver}/orgstructure/` | Lista de períodos académicos |
| `getClasesPorPeriodo()` | `/d2l/api/lp/{ver}/enrollments/orgunit/{id}/users/` | Clases por período |
| `getContenido()` | `/d2l/api/le/{ver}/{id}/content/toc` | Contenido/syllabus de una clase |
| `getCalificaciones()` | `/d2l/api/le/{ver}/{id}/grades/` | Calificaciones de una clase |

---

## 🛠️ Actualización del Sistema

### Despliegue de cambios

1. Hacer cambios en local y pushear a GitHub:
```bash
git add .
git commit -m "descripción del cambio"
git push origin main
```

2. En cPanel → **Git Version Control** → **Manage** → **Pull or Deploy** → **Update from Remote**

### Caché de navegador

Si se modifican archivos JS o CSS, actualizar el número de versión en `usuarios.php` e `index.php`:

```html
<!-- Cambiar ?v=3 por ?v=4, ?v=5, etc. -->
<script src="<?php echo ASSETS_URL; ?>/js/usuarios.js?v=3"></script>
```

---

## 🔧 Configuración del Servidor (GreenGeeks)

- **Hosting:** GreenGeeks (compartido)
- **cPanel:** Acceso con credenciales de la institución
- **Dominio:** `api.tesa.edu.ec`
- **Ruta en servidor:** `/home/carruaje/public_html/api.tesa.edu.ec/`
- **SSL:** AutoSSL activo (Let's Encrypt, renovación automática)
- **PHP:** 8.x

---

## 📝 Notas para el Desarrollador

- El archivo `.env` **nunca se sube a GitHub** (está en `.gitignore`). Debe crearse manualmente en el servidor.
- La base de datos no se versiona en Git (excepto `database/init.sql`).
- Los logs se guardan en la carpeta `logs/` (ignorada por Git).
- La caché se almacena en base de datos, no en archivos.
- Para obtener tokens de Brightspace manualmente usar `auth_manual.php` + Postman.

---

## 📞 Contacto del Proyecto Original

**Desarrollador:** Jeremy Vera  
**Repositorio:** https://github.com/Jeremyslen/tesa-syllabus-monitor  
**Institución:** Instituto Superior Tecnológico San Antonio (TESA)
**Correo:** jslen.vera.23@gmail.com
