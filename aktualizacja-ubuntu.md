# Aktualizacja Ubuntu

Podczas aktualizacji systemu za pomocą polecenia `sudo do-release-upgrade` otrzymałem komunikat:

> Checking for a new Ubuntu release
Please install all available updates for your release before upgrading.

W pierwszej kolejności wykonałem aktualizację listy pakietów oraz instalację dostępnych aktualizacji - `sudo apt update && sudo apt dist-upgrade -y`.

Następnie sprawdziłem, czy pozostały pakiety oczekujące na aktualizację - `apt list --upgradable`.

Okazało się, że jeden z pakietów nie został zaktualizowany z powodu problemów z zależnościami:

> The following packages have been kept back:
obs-studio

Podjąłem próbę ręcznej aktualizacji pakietu `sudo apt install obs-studio`.
Jednak pojawił się komunikat dotyczący zależności pakietu libobs0t64:

> dpkg: libobs0t64:amd64: dependency problems, but removing anyway as you requested:
 obs-studio depends on libobs0t64 (= 30.0.2+dfsg-3build1).

> Listing... Done
obs-studio/noble 32.2.0-0obsproject1~noble amd64 [upgradable from: 30.0.2+dfsg-3build1]
N: There are 2 additional versions. Please use the '-a' switch to see them.

Pakiet `obs-studio` pochodził z zewnętrznego repozytorium PPA.

```
The following unofficial packages are currently installed:

obs-studio...............Installed from: LP-PPA-obsproject-obs-studio

It is recommended to install supported versions from the Ubuntu
archive, and try the upgrade again.
>
```

W związku z tym zdecydowałem się usunąć pakiet przed aktualizacją systemu:

```
sudo apt remove obs-studio
```

Po usunięciu pakietu ponownie uruchomiłem proces aktualizacji `sudo do-release-upgrade`.
Aktualizacja systemu do Ubuntu 26.04 LTS zakończyła się pomyślnie.

W przypadku aktualizacji przeprowadzanej przez połączenie SSH instalator uruchamia dodatkowy serwer SSH na porcie 1022.
Ma to na celu zapewnienie możliwości ponownego nawiązania połączenia w przypadku problemów z główną sesją SSH.

> If you continue, an additional ssh daemon will be started at port
'1022'.
Do you want to continue?
