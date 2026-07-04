# PyWeatherAPICall

Versión Python de WeatherAPICall — una aplicación web sencilla en **Flask** que consulta el clima actual de una ciudad usando la API de [Weatherbit](https://www.weatherbit.io/).

## Funcionalidad

- Al ingresar a la página principal (`/`), muestra el clima actual de **La Plata** (ciudad por defecto).
- Permite consultar el clima actual de cualquier otra ciudad mediante la ruta `/city/<ciudad>`.
- Los datos mostrados incluyen:
  - Nombre de la ciudad
  - Temperatura (°C)
  - Presión atmosférica (hPa)
  - Cobertura nubosa (%)
  - Ícono y descripción de la condición climática

## Estructura del proyecto

```
PyWeatherAPICall/
├── app.py                  # Aplicación Flask: rutas y lógica de consulta a la API
├── Templates/
│   └── index.html          # Plantilla HTML que renderiza el clima actual
├── requirements.txt        # Dependencias del proyecto
└── .github/workflows/      # Workflow de CI/CD para despliegue en Azure Web Apps
```

## Rutas disponibles

| Ruta | Descripción |
|------|-------------|
| `/` | Muestra el clima actual de La Plata (ciudad por defecto) |
| `/city/<city>` | Muestra el clima actual de la ciudad indicada |

## Requisitos

- Python 3.13
- [Flask](https://flask.palletsprojects.com/) 2.2.2
- [requests](https://docs.python-requests.org/) 2.30.0

## Instalación y ejecución local

1. Clonar el repositorio:
   ```bash
   git clone <url-del-repositorio>
   cd PyWeatherAPICall
   ```
2. Crear y activar un entorno virtual (opcional pero recomendado):
   ```bash
   python -m venv venv
   source venv/bin/activate  # En Windows: venv\Scripts\activate
   ```
3. Instalar las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
4. Configurar la API key de Weatherbit (ver sección de configuración abajo).
5. Ejecutar la aplicación:
   ```bash
   python app.py
   ```
6. Abrir el navegador en `http://localhost:5000`.

## Configuración de la API key

La aplicación utiliza la API de Weatherbit (`http://api.weatherbit.io/v2.0/current`), que requiere una API key.

> ⚠️ **Nota de seguridad:** actualmente la API key está escrita directamente en `app.py`. Se recomienda moverla a una variable de entorno (por ejemplo, usando `os.environ.get("WEATHERBIT_API_KEY")`) y no versionarla en el repositorio.

## Despliegue

El proyecto incluye un workflow de GitHub Actions (`.github/workflows/master_pyweather.yml`) que:

1. Instala las dependencias sobre Python 3.13.
2. Empaqueta la aplicación.
3. Despliega automáticamente a Azure Web App (`pyWeather`) en cada push a la rama `master`.
