# diarization-project

Transcripción con diarización (quién habla y cuándo) en local, usando
[Cohere Transcribe 2 Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)
para el texto y, en una siguiente etapa, un modelo de diarización para los hablantes.

## Requisitos

- [uv](https://docs.astral.sh/uv/) instalado (`brew install uv` en macOS).
- Python 3.13: uv lo descarga solo si no lo tienes.
- ~1,5 GB libres para el modelo.
- Probado en Mac con Apple Silicon (M4 Pro). En Mac usa la GPU vía MPS; en otros equipos corre en CPU.

## 1. Instalar el entorno

```bash
git clone <url-del-repo>
cd diarization-project
uv sync
```

`uv sync` crea `.venv/` con las versiones exactas de `uv.lock` (incluye `transformers` 5.27.1, que ya trae soporte
nativo para Transcribe 2, y Jupyter para los notebooks).

## 2. Descargar el modelo

Los pesos **no están en el repositorio** (`models/` está en `.gitignore`). Cada persona los descarga una vez:

```bash
uv run hf download CohereLabs/cohere-transcribe-2.0-nano --local-dir models/cohere-transcribe-2.0-nano
```

Verifica que la carpeta tenga, entre otros, `config.json`, `model.safetensors` (~912 MB) y `tokenizer.json`:

```bash
ls -lh models/cohere-transcribe-2.0-nano
```

### Token de Hugging Face (opcional)

El modelo es público (licencia Apache 2.0) y se descarga sin cuenta. Si aparece el aviso
*"You are sending unauthenticated requests"*, es solo informativo: con un token la descarga es más rápida
y con más margen de uso.

1. Crea un token de tipo **Read** en <https://huggingface.co/settings/tokens>.
2. Inicia sesión una vez (el token queda guardado en tu usuario, fuera del proyecto):

   ```bash
   uv run hf auth login
   ```

No guardes el token en el código ni en archivos del repositorio. Si prefieres `.env` (ya está en `.gitignore`),
ten en cuenta que `hf` no lo lee solo: hay que usar `uv run --env-file .env hf download ...`.

## 3. Probar el modelo

```bash
uv run jupyter lab
```

Abre `notebooks/01_transcribe_nano.ipynb` (o ábrelo en VS Code con el kernel de `.venv`) y corre las celdas en orden.
Si el modelo no está descargado, la primera celda de descarga lo baja a la misma carpeta.

El notebook muestra:

- el texto en modo `verbatim` (con muletillas) y en modo `clean` (sin muletillas);
- las marcas de tiempo por palabra, que se guardan en `reports/transcribe_nano_words.json`.

Sin audio propio, usa una muestra en español de 10 s que viene con el modelo
(`models/cohere-transcribe-2.0-nano/tests/audio/`). Para usar tu audio, ponlo en `data/` y cambia la variable `AUDIO`.

## Estructura

```
data/        audios de prueba (ignorados por git)
docs/        imágenes y material de documentación
models/      pesos de los modelos (ignorados por git)
notebooks/   notebooks de prueba
reports/     salidas generadas (transcripciones, tiempos)
src/         código del paquete
tests/       pruebas
```
