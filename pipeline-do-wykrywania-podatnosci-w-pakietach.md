# Pipeline do wykrywania podatności w pakietach

## PHP

Do wykrywania podatności w pakietach PHP możemy wykorzystać narzędzie `composer`.
Za pomocą polecenia `composer audit --abandoned=report --locked` możemy wygenerować raport zawierający informacje o wykrytych podatnościach.

Dzięki parametrowi `--locked` nie musimy pobierać zależności.
Audyt bazuje na wersjach pakietów zapisanych w pliku `composer.lock`.
Takie rozwiązanie działa znacznie szybciej i pozwala uniknąć potencjalnych problemów, np. z limitami zapytań API.

Do wykonania audytu możemy więc wykorzystać oficjalny obraz kontenera `composer:2`.

### Bitbucket

Przykładowa definicja kroku w pipeline.

W przypadku uruchomienia pipeline dla Pull Requesta wykrycie podatności nie powoduje niepowodzenia całego pipeline.
Dzięki temu kolejne kroki mogą zostać wykonane niezależnie od wyniku audytu.

W przypadku ręcznego lub harmonogramowego uruchomienia pipeline wykrycie podatności powoduje jego przerwanie.
Dodatkowo, oprócz powiadomienia na Slacku, zostanie wysłana wiadomość e-mail.

```
definitions:
  steps:
    - step: &composerAudit
        name: "Audit composer packages"
        image: composer:2
        script:
          - AUDIT_EXIT_CODE=0
          - composer audit --abandoned=report --locked --no-ansi > composer-audit.txt 2>&1 || AUDIT_EXIT_CODE=$?
          - cat composer-audit.txt
          - |
            if [ "$AUDIT_EXIT_CODE" -ne 0 ] && [ "${SEND_TO_SLACK:-0}" = "1" ]; then
              cat composer-audit.txt | php ./infra/scripts/composerAuditMessage.php | curl -sS --fail-with-body -X POST -H 'Content-type: application/json' --data @- "$SLACK_WEBHOOK_URL" || echo "Nie udało się wysłać wiadomości na Slack"
            fi
          - exit $AUDIT_EXIT_CODE
pipelines:
  pull-requests:
    '**':
      - parallel:
          - step:
              <<: *composerAudit
              on-fail:
                strategy: ignore
  custom:
    audit:
      - variables:
          - name: SEND_TO_SLACK
            default: "1"
            allowed-values:
              - "0"
              - "1"
      - parallel:
          - step: *composerAudit
```

#### Skrypt do wysyłania powiadomień

Poniższy skrypt przygotowuje wiadomość w formacie JSON, którą następnie można przekazać do Slack Webhook.

```
<?php

const MAX_AUDIT_LENGTH = 11000;

$repo = getenv("BITBUCKET_REPO_SLUG");
$branch = getenv("BITBUCKET_BRANCH");
$pipelineUrl = sprintf(
    "https://bitbucket.org/%s/%s/pipelines/results/%s",
    getenv("BITBUCKET_WORKSPACE"),
    $repo,
    getenv("BITBUCKET_BUILD_NUMBER"),
);
$audit = trim(stream_get_contents(STDIN));
$audit = str_replace("`", "", $audit);

if (mb_strlen($audit) > MAX_AUDIT_LENGTH) {
    $audit = mb_substr($audit, 0, MAX_AUDIT_LENGTH) . "\n… (wynik przycięty, pełny log w pipeline)";
}

$markdown = sprintf(
    "### ⚠️ Composer audit\n**Repo:** %s  \n**Branch:** %s  \n**Pipeline:** [#%s](%s)\n\n```\n%s\n```",
    $repo,
    $branch,
    getenv("BITBUCKET_BUILD_NUMBER"),
    $pipelineUrl,
    $audit,
);

echo json_encode([
    "text" => sprintf("⚠️ Composer audit - %s (%s): %s", $repo, $branch, $pipelineUrl),
    "blocks" => [
        ["type" => "markdown", "text" => $markdown],
    ],
], JSON_INVALID_UTF8_SUBSTITUTE | JSON_THROW_ON_ERROR);
```

## Node.js

Sposób wykrywania podatności w pakietach Node.js zależy od wykorzystywanego menedżera pakietów.
W przypadku korzystania z `npm` i pliku `package-lock.json` możemy wykorzystać polecenie `npm audit`.


Za pomocą polecenia `npm audit --audit-level=moderate --package-lock-only --no-update-notifier`
możemy wygenerować raport zawierający informacje o wykrytych podatnościach o priorytecie co najmniej `moderate`.

Dzięki parametrowi `--package-lock-only` nie musimy instalować zależności.

Dzięki parametrowi `--package-lock-only` nie musimy pobierać zależności.
Audyt bazuje na wersjach pakietów zapisanych w pliku `package-lock.json`.

Do wykonania audytu możemy więc wykorzystać oficjalny obraz kontenera `node:24-alpine`.

