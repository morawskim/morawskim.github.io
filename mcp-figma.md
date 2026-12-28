# MCP Figma

Logujemy się na konto Figma.

W lewym górnym rogu klikamy ikonę swojego profilu, a następnie z menu wybieramy "Settings".

![figma settings](images/figma-mcp/settings.png)

W otwartym oknie przechodzimy do zakładki "Security" i klikamy przycisk "Generate new token".

![figma security tab](images/figma-mcp/security-tab.png)

W nowym oknie podajemy nazwę tokena, określamy datę jego wygaśnięcia oraz zaznaczamy następujące uprawnienia:

* file_content:read

* file_dev_resources:read

Następnie klikamy "Generate token".

Kopiujemy wygenerowany token i przekazujemy go jako zmienną środowiskową `FIGMA_API_KEY`.

Instalujemy i uruchamiamy Figma MCP za pomocą polecenia - `FIGMA_API_KEY=token npx -y figma-developer-mcp@v0.13.3 --port 3333`

[Przykładowy playbook Ansible](https://github.com/morawskim/provision-dev-servers/blob/e384686f9da07460c4e88f633a6a105765c9578e/server/vm-agent/tasks/mcp/figma.yml)
