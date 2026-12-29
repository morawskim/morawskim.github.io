# Junie

[Junie](https://junie.jetbrains.com/) to agent AI do programowania od JetBrains.

[Ansible - junie](https://github.com/morawskim/provision-dev-servers/blob/master/workstation/localAccount/junie.yaml)

## Integracja z Ollama

Tworzymy katalog na konfiguracje niestandardowych modeli `mkdir -p .junie/models`.

Następnie tworzymy plik konfiguracyjny integracji z Ollama:

```
cat > .junie/models/ollama.json <<'EOF'
{
  "id": "qwen4:35b-a3b",
  "baseUrl": "http://localhost:11434/v1/chat/completions",
  "apiType": "OpenAICompletion"
}
EOF
```

Pole `id` w pliku JSON określa identyfikator modelu przekazywany w żądaniach do API Ollama.
Powinien odpowiadać nazwie modelu dostępnego w Ollama.

Za pomocą curl możemy pobrać dostępne modele Ollamy:

```
curl -s "${OLLAMA_BASE_URL:-http://localhost:11434}/api/tags" | jq -r '.models[].name'
```

Pole `baseUrl` wskazuje adres punktu końcowego API, z którym Junie będzie się komunikować.
W tym przypadku jest to lokalny serwer Ollama udostępniający API zgodne z formatem OpenAI.

Junie uruchamiamy z parametrem `--model`, wskazując profil zdefiniowany w katalogu `.junie/models`:

```
junie --model custom:ollama
```

Prefiks `custom:` informuje Junie, że korzystamy z niestandardowej konfiguracji modelu.
Nazwa ollama wskazuje profil konfiguracyjny, czyli nazwę pliku JSON bez rozszerzenia .json.

Junie należy uruchamiać z głównego katalogu projektu.
Dzięki temu będzie mógł odnaleźć lokalną konfigurację znajdującą się w katalogu `.junie/models`.

Możemy zdefiniować kilka profili konfiguracyjnych i przełączać się między nimi za pomocą parametru `--model`.
Każdy plik JSON definiuje osobny profil, który może wskazywać inny model lub serwer API.

```
.junie/
└── models/
    ├── ollama.json      → junie --model custom:ollama
    └── gufo.json        → junie --model custom:gufo
```

Jeśli podczas uruchamiania Junie z użyciem niestandardowego profilu modelu pojawi się błąd:

> Starting…Junie failed with the message: Unknown custom model profile: custom:ollama

Przyczyną może być brak zaufania do katalogu projektu.

Uruchamiamy Junie bez parametru `--model`.
Akceptujemy zaufanie do projektu, jeśli Junie wyświetli odpowiedni monit.
Po oznaczeniu projektu jako zaufanego ponownie uruchamiamy Junie, tym razem wskazując niestandardowy profil modelu.
Junie powinien teraz mieć możliwość odczytania lokalnej konfiguracji niestandardowego modelu z katalogu `.junie/models`.
