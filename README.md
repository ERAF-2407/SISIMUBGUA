# SISIMUBGUA

SISIMUBGUA es un sistema de gestión y registro desarrollado con **Django**. El proyecto proporciona una base sólida para aplicaciones administrativas, utilizando la plantilla **Gentelella** (basada en Bootstrap) para ofrecer una interfaz de usuario profesional y receptiva.

## 🚀 Características

- **Panel Administrativo:** Interfaz moderna basada en Gentelella Admin Template.
- **Estructura Modular:** Organizado siguiendo las mejores prácticas de Django.
- **Frontend Integrado:** Incluye Bootstrap, Font Awesome, jQuery y varios plugins (Chart.js, Flot, iCheck, etc.).
- **Preparado para CRUD:** Estructura de menús lista para implementar operaciones de Listar, Agregar, Actualizar y Eliminar.

## 🛠️ Tecnologías Utilizadas

- **Backend:** [Django 4.1.6](https://www.djangoproject.com/) (Python 3.10)
- **Frontend:** [Gentelella Admin Template](https://colorlib.com/polygon/gentelella/index.html) (Bootstrap 4)
- **Base de Datos:** SQLite (Predeterminado)

## 📁 Estructura del Proyecto

```text
SISIMUBGUA2/
├── sisimubgua_project/       # Directorio raíz de Django
│   ├── sisimubgua_app/       # Aplicación principal (Lógica, Templates, Static)
│   │   ├── static/           # Archivos CSS, JS e Imágenes (Gentelella)
│   │   ├── templates/        # Plantillas HTML (Base e Index)
│   │   └── ...
│   ├── sisimubgua_project/   # Configuración del proyecto (settings.py, urls.py)
│   └── manage.py             # Script de gestión de Django
└── venv/                     # Entorno virtual de Python
```

## ⚙️ Instalación y Configuración

Sigue estos pasos para configurar el proyecto localmente:

### 1. Clonar el repositorio
```bash
git clone <URL_DEL_REPOSITORIO>
cd SISIMUBGUA2
```

### 2. Configurar el entorno virtual
Si ya existe la carpeta `venv`, actívala:
```bash
# En Linux/macOS
source venv/bin/activate

# En Windows
venv\Scripts\activate
```

Si no existe, créala e instala Django:
```bash
python -m venv venv
source venv/bin/activate  # o venv\Scripts\activate
pip install django==4.1.6
```

### 3. Realizar migraciones
```bash
cd sisimubgua_project
python manage.py migrate
```

### 4. Iniciar el servidor de desarrollo
```bash
python manage.py runserver
```

El sistema estará disponible en `http://127.0.0.1:8000/`.

## 🖥️ Uso

Al acceder a la aplicación, serás recibido por el Dashboard principal. El menú lateral permite la navegación entre las diferentes secciones (actualmente configuradas como marcadores de posición para futuras funcionalidades CRUD).

---
Desarrollado como base para sistemas de registro y gestión institucional.
