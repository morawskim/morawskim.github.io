# Knative

## Wykorzystanie lokalnego obrazu kontenera w Knative

Podczas tworzenia funkcji w Knative i próby przetestowania jej w testowym klastrze Kubernetes napotkałem problem z wykorzystaniem lokalnego obrazu kontenera.

Mimo że obraz był już dostępny lokalnie na węźle klastra Kubernetes, Knative próbował pobrać go z zewnętrznego rejestru obrazów.
Dodanie do konfiguracji `imagePullPolicy: Never` nie rozwiązało problemu.

Problem ten został zgłoszony w projekcie Knative [Add instruction on how to use local docker registry](https://github.com/knative/docs/pull/2076).

Aby umożliwić wykorzystanie lokalnego obrazu, należy:

* Otagować obraz zgodnie z konwencją `dev.local/local-image:latest`.
* Ustawić politykę `imagePullPolicy: Never`
* W przypadku klastra opartego na MicroK8s zaimportować obraz do lokalnego rejestru obrazów dostępnego dla klastra.

Dzięki temu możemy testować funkcje serverless w Knative bez konieczności publikowania obrazów kontenerów w zewnętrznym rejestrze.

```
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: foo
spec:
  template:
    metadata:
      annotations:
        autoscaling.knative.dev/min-scale: "0"
        autoscaling.knative.dev/max-scale: "1"
    spec:
      containers:
        - image: dev.local/local-image:latest
          imagePullPolicy: Never
    # ...
```
