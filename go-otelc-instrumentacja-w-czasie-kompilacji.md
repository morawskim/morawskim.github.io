# Go otelc - instrumentacja w czasie kompilacji

OpenTelemetry ogłosiło wydanie pierwszej wersji instrumentacji w czasie kompilacji dla Go - [Announcing v1 of OpenTelemetry Go Compile-Time Instrumentation](https://opentelemetry.io/blog/2026/go-compile-time-instrumentation-v1/).

Narzędzie `otelc` integruje się ze standardowym toolchainem Go i podczas kompilacji wstrzykuje kod instrumentacji.
Nie wymaga to zmian w kodzie źródłowym ani agenta działającego w czasie wykonania.
Wersja v1 obsługuje m.in. `net/http`, `database/sql`, gRPC, Redis oraz metryki środowiska uruchomieniowego Go - [Libraries and frameworks instrumented out of the box](https://opentelemetry.io/docs/zero-code/go/compile-time/supported-libraries/).

W najprostszym przypadku wystarczy zastąpić `go build` poleceniem `otelc go build`.

## Instrumentacja

Dodajemy `otelc` jako zależność narzędziową - `go get -tool go.opentelemetry.io/otelc/tool/cmd/otelc@latest`.

Dzięki temu cały zespół i CI korzysta z tej samej wersji, bez instalowania czegokolwiek globalnie.

Następnie budujemy aplikację z automatyczną instrumentacją - `go tool otelc go build -o myapp main.go`

Aplikację uruchamiamy ze standardowymi zmiennymi środowiskowymi OpenTelemetry:

```
OTEL_LOG_LEVEL=debug OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318 OTEL_SERVICE_NAME=myapp ./myapp
```

[Dokumentacja](https://opentelemetry.io/docs/zero-code/go/compile-time/getting-started/)

## Instrumentacja z zachowaniem `go build`

Jeśli w projekcie nie chcemy lub nie możemy zmienić polecenia budowania, możemy przekazać `otelc` do `go build` przez zmienną środowiskową `GOFLAGS`.

[Keep using go build](https://opentelemetry.io/docs/zero-code/go/compile-time/getting-started/#keep-using-go-build)

Przykładowy fragment pliku Makefile:

```
OTELC := $(shell env -u GOFLAGS go tool -n otelc)
export GOFLAGS += '-toolexec=$(OTELC) toolexec'

otelc-setup:
	env -u GOFLAGS go tool otelc setup

build: otelc-setup
	go build -ldflags "$(LDFLAGS)" -o gosmtp .

```

Dodajemy `otelc` jako zależność narzędziową - `go get -tool go.opentelemetry.io/otelc/tool/cmd/otelc@latest`.

Dzieki Makefile przy budowaniu zostanie automatycznie wywołane polecenie `otelc setup`.
Plik `otel.instrumentation.go` dodajemy do systemu kontroli wersji.
Zaś plik `otelc.runtime.go` może być ignorowany, ponieważ zgodnie z nagłówkiem nie jest przeznaczony do modyfikacji.

Po zbudowaniu aplikacji możemy ją uruchomić ze standardowymi zmiennymi środowiskowymi OpenTelemetry:

`OTEL_LOG_LEVEL=debug OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318 OTEL_SERVICE_NAME=myapp ./myapp`

## Jaeger

Przykładowa usługa Jaeger do odbierania i przeglądania traces.

```
services:
  jaeger:
    image: jaegertracing/jaeger:latest # Jaeger v2.23.0 (all-in-one by default)
    network_mode: host
    # Listening on the host:
    #   4317  - OTLP gRPC (OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317)
    #   4318  - OTLP HTTP
    #   16686 - UI        (http://localhost:16686)
```
