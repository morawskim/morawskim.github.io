# MCP Asana

Przechodzimy na stronę [My apps](https://app.asana.com/0/my-apps)

W sekcji "Personal access tokens" klikamy przycisk "Create new token".

![asana my app](images/asana/my-app.png)

W otwartym oknie podajemy nazwę tokena, np. `MCP`, akceptujemy regulamin, a następnie generujemy token.

Kopiujemy wygenerowany token i przekazujemy go jako zmienną środowiskową `ASANA_PAT`.

Instalujemy i uruchamiamy Asana MCP za pomocą polecenia - `ASANA_PAT=token npx -y @jtalk22/asana-mcp@v1.0.1`

Jeśli chcemy korzystać wyłącznie z narzędzi odczytu (bez możliwości wprowadzania zmian w Asanie), ustawiamy dodatkowo zmienną środowiskową `ASANA_MCP_TOOLS=read`

Jeśli chcemy korzystać z MCP w trybie HTTP, musimy użyć serwera proxy, np. [mcp-proxy](https://www.npmjs.com/package/mcp-proxy).

Uruchamiamy go za pomocą polecenia `npx -y mcp-proxy --port 3334 --- npx -y @jtalk22/asana-mcp@v1.0.1`

[Przykładowy playbook Ansible](https://github.com/morawskim/provision-dev-servers/blob/e384686f9da07460c4e88f633a6a105765c9578e/server/vm-agent/tasks/mcp/asana.yml)
