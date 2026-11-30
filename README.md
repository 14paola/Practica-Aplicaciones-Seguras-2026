# Aplicaciones Seguras UTP · Laboratorio FastAPI

Catálogo de módulos ficticios con SQLite en memoria. La práctica consiste en localizar defectos de mantenibilidad, triagear alertas y justificar el riesgo según el uso. Ejecuta el proyecto en tu equipo o en el entorno aislado del curso. Mantén la API en la interfaz local y evita publicarla.

## Arranque y pruebas

Desde la carpeta extraída, con Python 3.11 o posterior:

```shell
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -q
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

En PowerShell, activa el entorno con `.venv\Scripts\Activate.ps1`. Abre `http://127.0.0.1:8000/docs` para consultar el catálogo.

## Actividad

1. Escanea la carpeta `app` siguiendo el procedimiento de tu instancia local de SonarQube. Anota la edición, versión, perfil de Python y reglas activas.
2. Revisa **Issues** y **Security Hotspots**. Para cada hallazgo registra regla, archivo, línea, impacto y corrección propuesta. Justifica si el contexto de uso convierte un hotspot en un riesgo.
3. Corrige dos problemas de mantenibilidad, repite las pruebas y vuelve a escanear con el mismo perfil. Compara ambos informes.

## Referencia para el docente

Estas son reglas candidatas. El proyecto se entrega sin un escaneo de SonarQube ejecutado. Comprueba la disponibilidad y activación de cada regla en el perfil de Python de la instancia.

| Regla | Patrón en el código | Condición de detección |
| --- | --- | --- |
| [S1481](https://rules.sonarsource.com/python/RSPEC-1481/) | Variable local sin uso en `app/main.py` | Regla activa |
| [S1172](https://rules.sonarsource.com/python/RSPEC-1172/) | Parámetro ignorado en `app/main.py` | Regla activa |
| [S3923](https://rules.sonarsource.com/python/RSPEC-3923/) | Ramas condicionales idénticas en `app/main.py` | Regla activa |
| [S1192](https://rules.sonarsource.com/python/RSPEC-1192/) | Literal de estado repetido en `app/main.py` | Regla activa y umbral de ocurrencias compatible |
| [S4790](https://rules.sonarsource.com/python/RSPEC-4790/) | MD5 sobre un dato fijo en `app/muestras.py` | Hotspot si la regla está activa |
| [S2245](https://rules.sonarsource.com/python/RSPEC-2245/) | Generador pseudoaleatorio en `app/muestras.py` | Hotspot si la regla está activa |

Las muestras de MD5 y aleatoriedad funcionan fuera de las rutas y usan datos de demostración. Discute qué cambiaría si se usaran para proteger contraseñas o emitir credenciales. Los casos propuestos dependen de reglas estáticas de Python y su perfil. La actividad no requiere reglas comerciales de análisis de flujo de datos. Consulta la [documentación de perfiles](https://docs.sonarsource.com/sonarqube-server/2025.4/quality-standards-administration/managing-quality-profiles/understanding-quality-profiles) para verificar qué está activo en tu instancia.
