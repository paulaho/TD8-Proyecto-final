# MENTO — Entrenamiento de regulación emocional con IA

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white) ![Flet](https://img.shields.io/badge/Flet-0.86.5-6750A4) ![Supabase](https://img.shields.io/badge/Supabase-Base_de_datos-3ECF8E?logo=supabase&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-IA-4285F4?logo=google&logoColor=white)

Aplicación gamificada para entrenar la regulación emocional mediante la **reevaluación cognitiva (cognitive reappraisal)**, con especial énfasis en la estrategia **Reconstrual**: ampliar la interpretación de una situación sin negar los hechos ni minimizar las emociones.

Proyecto final de **TD8 — Licenciatura en Tecnología Digital, Universidad Torcuato Di Tella**. El aporte de TD8 consistió en ampliar y mejorar una aplicación existente, no en desarrollarla desde cero. El trabajo se centró en incorporar generación dinámica de ejercicios, evaluación de respuestas con inteligencia artificial, dificultad progresiva, personalización y mejoras de navegación, interfaz y continuidad de uso.

## Contenido

- [Funcionalidades](#funcionalidades)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Instalación](#instalación)
- [Configuración](#configuración)
- [Base de datos](#base-de-datos)
- [Ejecución](#ejecución)
- [Alcance y consideraciones](#alcance-y-consideraciones)
- [Documentación y autoría](#documentación-y-autoría)

## Funcionalidades

### Entrenamiento con IA

| Modalidad | Descripción |
| --- | --- |
| **Desafíos rápidos** | Ejercicios de opción múltiple con una respuesta marcada como correcta y retroalimentación inmediata. |
| **Escribí tu mirada** | Ejercicios de escritura en los que el usuario formula un contraargumento y una nueva reinterpretación. La IA evalúa las respuestas y ofrece feedback, reintentos y ejemplos de resolución. |

Ambas modalidades incluyen cuatro categorías: **Familia, Salud, Vínculos y Trabajo o estudio**. Los módulos de generación producen tandas de tres ejercicios; la evaluación inicial de Escritura también se realiza en tandas de tres.

### Personalización y progresión

- Cuestionario inicial sobre el contexto cotidiano y la familiaridad con la regulación emocional, con preguntas adicionales opcionales.
- Cinco bandas de dificultad. En opción múltiple, se modifica la composición de los distractores y la cantidad de alternativas (entre cuatro y siete). En escritura, se ajustan las situaciones, el andamiaje y los criterios de evaluación.
- La personalización contextual adapta los escenarios al perfil del usuario. El historial de desempeño orienta ejercicios posteriores; ninguno de estos mecanismos modifica las reglas de dificultad fijadas por nivel.
- Precarga en segundo plano, coordinación de solicitudes a Gemini y reintentos ante errores temporales.
- Validación estructural de las respuestas del modelo mediante Pydantic y reglas adicionales en Python. En Desafíos se comprueban, entre otros aspectos, la cantidad de alternativas, la identificación de una única respuesta correcta y la ausencia de opciones duplicadas. La coherencia conceptual con Reconstrual y la plausibilidad de los distractores se revisaron manualmente durante el desarrollo.

### Otras funcionalidades

- Registro y seguimiento de situaciones emocionales.
- Chequeos de bienestar mediante WHO-5.
- Meditación guiada con audio.
- Consejos, jardín de recompensas, racha y personalización visual.
- Inicio de sesión con correo y contraseña o Google (si está configurado).
- Persistencia de perfiles, sesiones y progreso en Supabase.

## Tecnologías

| Tecnología | Uso |
| --- | --- |
| Python 3.13 | Lógica de la aplicación |
| Flet 0.86.5 | Interfaz de usuario |
| Flet Audio | Reproducción de meditaciones |
| Google Gemini API (`google-genai`) | Generación y evaluación de ejercicios con `gemini-3.5-flash-lite` |
| Pydantic | Validación de respuestas estructuradas |
| Supabase / PostgreSQL | Persistencia mediante API REST |
| Requests | Comunicación HTTP con Supabase |
| python-dotenv | Carga de variables de entorno |
| Uvicorn / Flet Web | Ejecución en navegador mediante ASGI |

## Estructura del proyecto

```text
TD8-Proyecto-final/
├── app.py                         # Interfaz, navegación y flujo principal
├── test_inicial.py                # Cuestionario de personalización
├── requirements.txt               # Dependencias de Python
├── .gitignore                     # Exclusiones de Git
├── assets/                        # Imágenes, iconos y audios
├── dre/                           # Módulos de lógica y persistencia
│   ├── __init__.py
│   ├── config.py                  # Configuración y credenciales
│   ├── ia_niveles.py              # Generación de opción múltiple
│   ├── ia_texto_libre.py          # Generación y evaluación de escritura
│   ├── dificultad_contraargumento.py
│   ├── fallas_contraargumento.py
│   ├── mento_gemini_control.py     # Coordinación y reintentos de IA
│   ├── seguridad.py              # Hash de contraseñas y detección de riesgo
│   ├── meditacion.py             # Catálogo de prácticas guiadas
│   ├── mento.py                  # Categorías y contenido de entrenamiento
│   ├── tema.py                   # Paleta visual
│   ├── bienestar.py
│   ├── contenido.py
│   ├── gamificacion.py
│   ├── historial.py
│   ├── recomendaciones.py
│   ├── reflexion.py
│   ├── tipos_situacion.py
│   └── supabase_*.py              # Acceso a la base de datos
├── supabase_*.sql                 # Ocho scripts de creación de tablas
├── banco_situaciones_reappraisal.md
├── BIBLIOGRAFIA.md
└── README.md
```

## Instalación

### 1. Requisitos previos

Tener instalado Python 3.13 y Git. Para utilizar las funcionalidades conectadas se necesitan credenciales de Supabase y Gemini.

### 2. Clonar el repositorio

```bash
git clone https://github.com/paulaho/TD8-Proyecto-final.git
cd TD8-Proyecto-final
```

### 3. Crear y activar un entorno virtual

**macOS / Linux**

```bash
python3.13 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 4. Instalar las dependencias

```bash
python -m pip install -r requirements.txt
```

## Configuración

Crear un archivo llamado `.env` en la raíz del proyecto, junto a `app.py`. Completar las variables con credenciales propias o facilitadas de forma privada por las autoras.

```dotenv
SUPABASE_URL=https://tu-proyecto.supabase.co
SUPABASE_KEY=tu_clave_de_supabase
GEMINI_API_KEY=tu_clave_de_gemini

# Opcionales: inicio de sesión con Google
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URL=
```

| Variable | Descripción |
| --- | --- |
| `SUPABASE_URL` | URL del proyecto de Supabase |
| `SUPABASE_KEY` | Clave de API con los permisos necesarios para la aplicación |
| `GEMINI_API_KEY` | Clave de Google Gemini API |
| `GOOGLE_*` | Credenciales y URL de redirección para Google OAuth, si se utiliza |

Las credenciales de Supabase se gestionan desde [Supabase Dashboard](https://supabase.com/dashboard). La clave de Gemini se puede obtener en [Google AI Studio](https://aistudio.google.com/apikey). Para Google OAuth se requiere configurar un cliente y su URI de redirección correspondiente.

> **Importante:** no subir el archivo `.env` ni compartir claves privadas en GitHub. El repositorio excluye este archivo mediante `.gitignore`.

## Base de datos

Si se utiliza una base de datos nueva, crear un proyecto de Supabase y ejecutar los siguientes scripts desde su **SQL Editor**, en este orden. Si se utiliza una base ya configurada, no es necesario recrear las tablas.

| Orden | Script | Datos almacenados |
| --- | --- | --- |
| 1 | `supabase_usuarios_regulacion.sql` | Usuarios y perfiles |
| 2 | `supabase_temas_seguimiento.sql` | Temas emocionales |
| 3 | `supabase_ejercicios_reappraisal.sql` | Ejercicios de reevaluación |
| 4 | `supabase_progreso_juegos_reappraisal.sql` | Progreso de juegos |
| 5 | `supabase_juegos_texto_libre.sql` | Sesiones de escritura y evaluaciones |
| 6 | `supabase_reportes_emocionales.sql` | Reportes emocionales |
| 7 | `supabase_chequeos_bienestar.sql` | Chequeos WHO-5 |
| 8 | `supabase_meditaciones.sql` | Sesiones de meditación |

El orden respeta las dependencias entre tablas. Para la evaluación académica, utilizar una base de prueba con datos ficticios y revisar sus permisos de acceso antes de habilitar usuarios reales.

## Ejecución

### Aplicación de escritorio

Con el entorno virtual activado y desde la raíz del proyecto:

```bash
python app.py
```

También se puede abrir `app.py` en Visual Studio Code, seleccionar el intérprete de `.venv` y utilizar el botón de ejecución de Python.

### Aplicación web local (opcional)

**macOS / Linux**

```bash
FLET_WEB=true python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

**Windows (PowerShell)**

```powershell
$env:FLET_WEB = "true"
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

Abrir [http://127.0.0.1:8000](http://127.0.0.1:8000) en el navegador. Para detener el servidor, presionar `Ctrl+C`. En PowerShell, ejecutar `Remove-Item Env:FLET_WEB` antes de volver al modo escritorio.

La ejecución local no requiere una cuenta de Render ni un despliegue público.

### Problemas frecuentes

| Problema | Qué revisar |
| --- | --- |
| No se encuentra un módulo | Activar `.venv` e instalar `requirements.txt`. |
| No se generan ejercicios | Revisar `GEMINI_API_KEY`, conexión a internet y disponibilidad de la API. |
| No se guardan datos | Revisar las credenciales, tablas y permisos de Supabase. |
| No se abre la ventana de escritorio | Comprobar que `FLET_WEB` no esté habilitada. |

## Alcance y consideraciones

El proyecto se enfocó en el desarrollo tecnológico de la herramienta. Las pruebas realizadas durante el desarrollo fueron principalmente funcionales y manuales. Quedan pendientes la evaluación sistemática de la calidad del contenido, las mediciones reproducibles de rendimiento y costo por usuario, las pruebas de concurrencia y los estudios con usuarios para evaluar su impacto.

MENTO es un prototipo académico de entrenamiento emocional, no una herramienta de diagnóstico ni un sustituto de la atención profesional. La generación y evaluación con IA pueden producir errores; las validaciones estructurales no garantizan la calidad psicológica de cada respuesta. La detección de señales de riesgo se basa en reglas y frases predefinidas, por lo que no constituye una evaluación clínica.

La aplicación utiliza servicios externos para generar ejercicios y persistir información. Antes de un uso público con datos reales, se requiere revisar la privacidad, los permisos de Supabase (incluidas las políticas de Row Level Security), el tratamiento de datos enviados a Gemini y realizar una evaluación sistemática con usuarios.

## Documentación y autoría

- [Bibliografía](BIBLIOGRAFIA.md): fundamentos teóricos y referencias.
- [Banco de situaciones](banco_situaciones_reappraisal.md): ejemplos de situaciones de reevaluación cognitiva.

**Autoras:** Josefina Casas Pardo y Paula Ho.  
**Supervisor:** Silvio Musolino.  
**Universidad:** Universidad Torcuato Di Tella — Licenciatura en Tecnología Digital, TD8.

### Agradecimientos

A Silvio Musolino, por su acompañamiento, dedicación y devoluciones durante el proyecto, y a Gaby y Fede, proponentes del proyecto, por compartir sus conocimientos y orientar nuestro trabajo.
