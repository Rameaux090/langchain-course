# Práctica: variables de entorno (.env) con Ollama

## Qué hay en esta carpeta

| Archivo      | Qué es                                                              |
|--------------|---------------------------------------------------------------------|
| `.env`       | Tus variables: modelo, URL de Ollama, temperatura                   |
| `.gitignore` | Le dice a git qué archivos NO subir (incluido `.env`)               |
| `main.py`    | Script que verifica las 3 capas: dotenv → Ollama → LangChain        |

## Pasos

1. Copia los tres archivos a la raíz de tu proyecto (junto a `pyproject.toml`).

2. Abre `.env` y pon en `OLLAMA_MODEL` el nombre exacto que muestra `ollama list`.

3. Comprueba que git ignora tu `.env`:

   ```bash
   git status --short          # .env NO debe aparecer en la lista
   git check-ignore -v .env    # debe imprimir la regla del .gitignore que lo ignora
   ```

4. Ejecuta la verificación:

   ```bash
   uv run main.py
   ```

Si todo va bien verás los tres pasos en verde y una respuesta del modelo.
Si algo falla, el script te dirá exactamente qué capa es la que falla y qué comando soluciona.
