---
title: "Pekan 15: Ansible Roles dan Otomasi Cluster"
description: "Membangun ulang cluster Docker Swarm dari snapshot clean-base menggunakan Ansible roles, group_vars, host_vars, tags, dan Ansible Vault. Memeriksa playbook dengan ansible-lint dan memverifikasi hasilnya melalui docker node ls."
sidebar_label: "Pekan 15"
sidebar_position: 30
tags:
  - ansible
  - ansible-roles
  - ansible-vault
  - ansible-lint
  - docker-swarm
  - cluster-automation
---

# Ansible Roles dan Otomasi Cluster

Di lab Pekan 15 ini, saya melanjutkan playbook instalasi Docker dari Pekan 14. Saya memindahkan task instalasi ke role `docker` dan menambahkan role `swarm` untuk membentuk cluster dengan satu manager dan dua worker. Setelah memeriksa playbook, saya menjalankan `site.yml` dari VM `infra` untuk membangun ulang cluster dari snapshot `clean-base`.

## Struktur proyek

```text
week15-ansible/
├── inventory.ini
├── group_vars/
│   └── swarm/
│       ├── main.yml
│       └── vault.yml           # Jika memakai password sudo
├── host_vars/
│   ├── manager1.yml
│   ├── worker1.yml
│   └── worker2.yml
├── roles/
│   ├── docker/
│   │   └── tasks/main.yml
│   └── swarm/
│       └── tasks/main.yml
├── requirements.yml
└── site.yml
```

Daftar host ada di `inventory.ini`. Variabel yang dipakai bersama disimpan di `group_vars`, sedangkan alamat masing-masing VM disimpan di `host_vars`. Ansible memuat task dari `tasks/main.yml` di setiap role. Role `docker` juga menggunakan `defaults/main.yml` untuk menyimpan daftar paket yang berpotensi konflik.

## Buat inventory dan pindahkan variabel

### Inventory

Saya membagi node ke dalam grup `managers` dan `workers`. Kedua grup tersebut menjadi anggota grup `swarm` lewat bagian `[swarm:children]`. Dengan struktur ini, playbook bisa menargetkan seluruh cluster sekaligus dan tetap membedakan manager dari worker.

```ini title="inventory.ini"
[managers]
manager1

[workers]
worker1
worker2

[swarm:children]
managers
workers
```

### Variabel grup Swarm

`ansible_user` menentukan akun yang dipakai untuk koneksi SSH ke node Swarm. Variabel `swarm_manager_host` menunjuk ke nama manager di inventory, sedangkan `swarm_manager_port` dipakai worker saat terhubung untuk bergabung ke cluster.

```yaml title="group_vars/swarm/main.yml"
---
ansible_user: ubuntu
swarm_manager_host: manager1
swarm_manager_port: 2377
```

### Variabel masing-masing host

Nama file di `host_vars` mengikuti nama node di inventory. `ansible_host` menentukan alamat IP tujuan koneksi. Di lab ini, alamat tersebut juga dipakai sebagai alamat yang diumumkan node ke anggota Swarm lain.

```yaml title="host_vars/manager1.yml"
---
ansible_host: 192.168.58.10
```

```yaml title="host_vars/worker1.yml"
---
ansible_host: 192.168.58.11
```

```yaml title="host_vars/worker2.yml"
---
ansible_host: 192.168.58.12
```

## Siapkan role Docker

### Task instalasi Docker

Saya mengambil task instalasi Docker dari Pekan 14 dan memindahkannya ke `roles/docker/tasks/main.yml`. Role ini memeriksa paket yang sudah terpasang, menambahkan repositori resmi Docker, lalu memastikan layanan Docker berjalan.

```yaml title="docker/tasks/main.yml"
---
- name: Gather installed packages
  ansible.builtin.package_facts:
    manager: auto

- name: Check for packages that conflict with Docker CE
  ansible.builtin.assert:
    that:
      - conflicting_packages | length == 0
    fail_msg: >-
      Conflicting packages on {{ inventory_hostname }}:
      {{ conflicting_packages | join(', ') }}.
      Review the existing Docker installation before migrating it.
  vars:
    conflicting_packages: >-
      {{ docker_conflicting_packages
         | intersect(ansible_facts.packages.keys() | list) }}

- name: Install CA certificates
  ansible.builtin.apt:
    name: ca-certificates
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Ensure the APT keyring directory exists
  ansible.builtin.file:
    path: /etc/apt/keyrings
    state: directory
    owner: root
    group: root
    mode: '0755'

- name: Download the Docker repository signing key
  ansible.builtin.get_url:
    url: [https://download.docker.com/linux/ubuntu/gpg](https://download.docker.com/linux/ubuntu/gpg)
    dest: /etc/apt/keyrings/docker.asc
    owner: root
    group: root
    mode: '0644'

- name: Configure the official Docker APT repository
  ansible.builtin.copy:
    dest: /etc/apt/sources.list.d/docker.sources
    owner: root
    group: root
    mode: '0644'
    content: |
      Types: deb
      URIs: [https://download.docker.com/linux/ubuntu](https://download.docker.com/linux/ubuntu)
      Suites: {{ ansible_facts['distribution_release'] }}
      Components: stable
      Signed-By: /etc/apt/keyrings/docker.asc
  register: docker_repository

- name: Install Docker Engine and plugins
  ansible.builtin.apt:
    name:
      - docker-ce
      - docker-ce-cli
      - containerd.io
      - docker-buildx-plugin
      - docker-compose-plugin
    state: present
    update_cache: true
    cache_valid_time: "{{ 0 if docker_repository.changed else 3600 }}"

- name: Enable and start Docker
  ansible.builtin.systemd_service:
    name: docker
    enabled: true
    state: started
```

| Task | Penjelasan |
| --- | --- |
| Gather installed packages | Mengambil informasi paket yang sudah terpasang pada setiap VM dan menyimpannya di `ansible_facts.packages`. |
| Check for packages that conflict with Docker CE | Mencocokkan paket terpasang dengan daftar paket yang berpotensi bentrok. Jika ada kecocokan, task gagal dan menampilkan nama paketnya agar bisa diperiksa sebelum migrasi. |
| Install CA certificates | Memastikan sertifikat CA tersedia untuk memverifikasi koneksi HTTPS ke repositori. Cache APT diperbarui jika sudah berumur lebih dari satu jam. |
| Ensure the APT keyring directory exists | Menyiapkan `/etc/apt/keyrings` sebagai lokasi penyimpanan kunci repositori. |
| Download the Docker repository signing key | Mengunduh kunci publik Docker yang dipakai APT untuk memverifikasi tanda tangan metadata repositori. |
| Configure the official Docker APT repository | Menulis `docker.sources` dengan kode rilis Ubuntu dari setiap VM. `register` menyimpan hasil task agar tahap instalasi tahu apakah konfigurasi repositori berubah. |
| Install Docker Engine and plugins | Memasang Docker Engine, CLI, containerd, Buildx, dan Compose. Jika konfigurasi repositori berubah, task meminta APT memperbarui indeks sebelum memasang paket. |
| Enable and start Docker | Memastikan layanan Docker berjalan dan akan aktif kembali saat VM dinyalakan. |

### Variabel default role Docker

Daftar paket yang diperiksa disimpan di `defaults/main.yml`. Task `assert` memakai daftar ini untuk menghentikan instalasi pada node yang masih memiliki paket yang berpotensi bentrok dengan Docker CE.

```yaml title="roles/docker/defaults/main.yml"
---
docker_conflicting_packages:
  - docker.io
  - docker-compose
  - docker-compose-v2
  - docker-doc
  - docker-buildx
  - podman-docker
  - containerd
  - runc
```

## Tambahkan role Swarm dan playbook utama

### Koleksi Ansible

Saya mencantumkan koleksi `community.docker` di `requirements.yml` karena modul `community.docker.docker_swarm` berasal dari koleksi tersebut.

```yaml title="requirements.yml"
---
collections:
  - name: community.docker
```

### Task pembentukan cluster Swarm

```yaml title="roles/swarm/tasks/main.yml"
----
- name: Install the Docker SDK for Python
  ansible.builtin.apt:
    name: python3-docker
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Initialize the swarm manager
  community.docker.docker_swarm:
    state: present
    advertise_addr: "{{ ansible_host }}"
  when: inventory_hostname == swarm_manager_host
  register: swarm_manager_result
  no_log: true

- name: Join workers to rhe swarm
  community.docker.docker_swarm:
    state: join
    advertise_addr: "{{ ansible_host }}"
    join_token: >-
      {{ hostvars[swarm_manager_host].swarm_manager_result.swarm_facts.JoinTokens.Worker }}
    remote_addrs:
      - "{{ hostvars[swarm_manager_host].ansible_host }}:{{ swarm_manager_port }}"
  when: "'workers' in group_names"
  no_log: true
```

| Task | Penjelasan |
| --- | --- |
| Install the Docker SDK for Python | Memasang `python3-docker` pada node Swarm. Saya menambahkan task ini setelah versi modul yang dipakai di lab gagal mengimpor library `docker` dari `/usr/bin/python3`. |
| Initialize the swarm manager | Menyiapkan Swarm pada host yang namanya cocok dengan `swarm_manager_host`. Hasil task disimpan di `swarm_manager_result` dan memuat data yang dibutuhkan untuk mendapatkan token worker. |
| Join workers to rhe swarm | Berjalan pada grup `workers`. Masing-masing worker mengambil token dari hasil task manager melalui `hostvars`, lalu bergabung menggunakan alamat IP dan port manager. |

`no_log: true` menyembunyikan keluaran task yang memuat token. Kalau inisialisasi manager gagal, worker tidak bisa mengambil `swarm_facts`. Karena itu, saat dua task tersebut gagal, saya memeriksa error pada manager lebih dulu.

### Playbook utama

`site.yml` menjalankan dua play secara berurutan. Play pertama memasang Docker pada grup `swarm`, lalu play kedua membentuk cluster. Tag `docker` dan `swarm` memudahkan pengujian per tahap. Saat rebuild dari VM bersih, saya menjalankan playbook lengkap agar kedua tahap dijalankan.

```yaml title="site.yml"
---
- name: Install Docker Engine on cluster nodes
  hosts: swarm
  become: true
  roles:
    - role: docker
      tags: [docker]

- name: Configure Docker Swarm
  hosts: swarm
  become: true
  roles:
    - role: swarm
      tags: [swarm]
```

## Enkripsi `group_vars/swarm/vault.yml`

Saya menggunakan Ansible Vault untuk mengenkripsi file variabel yang sudah ada. Saat playbook dijalankan dengan `--ask-vault-pass`, Ansible meminta password Vault untuk membaca file tersebut. Di command rebuild, opsi `-k` meminta password SSH secara terpisah.

```bash
ansible-vault encrypt group_vars/swarm/vault.yml
```

:::note
Gunakan `ansible-vault edit group_vars/swarm/vault.yml` untuk mengubah isi file sambil tetap menyimpannya dalam bentuk terenkripsi. Perintah `ansible-vault decrypt group_vars/swarm/vault.yml` mengembalikan file menjadi teks biasa.
:::

## Jalankan lint dan uji rebuild dari `clean-base`

### Instal koleksi

Saya memasang koleksi yang tercantum di `requirements.yml` pada control node agar modul Docker bisa digunakan oleh playbook.

```bash
ansible-galaxy collection install -r requirements.yml
```

![Instalasi koleksi Ansible](./img/pekan-15/install-collection.png)

### Periksa struktur inventory

Opsi `--graph` menampilkan grup dan anggotanya. Saya gunakan output ini untuk memeriksa apakah `manager1`, `worker1`, dan `worker2` sudah berada di grup yang sesuai.

```bash
ansible-inventory -i inventory.ini --graph
```

![Struktur grup dan host di inventory](./img/pekan-15/check-graph.png)

### Periksa sintaks dan tags

`--syntax-check` memeriksa apakah definisi playbook dapat dibaca. Setelah itu, `--list-tags` menampilkan tag yang tersedia untuk memilih tahap Docker atau Swarm.

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
```

![Hasil pemeriksaan sintaks playbook](./img/pekan-15/check-syntax.png)

```bash
ansible-playbook -i inventory.ini site.yml --list-tags
```

![Daftar tag pada site.yml](./img/pekan-15/list-tags.png)

### Jalankan Ansible Lint

Saya menggunakan `ansible-lint` untuk memeriksa playbook berdasarkan aturan lint, termasuk aturan penulisan YAML dan penggunaan modul Ansible.

```bash
ansible-lint site.yml
```

![Hasil pemeriksaan Ansible Lint](./img/pekan-15/lint-check.png)

### Bangun ulang cluster

Setelah VM target dikembalikan ke snapshot `clean-base` dan bisa diakses kembali dari `infra`, saya menjalankan `site.yml`. Perintah `time` mengukur durasi keseluruhan eksekusi, termasuk waktu yang saya gunakan untuk menjawab prompt.

```bash
time ansible-playbook -i inventory.ini site.yml -k --ask-vault-pass
```

![Penerapan playbook pada node Swarm](./img/pekan-15/apply-palybook-all-managed-nodes.png)

### Verifikasi anggota cluster

Saya menjalankan `docker node ls` dari `manager1` melalui perintah ad-hoc Ansible. Opsi `-b` mengaktifkan eskalasi hak akses. Dari output ini, saya memeriksa apakah ketiga node muncul, apakah statusnya `Ready`, dan apakah `manager1` tercatat sebagai `Leader`.

```bash
ansible -i inventory.ini manager1 -b \
  -m ansible.builtin.command -a 'docker node ls' -k --ask-vault-pass
```

![Daftar anggota cluster Docker Swarm](./img/pekan-15/docker-ls.png)

## Referensi

- [Contoh struktur proyek Ansible](https://docs.ansible.com/projects/ansible/latest/tips_tricks/sample_setup.html)
- [Dokumentasi Ansible Vault](https://docs.ansible.com/projects/ansible/latest/vault_guide/vault.html)
- [Dokumentasi Ansible Lint](https://ansible.readthedocs.io/projects/lint/)
- [Dokumentasi modul Docker Swarm](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_swarm_module.html)