# mysqldumpsplitter

`mysqldumpsplitter` to narzędzie umożliwiające wyodrębnianie wybranych tabel z pliku zrzutu bazy danych.

Czasami zachodzi potrzeba sprawdzenia, jak wyglądały dane w bazie kilka dni wcześniej.
Może to być przydatne np. podczas analizy, czy określony proces został uruchomiony i wykonał swoje zadanie.

Wywołując polecenie `sh mysqldumpsplitter.sh --source backup-db.gz --extract REGEXP --match_str '(company|product)'` chcemy wyodrębnić wyłącznie tabelę `company` i `product`.
W pliku zrzutu znajdują się jednak również tabele o podobnych nazwach, takie jak `company_user` czy `company_address`.

Aby ograniczyć dopasowanie do dokładnej nazwy tabeli, należy zmodyfikować wyrażenie regularne:

```
(company|product)\`
```

Znak "`" umieszczony na końcu wyrażenia pozwala ograniczyć dopasowanie do nazwy tabeli.

Wyodrębniony plik po rozpakowaniu możemy następnie otworzyć w edytorze Vim:
`vim -u NONE ./sciezka/do/rozpakowanego/plikuZtabela`.

Argument `-u NONE` wyłącza ładowanie pliku konfiguracyjnego `.vimrc`.
W przypadku pracy z dużymi plikami może to znacząco poprawić wydajność i komfort pracy, ponieważ Vim nie musi ładować dodatkowej konfiguracji ani uruchamiać skonfigurowanych wtyczek.

W Vimie możemy następnie wykonać globalną zamianę tekstu:

```
:%s/nazwaTabeli/nowaNazwaTabeli/gc
```

Dzięki fladze `c` możemy zdecydować, czy konkretne wystąpienie ma zostać zamienione.
Bez niej Vim automatycznie wykona wszystkie dopasowania bez pytania o potwierdzenie.
Możemy także skorzystać z programu sed.

## Ansible playbook

```
---
- hosts: localhost
  become: false
  connection: local
  vars:
    mysqldumpsplitter:
      download_url: "https://raw.githubusercontent.com/kedarvj/mysqldumpsplitter/6abb69cf85cf19dc1ec45c2d0106fa16d495c0e7/mysqldumpsplitter.sh"
      bin_file_path: "{{ ansible_env.HOME }}/.local/bin/mysqldumpsplitter.sh"
  tasks:
    - name: Download mysqldumpsplitter
      ansible.builtin.get_url:
        url: "{{ mysqldumpsplitter.download_url }}"
        dest: "{{ mysqldumpsplitter.bin_directory }}"
        mode: "0750"
```
