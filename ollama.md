# Ollama

`ollama` - umożliwia uruchamianie lokalnych modeli językowych (LLM) na własnym komputerze.

[Uruchom prywatne AI na zwykłym PC](https://www.youtube.com/watch?v=wTrnXE5LS_4)
[Uruchom prywatne AI na zwykłym PC (cz.2) - A może Ollama nie na Windows a na Ubuntu Server... ??](https://www.youtube.com/watch?v=hRk759LCQkw)
[Uruchom prywatne AI na zwykłym PC (cz.3) - Dorzucamy do Ollama: OpenWebUI + Perplexica + Shell-GPT](https://www.youtube.com/watch?v=VcN_Jad5KLI)

## Docker compose

```
services:
  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ./olama-data:/root/.ollama
  openwebui:
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - "3000:8080"
    environment:
      OLLAMA_BASE_URL: http://ollama:11434
    volumes:
      - ./open-webui:/app/backend/data

```

Uruchom stos poleceniem - `docker compose up -d`.
Wchodzimy do kontenera ollama `docker compose exec ollama bash`.
W kontenerze ollama pobieramy model llama3.2:3b: `ollama pull llama3.2:3b`.
[Lista dostępnych modeli do pobrania.](https://ollama.com/search)

Otwieramy przegladarkę i przechodzimy na stronę `localhost:3000`.
Zakładamy konto. Następnie możemy utworzyć czat wykorzystując pobrany model (do wybrania w lewym górnym rogu panelu z widokiem rozmowy).

## API

### Pobieranie listy dostępnych modeli

Za pomocą curl możemy pobrać dostępne modele Ollamy:

```
curl -s "${OLLAMA_BASE_URL:-http://localhost:11434}/api/tags" | jq -r '.models[].name'
```

### Wywołanie narzędzia

Do Ollamy możemy wysłać prompt razem z definicją narzędzia, np. `get_weather`

```
curl -s "${OLLAMA_BASE_URL:-http://localhost:11434}/api/chat" -H "Content-Type: application/json" -d '{
    "model": "qwen4:35b-a3b",
    "messages": [{"role": "user", "content": "Jaka jest pogoda w Krakowie? Użyj narzędzia."}],
    "tools": [{
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Zwraca pogodę dla miasta",
        "parameters": {
          "type": "object",
          "properties": {"city": {"type": "string"}},
          "required": ["city"]
        }
      }
    }]
  }'
```
