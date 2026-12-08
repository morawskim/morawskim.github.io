# nfpm, Golang i ldflags

W ramach projektu gosmtp chciałem zapewnić jedno źródło dla wersji aplikacji.
Wersja powinna być wykorzystywana zarówno podczas budowania aplikacji w Go, jak i podczas tworzenia pakietów instalacyjnych DEB i RPM.

Przykład zakłada utworzenie pliku `version.go` w katalogu `internal`.
Nie ma jednak przeciwwskazań, aby umieścić te zmienne w innym pliku lub pakiecie.

```
package internal

var (
	Version   = "dev"
	Commit    = "unknown"
	BuildDate = "unknown"
)
```

Zmienne mają wartości domyślne, które zostaną nadpisane podczas budowania aplikacji za pomocą mechanizmu `-ldflags`.


Edytujemy lub tworzymy domyślny plik konfiguracyjny nfpm.yaml - `docker run --rm -v $PWD:/tmp -w /tmp goreleaser/nfpm init`.
W pliku modyfikujemy pole `version`, aby wartość była pobierana ze zmiennej środowiskowej `VERSION`:

```
name: myapp
arch: amd64
platform: linux
version: ${VERSION}
# ...
```

`nfpm` wykorzysta tę samą wersję, która zostanie przekazana podczas kompilacji aplikacji.

Tworzymy plik Makefile ([Przykładowa implementacja Makefile](https://github.com/morawskim/go-projects/blob/main/smtp/Makefile)):


```
-include Makefile.local
.PHONY: package build check-version

COMMIT := $(shell git rev-parse --short HEAD)
BUILD_DATE := $(shell date -u +%Y-%m-%dT%H:%M:%SZ)
VERSION ?= dev

LDFLAGS := -s -w \
    -X 'smtp/internal.Version=$(VERSION)' \
    -X 'smtp/internal.Commit=$(COMMIT)' \
    -X 'smtp/internal.BuildDate=$(BUILD_DATE)'

build:
	go build -ldflags "$(LDFLAGS)" -o gosmtp ./server.go

check-version:
	@if [ -z "$(VERSION)" ] || [ "$(VERSION)" = "dev" ]; then \
		echo "ERROR: VERSION must be set and cannot be 'dev'"; \
		exit 1; \
	fi

package: check-version build
	cd pkg/systemd/ && jsonnet service.libsonnet -S -m .
	docker run --rm --user "$(shell id -u):$(shell id -g)" -v $(PWD):/tmp -e PACKAGER=deb -eVERSION=$(VERSION) -w /tmp goreleaser/nfpm pkg --packager deb --target /tmp
	docker run --rm --user "$(shell id -u):$(shell id -g)" -v $(PWD):/tmp -e PACKAGER=rpm -eVERSION=$(VERSION) -w /tmp goreleaser/nfpm pkg --packager rpm --target /tmp

```


Mechanizm `-ldflags -X` pozwala nadpisać wartości zmiennych typu string podczas linkowania aplikacji.
Opcje `-s -w` powodują pominięcie tablicy symboli i informacji DWARF, co zmniejsza rozmiar wynikowego pliku wykonywalnego.

Wartość `smtp` w ścieżce: `smtp/internal.Version=$(VERSION)` to nazwa modułu Go zdefiniowana w dyrektywie `module` w pliku `go.mod`.

Dyrektywa `-include Makefile.local` powoduje wczytanie dodatkowego pliku Makefile.
Znak `-` oznacza, że brak tego pliku nie spowoduje błędu.

nfpm uruchamiamy w kontenerze Docker, przekazując zmienną środowiskową VERSION.
Uruchamiając polecenie `make package VERSION=1.2.3` budujemy aplikację oraz pakiety instalacyjne DEB i RPM w wersji 1.2.3.
