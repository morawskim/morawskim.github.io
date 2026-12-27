# Dropbear + LUKS

Szyfrowanie dysku za pomocą LUKS wiąże się z koniecznością podania hasła (passphrase) podczas uruchamiania systemu.

Jeżeli maszyna nie pracuje w trybie 24/7 i nie jest bezpośrednio podłączona do monitora, odblokowanie zaszyfrowanego dysku może być problematyczne.
W takiej sytuacji konieczne byłoby np. podłączenie przenośnego monitora i klawiatury.

Dropbear rozwiązuje ten problem.
Jest to lekki serwer SSH, który może zostać uruchomiony jeszcze w środowisku initramfs, przed zamontowaniem głównego systemu plików.
Dzięki temu możemy połączyć się z maszyną przez SSH i zdalnie podać hasło potrzebne do odblokowania zaszyfrowanego dysku.

Potrzebujemy pakietu dropbear-initramfs, a nie dropbear.
Ten drugi uruchamia serwer SSH dopiero podczas standardowego rozruchu systemu, czyli po odblokowaniu zaszyfrowanego dysku.

Po zainstalowaniu pakietu dodajemy klucze publiczne SSH do pliku `/etc/dropbear/initramfs/authorized_keys`.
Klucze te umożliwiają uwierzytelnienie za pomocą SSH.
Po nawiązaniu połączenia uzyskamy dostęp do powłoki, z której możemy wykonać polecenie odblokowujące dysk.

Dropbear uruchamiany w środowisku initramfs działa na bardzo wczesnym etapie rozruchu, zanim dostępne będą konta użytkowników skonfigurowane w głównym systemie.
Dlatego uwierzytelnianie odbywa się na konto root.
Nie należy więc wyłączać możliwości logowania na konto root, czyli dodawać parametru `-w`, który blokuje logowanie na konto root.

Przykładowe opcje startowe Dropbear: `-p <PORT> -s -j -k -I 300`

* `-p [address:]port` - określa adres IP i port TCP, na którym Dropbear będzie nasłuchiwał.

* `-s` - wyłącza uwierzytelnianie za pomocą hasła.

* `-j` - wyłącza lokalne przekierowywanie portów (local port forwarding).

* `-k` - wyłącza zdalne przekierowywanie portów (remote port forwarding).

* `-I idle_timeout` - rozłącza sesję, jeżeli przez idle_timeout sekund nie zostanie wysłana ani odebrana żadna informacja.


Następnie musimy skonfigurować sieć, aby Dropbear mógł nasłuchiwać na odpowiednim interfejsie i akceptować połączenia SSH.

Tworzymy plik `/etc/default/grub.d/99-initramfs-ip.cfg` o zawartości:

```
GRUB_CMDLINE_LINUX_DEFAULT="$GRUB_CMDLINE_LINUX_DEFAULT ip=<IP_SERWERA>::<GATEWAY>:<NETMASK>:<HOSTNAME>:<NAZWA_INTERFEJSU>:<AUTOCONF>"
```

Dwie kolejne dwukropki po adresie IP serwera nie są błędem.

Poszczególne pola oznaczają:

* `IP_SERWERA` - adres IP przypisany do uruchamianej maszyny.

* `GATEWAY` - adres IP bramy domyślnej.

* `NETMASK` - maska podsieci.

* `HOSTNAME` - nazwa hosta.

* `NAZWA_INTERFEJSU` - nazwa interfejsu sieciowego.

* `AUTOCONF` - sposób automatycznej konfiguracji sieci. Wartość "off" wyłącza automatyczną konfigurację, ponieważ parametry sieciowe podajemy ręcznie.

Przedostatnim krokiem jest przebudowanie obrazu initramfs za pomocą polecenia `update-initramfs -u`.

Parametr `-u` oznacza aktualizację istniejącego obrazu initramfs.

Nie musimy podawać parametru `-k`, który pozwala wskazać wersję jądra, dla której ma zostać zaktualizowany obraz.
Jeżeli go pominiemy, aktualizacja obejmie domyślnie najnowszą wersję jądra.

Ostatnim krokiem jest zaktualizowanie konfiguracji GRUB `update-grub`.

Po ponownym uruchomieniu maszyny możemy połączyć się z nią przez SSH, używając konta root i portu, na którym nasłuchuje Dropbear.
Jeżeli uwierzytelnienie zakończy się powodzeniem, uzyskamy dostęp do powłoki.
Powinniśmy zobaczyć komunikat podobny do poniższego:

> To unlock root partition, and maybe others like swap, run `cryptroot-unlock`.
>
> BusyBox v1.37.0 (Ubuntu 1:1.37.0-7ubuntu1) built-in shell (ash)
> Enter 'help' for a list of built-in commands.

Wykonujemy polecenie `cryptroot-unlock`, a następnie podajemy hasło do odszyfrowania dysku.

[man dropbear](https://linux.die.net/man/8/dropbear)
[Remotely Unlock an Encrypted Linux Server Using Dropbear](https://www.dwarmstrong.org/remote-unlock-dropbear/)
[Unlocking a LUKS-encrypted partition via ssh on Debian 12 Bookworm](https://neilzone.co.uk/2023/05/unlocking-a-luks-encrypted-partition-via-ssh-on-debian-12-bookworm/)
[A Drop Bear Before Boot: Unlocking LUKS over SSH on Ubuntu 26.04](https://www.gavinj.net/post/a-drop-bear-before-boot-unlocking-luks-over-ssh)

## Ansible

[Ansible dropbear przykład](https://github.com/morawskim/provision-dev-servers/blob/e384686f9da07460c4e88f633a6a105765c9578e/server/gmktec-ai/tasks/dropbear.yml)

```
---
- hosts: all
  become: true
  vars:
    dropbear:
      port: 2222
      ip: 192.168.60.201
      gateway: "192.168.60.1"
      netmask: 255.255.255.0
      interface: eno1
      hostname: "foo-bar"
      authorized_keys:
        - "ecdsa-sha2-nistp256 AAAAE2VjZ...AAAA= PIV AUTH pubkey yubikey-c"
        # ....
  tasks:
    - import_tasks: tasks/dropbear.yml

```


Plik `tasks/dropbear.yml`:

```
- name: Install dropbear for the initramfs
  ansible.builtin.package:
    name:
      - dropbear-initramfs
    state: present
- name: Allow SSH keys to log in to Dropbear
  ansible.builtin.copy:
    content: "{{ dropbear.authorized_keys | join('\n') }}\n"
    dest: /etc/dropbear/initramfs/authorized_keys
    owner: root
    group: root
    mode: "0600"
  register: dropbear_keys

- name: Configure dropbear options (port, key-only login, no forwarding, idle timeout)
  ansible.builtin.lineinfile:
    path: /etc/dropbear/initramfs/dropbear.conf
    regexp: '^#?DROPBEAR_OPTIONS='
    line: 'DROPBEAR_OPTIONS="-p {{ dropbear.port }} -s -j -k -I 300"'
    create: true
    owner: root
    group: root
    mode: "0644"
  register: dropbear_conf

- name: Configure network in the initramfs on the kernel command line
  ansible.builtin.copy:
    dest: /etc/default/grub.d/99-initramfs-ip.cfg
    # ip=<client-ip>::<gateway-ip>:<netmask>:<hostname>:<interface>:<autoconf>
    content: |
      GRUB_CMDLINE_LINUX_DEFAULT="$GRUB_CMDLINE_LINUX_DEFAULT ip={{ dropbear.ip }}::{{ dropbear.gateway }}:{{ dropbear.netmask }}:{{ dropbear.hostname }}:{{ dropbear.interface }}:off"
    owner: root
    group: root
    mode: "0644"
  register: dropbear_ip

- name: Rebuild initramfs with dropbear
  ansible.builtin.command: update-initramfs -u
  when: dropbear_keys.changed or dropbear_conf.changed or dropbear_ip.changed

- name: Regenerate GRUB config with the initramfs network parameter
  ansible.builtin.command: update-grub
  when: dropbear_ip.changed
```
