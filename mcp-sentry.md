# MCP Sentry

Przechodzimy na stronę [Personal Tokens](https://sentry.io/settings/account/api/auth-tokens/).

Zaznaczamy następujące uprawnienia:

* Project: Read

* Issue & Event: Read

* Organization: Read


W sekcji "Permissions Preview" powinno pojawić się podsumowanie wybranych uprawnień.
W tym przypadku powinno ono wyglądać następująco:

> Your token will have the following scopes.
event:read, org:read, project:read

Klikamy "Create token".

Utworzony token kopiujemy i przekazujemy podczas uruchamiania Sentry MCP Server za pomocą zmiennej środowiskowej`SENTRY_AUTH_TOKEN`.

`npx -y @sentry/mcp-server@4.9.0`

[Ansible]()
