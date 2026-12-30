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

## Konfiguracja OpenTelemetry z Grafana Cloud

Logujemy się na konto w [grafana.com](grafana.com).
W menu po lewej stronie wybieramy "Security" -> "Access Policies".
Klikamy "New access policy".

![Grafana access policies](images/claude/cloud-access-policies.png)

Wypełniamy formularz, zaznaczając następujące uprawnienia (Scopes):

* "metrics -> Write"

* "logs -> Write" i zapisujemy politykę.

Zapisujemy utworzoną politykę.

Następnie przy nowo utworzonej polityce klikamy "Add token", aby wygenerować token dostępowy.
Kopiujemy wygenerowany token – będzie potrzebny w dalszej konfiguracji.

Przechodzimy do wybranego stacka w Grafana Cloud (w moim przypadku jest to morawskim).
Na kafelku "OpenTelemetry" klikamy "Configure".

![Grafana opentelemetry configuration](images/claude/stack-opentelemetry-configuration.png)

Kopiujemy następujące wartości:

* OTLP Endpoint - adres, na który będą wysyłane dane telemetryczne.

* "Instance ID" - identyfikator instancji Grafana Cloud.

Aby uwierzytelnić się podczas wysyłania danych do endpointu OTLP, musimy przygotować token w formacie Base64.
W tym celu łączymy Instance ID oraz wygenerowany wcześniej token, oddzielając je dwukropkiem, a następnie kodujemy całość do Base64.

Wykonujemy polecenie - `echo -n "<INSTANCE_ID>:<glc_token>" | base64 -w0`

Otwieramy plik konfiguracyjny `~/.claude/settings.json`.
Dodajemy lub modyfikujemy sekcję `env`, uzupełniając ją o zmienne środowiskowe odpowiedzialne za konfigurację OpenTelemetry.

```
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "https://otlp-endpoint-z-grafany.net/otlp",
    "OTEL_EXPORTER_OTLP_HEADERS": "Authorization=Basic aaaaaabbbbbcccc=",
    "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE": "cumulative"
  }
}
```

W konfiguracji należy podmienić:

* `OTEL_EXPORTER_OTLP_ENDPOINT` - na skopiowany wcześniej adres OTLP Endpoint.

* `OTEL_EXPORTER_OTLP_HEADERS` - na nagłówek zawierający wygenerowany ciąg Base64.

[Claude Code integration for Grafana Cloud](https://grafana.com/docs/grafana-cloud/observe-and-act/monitor-infrastructure/integrations/integration-reference/integration-claude-code/)

[Terraform]()

### Dashboard

Pobieramy repozytorium jsonnet-libs `git clone https://github.com/grafana/jsonnet-libs.git`

W pobranym repozytorium tworzymy plik `Dockerfile` o następującej zawartości:

```
ARG GO_VERSION=1.27.5
ARG DEBIAN_RELEASE=trixie

FROM docker.io/library/golang:${GO_VERSION}-${DEBIAN_RELEASE} AS builder

ARG JSONNET_VERSION=v0.22.0
ARG MIXTOOL_VERSION=v0.0.0-20261104120920-4e5c50153476
ARG JB_VERSION=v0.6.1
ARG PINT_VERSION=v0.70.0
ARG GRR_VERSION=latest
ARG PROMTOOL_VERSION=3.2.0
ARG TARGETARCH

ENV CGO_ENABLED=0 GOBIN=/out

RUN go install github.com/google/go-jsonnet/cmd/jsonnet@${JSONNET_VERSION} \
 && go install github.com/google/go-jsonnet/cmd/jsonnetfmt@${JSONNET_VERSION} \
 && go install github.com/google/go-jsonnet/cmd/jsonnet-lint@${JSONNET_VERSION} \
 && go install github.com/monitoring-mixins/mixtool/cmd/mixtool@${MIXTOOL_VERSION} \
 && go install github.com/jsonnet-bundler/jsonnet-bundler/cmd/jb@${JB_VERSION} \
 && go install github.com/cloudflare/pint/cmd/pint@${PINT_VERSION} \
 && go install github.com/grafana/grizzly/cmd/grr@${GRR_VERSION}

RUN ARCH="${TARGETARCH:-$(go env GOARCH)}" \
 && curl -fsSL "https://github.com/prometheus/prometheus/releases/download/v${PROMTOOL_VERSION}/prometheus-${PROMTOOL_VERSION}.linux-${ARCH}.tar.gz" \
    | tar -xz -C /tmp \
 && mv "/tmp/prometheus-${PROMTOOL_VERSION}.linux-${ARCH}/promtool" /out/promtool


FROM docker.io/library/debian:${DEBIAN_RELEASE}-slim

# make: the mixin Makefiles; git + ca-certificates: `jb install`; findutils/diffutils: `make lint`.
RUN apt-get update \
 && apt-get install -y --no-install-recommends make git ca-certificates findutils diffutils \
 && rm -rf /var/lib/apt/lists/* \
 && git config --system --add safe.directory '*'

COPY --from=builder /out/ /usr/local/bin/

# Writable HOME so tools work when run with `-u $(id -u):$(id -g)`.
ENV HOME=/tmp
WORKDIR /work
CMD ["bash"]

```

Budujemy obraz kontenera `podman build -t tools .`

Następnie uruchamiamy kontener, który wygeneruje dashboard:

```
podman run --rm -it --userns=keep-id -v "$PWD":/work \
  -w /work/claude-code-mixin tools make build dashboards_out
```

Po zakończeniu generowania dashboard będzie dostępny w katalogu  `./claude-code-mixin/dashboards_out`.
Wygenerowany plik to `claudecode-overview.json`.
Jest to dashboard, który możemy zaimportować do Grafany.

Jeśli generowanie dashboardu odbywa się na maszynie wirtualnej Vagrant, możemy pobrać gotowy plik bezpośrednio na maszynę hosta, korzystając z polecenia:

```
vagrant ssh -- -T cat /home/vagrant/grafana/jsonnet-libs/claude-code-mixin/dashboards_out/claudecode-overview.json > claudecode-overview.json
```
