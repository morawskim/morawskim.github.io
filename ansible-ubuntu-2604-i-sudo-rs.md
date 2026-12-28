# Ansible, Ubuntu 26.04 i sudo-rs

Podczas próby połączenia się za pomocą Ansible z maszyną działającą pod kontrolą Ubuntu 26.04 otrzymałem następujący błąd:

```
Timeout (12s) waiting for privilege escalation prompt:
```

Przy wywoływaniu Ansible użyłem parametru `--ask-become-pass`, ponieważ na docelowej maszynie `sudo` wymaga podania hasła.

Przyczyną problemu jest migracja Ubuntu 26.04 na nową implementację `sudo`, napisaną w języku Rust i dostarczaną w ramach pakietu `sudo-rs`.

W używanej przeze mnie wersji Ansible mechanizm wykrywania promptu o hasło nie rozpoznaje komunikatu generowanego przez nową implementację `sudo`.

Klasyczna wersja `sudo` jest zazwyczaj nadal dostępna w systemie pod nazwą `sudo`.

Jeśli w systemie istnieje plik `/usr/bin/sudo.ws`, należy dodać do konfiguracji hosta w pliku `inventory.yml` parametr `ansible_become_exe`:

```
all:
  hosts:
    vm-example:
      ansible_become_exe: sudo.ws
```

Dzięki temu Ansible będzie korzystać z klasycznej implementacji `sudo`, co pozwoli uniknąć problemu z rozpoznawaniem promptu o hasło.
