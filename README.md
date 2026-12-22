# repo-analyzer

Agente de IA que analiza un repositorio de Git. Le pasás la URL y devuelve un reporte con qué hace el proyecto, qué tecnologías usa y tres sugerencias de mejora.

## Cómo funciona

1. Clona el repositorio en una carpeta temporal.
2. El modelo (`llama-3.3-70b-versatile`, en Groq) decide qué explorar con dos herramientas:
   - `listar_archivos`: devuelve los archivos del repositorio.
   - `leer_archivo`: devuelve el contenido de un archivo.
3. El programa ejecuta cada herramienta y le devuelve el resultado, hasta que el modelo escribe el reporte.

## Requisitos

- Python 3 y Git
- Una API key de [Groq](https://console.groq.com/keys)

## Uso

```bash
python3 -m venv venv
source venv/bin/activate
pip install groq python-dotenv GitPython
echo "GROQ_API_KEY=tu_clave" > .env
python agent.py
```

El programa pide la URL del repositorio.

## Limitaciones

- Lista como máximo 50 archivos y lee los primeros 3000 caracteres de cada uno.
- No restringe las rutas que puede leer el modelo, así que conviene usarlo solo con repositorios de confianza.
