# Claude Code

## Uwierzytelnianie za pomocą tokena OAuth

W potokach CI oraz środowiskach, w których interaktywne logowanie przez przeglądarkę nie jest dostępne, można użyć tokena OAuth ważnego przez rok.

Token generujemy poleceniem `claude setup-token`

Token należy zapisać w bezpiecznym miejscu.
W razie potrzeby można go później unieważnić na stronie [https://claude.ai/settings/claude-code](https://claude.ai/settings/claude-code).

Aby użyć tokena, ustawiamy zmienną środowiskową `CLAUDE_CODE_OAUTH_TOKEN` - `export CLAUDE_CODE_OAUTH_TOKEN=<token>`

Następnie uruchamiamy `claude`.
Sesja zostanie uwierzytelniona za pomocą tokena, bez logowania przez przeglądarkę.

[Generate a long-lived token](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token)
