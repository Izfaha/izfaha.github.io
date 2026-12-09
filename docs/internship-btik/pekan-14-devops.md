---
title: "Pekan 14: DevOps dengan Ansible"
description: "Mengotomatiskan instalasi Docker Engine di seluruh node lab dan menerapkan hardening Ubuntu dengan SSH, UFW, Fail2ban, dan unattended-upgrades. Memverifikasi idempotensi kedua playbook dengan menjalankannya kembali."
sidebar_label: "Pekan 14 - DevOps"
sidebar_position: 29
tags:
  - ansible
  - devops
  - devsecops
  - docker
  - hardening
  - idempotency
---

# DevOps dengan Ansible

Saya melanjutkan lab Pekan 14 menggunakan VM di komputer CoE. Saya menjalankan Ansible dari VM `infra` dan menggunakan kembali `inventory.ini` dari lab Bersama. Playbook pertama memasang Docker Engine. Playbook kedua mengatur keamanan dasar Ubuntu dan menyediakan aturan untuk komunikasi Docker Swarm.

Kedua playbook menggunakan `hosts: all`, sehingga cakupannya mengikuti seluruh host di inventory, termasuk `infra`. Opsi `become: true` menjalankan task dengan hak administratif. Dengan `serial: 1`, Ansible memproses satu host per batch. Gunakan `--limit worker1` untuk menguji satu node sebelum menerapkan perubahan ke seluruh lab.

## Instalasi Docker Engine (DevOps)

Playbook ini menjalankan delapan task. Tabel berikut merangkum modul yang digunakan.

| Module | Fungsi |
| ----- | ----- |
| ansible.builtin.package_facts | mengembalikan nama dan versi paket yg ada di managed nodes |
| ansible.builtin.assert | memvalidasi satu atau beberapa kondisi |
| ansible.builtin.apt | mengelola paket debian/ubuntu, mulai dari update, upgrade, install dll |
| ansible.builtin.file | mengelola direktory dan atributnya, mulai dari symlink, permission, ownership |
| ansible.builtin.get_url | mengunduh file langsung dari URL ke host |
| ansible.builtin.copy | menyalin file dari control node ke managed node |
| ansible.builtin.systemd_service | mengelola systemd seperti enable, start, stop, dan disable |

```yaml showLineNumbers title="docker-installation.yml"
---
- name: Install Docker Engine on all lab nodes
  hosts: all
  become: true
  serial: 1
  vars:
    docker_conflicting_packages:
      - docker.io
      - docker-compose
      - docker-compose-v2
      - docker-doc
      - docker-buildx
      - podman-docker
      - containerd
      - runc
  tasks:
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
        url: https://download.docker.com/linux/ubuntu/gpg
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
          URIs: https://download.docker.com/linux/ubuntu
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

### Penjelasan setiap task

| Task | Cara kerja |
| --- | --- |
| Gather installed packages | `ansible.builtin.package_facts` mendeteksi pengelola paket dengan `manager: auto` dan menyimpan informasi paket terpasang per host dalam `ansible_facts.packages`. Task berikutnya menggunakan nama paket sebagai pembanding. |
| Check for packages that conflict with Docker CE | Filter `intersect` mencari irisan antara daftar paket yang berpotensi konflik dan nama paket yang benar-benar terpasang. `ansible.builtin.assert` mengharuskan hasilnya kosong. Jika ditemukan konflik, pesan kegagalan menyebutkan host dan paketnya agar instalasi lama dapat diperiksa sebelum migrasi. |
| Install CA certificates | `ansible.builtin.apt` memastikan `ca-certificates` terpasang agar node dapat memverifikasi sertifikat TLS ketika mengakses repositori melalui HTTPS. Cache APT disegarkan jika umurnya melewati 3.600 detik. |
| Ensure the APT keyring directory exists | `ansible.builtin.file` memastikan `/etc/apt/keyrings` ada dengan pemilik `root:root` dan mode `0755`. Pemilik dapat mengubah isi direktori, sementara pengguna lain dapat membacanya dan menelusuri path di dalamnya. |
| Download the Docker repository signing key | `ansible.builtin.get_url` mengunduh kunci publik Docker dari setiap node target ke `/etc/apt/keyrings/docker.asc`. Mode `0644` membuatnya dapat dibaca APT. Kunci ini dipakai untuk memverifikasi tanda tangan metadata repositori. |
| Configure the official Docker APT repository | `ansible.builtin.copy` menulis konfigurasi format deb822 ke `docker.sources`. `Suites` mengambil kode rilis Ubuntu dari facts masing-masing host. `Signed-By` mengaitkan repositori itu dengan kunci Docker. `register` menyimpan status hasil task dalam `docker_repository`. |
| Install Docker Engine and plugins | APT memastikan `docker-ce` (daemon), `docker-ce-cli` (CLI), `containerd.io` (runtime), serta plugin Buildx dan Compose terpasang. Saat file repositori berubah, nilai cache menjadi `0` agar indeks segera diperbarui. Jika tidak ada perubahan, cache dapat dipakai kembali selama satu jam. `state: present` memastikan paket tersedia tanpa meminta upgrade ke versi terbaru pada setiap run. |
| Enable and start Docker | `ansible.builtin.systemd_service` mengaktifkan unit `docker` saat boot dengan `enabled: true` dan memastikan daemon sedang berjalan dengan `state: started`. |

### Jalankan instalasi di semua node

Perintah pertama memeriksa sintaks. Perintah kedua menjalankan playbook pada host yang tercantum dalam inventory. Opsi `-k` meminta password SSH.

```bash
# syntax checking
ansible-playbook -i inventory.ini docker-installation.yml --syntax-check
# implement to install docker all nodes
ansible-playbook -i inventory.ini docker-installation.yml -k
```

![Install docker via palybook](./img/pekan-14/install-docker-via-playbook.png)

```bash
ansible -i inventory.ini swarm -m ansible.builtin.command -a 'docker --version' -kK
```

![check version via inventory](./img/pekan-14/docker-version-check-via-inventory.png)

## Hardening SSH, UFW, Fail2ban, dan pembaruan otomatis (DevSecOps)

Sebelum mengaktifkan UFW, pastikan IP sumber koneksi administrasi dan IP antarnode Swarm tercakup dalam `lab_subnet`. Gunakan `additional_ufw_rules` untuk akses layanan host lain yang dibutuhkan.

```yaml title="hardening.yml" showLineNumbers
---
- name: Harden Ubuntu lab nodes
  hosts: all
  become: true
  serial: 1
  vars:
    ssh_port: '22'
    lab_subnet: '192.168.58.0/24'
# Tambahkan port layanan host yang memang perlu diakses dari luar.
# Contoh: { port: '9100', proto: tcp, from_ip: '192.168.58.20' }
    additional_ufw_rules: []
    swarm_peer_ports:
      - { port: '7946', proto: tcp }
      - { port: '7946', proto: udp }
      - { port: '4789', proto: udp }
  tasks:
    - name: Install hardening packages
      ansible.builtin.apt:
        name:
          - ufw
          - fail2ban
          - python3-systemd
          - unattended-upgrades
        state: present
        update_cache: true
        cache_valid_time: 3600
    - name: Configure OpenSSH hardening
      ansible.builtin.copy:
        dest: /etc/ssh/sshd_config.d/00-lab-hardening.conf
        owner: root
        group: root
        mode: '0644'
        content: |
          PermitRootLogin no
          PermitEmptyPasswords no
      notify: Validate and reload OpenSSH
    # ============== Rules Start==============
    - name: Allow SSH from the lab network
      community.general.ufw:
        rule: allow
        from_ip: "{{ lab_subnet }}"
        port: "{{ ssh_port }}"
        proto: tcp
    - name: Allow Swarm management traffic on the manager
      community.general.ufw:
        rule: allow
        from_ip: "{{ lab_subnet }}"
        port: '2377'
        proto: tcp
      when: (node_role | default('')) == 'manager'
    - name: Allow Swarm traffic between lab nodes
      community.general.ufw:
        rule: allow
        from_ip: "{{ lab_subnet }}"
        port: "{{ item.port }}"
        proto: "{{ item.proto }}"
      loop: "{{ swarm_peer_ports }}"
      when: "'swarm' in group_names"
    - name: Allow additional host services
      community.general.ufw:
        rule: allow
        from_ip: "{{ item.from_ip }}"
        port: "{{ item.port }}"
        proto: "{{ item.proto }}"
      loop: "{{ additional_ufw_rules }}"
    # ============== Rules End ==============
    - name: Deny incoming traffic by default
      community.general.ufw:
        direction: incoming
        policy: deny
    - name: Enable UFW
      community.general.ufw:
        state: enabled
    - name: Configure the Fail2ban SSH jail
      ansible.builtin.copy:
        dest: /etc/fail2ban/jail.d/99-lab-sshd.local
        owner: root
        group: root
        mode: '0644'
        content: |
          [sshd]
          enabled = true
          port = {{ ssh_port }}
          backend = systemd
          maxretry = 5
          findtime = 10m
          bantime = 15m
      notify: Restart Fail2ban
    - name: Enable and start Fail2ban
      ansible.builtin.systemd_service:
        name: fail2ban
        enabled: true
        state: started
    - name: Enable daily unattended upgrades without automatic reboot
      ansible.builtin.copy:
        dest: /etc/apt/apt.conf.d/99-lab-unattended-upgrades
        owner: root
        group: root
        mode: '0644'
        content: |
          APT::Periodic::Update-Package-Lists "1";
          APT::Periodic::Unattended-Upgrade "1";
          Unattended-Upgrade::Automatic-Reboot "false";
    - name: Enable the APT timers
      ansible.builtin.systemd_service:
        name: "{{ item }}"
        enabled: true
        state: started
      loop:
        - apt-daily.timer
        - apt-daily-upgrade.timer
  handlers:
    - name: Validate OpenSSH configuration
      ansible.builtin.command: /usr/sbin/sshd -t
      changed_when: false
      listen: Validate and reload OpenSSH
    - name: Reload OpenSSH
      ansible.builtin.systemd_service:
        name: ssh
        state: reloaded
      listen: Validate and reload OpenSSH
    - name: Restart Fail2ban
      ansible.builtin.systemd_service:
        name: fail2ban
        state: restarted
```

### Penjelasan setiap task

| Task | Cara kerja |
| --- | --- |
| Install hardening packages | APT memastikan UFW, Fail2ban, binding Python untuk systemd, dan `unattended-upgrades` tersedia. `python3-systemd` memungkinkan backend Fail2ban membaca systemd journal. |
| Configure OpenSSH hardening | Menulis drop-in `00-lab-hardening.conf` untuk menolak login SSH sebagai root dan login dengan password kosong. Jika isi atau atribut file berubah, task menjadwalkan validasi dan reload melalui `notify`. |
| Allow SSH from the lab network | Membuat aturan inbound TCP untuk port `ssh_port` dengan alamat sumber dari `lab_subnet`. Aturan ini disiapkan sebelum firewall diaktifkan agar jalur administrasi tetap tersedia. |
| Allow Swarm management traffic on the manager | Mengizinkan TCP 2377 dari subnet lab hanya pada host dengan `node_role=manager`. Port ini dipakai untuk komunikasi pengelolaan cluster Swarm. |
| Allow Swarm traffic between lab nodes | Untuk setiap anggota grup `swarm`, loop menambahkan aturan 7946/TCP dan 7946/UDP untuk komunikasi antarnode, serta 4789/UDP untuk trafik overlay VXLAN. |
| Allow additional host services | Menambahkan satu aturan untuk tiap entri `additional_ufw_rules` berdasarkan port, protokol, dan IP sumber. Daftar kosong melewati task ini. |
| Deny incoming traffic by default | Menetapkan kebijakan default inbound UFW menjadi `deny`. Aturan yang sudah ada tetap berlaku sesuai urutannya. |
| Enable UFW | Mengaktifkan UFW setelah aturan disiapkan dan memastikan firewall aktif saat boot. |
| Configure the Fail2ban SSH jail | Menulis konfigurasi lokal yang mengaktifkan jail `sshd` dengan backend `systemd`. Setelah lima kegagalan autentikasi yang cocok dengan filter dalam jendela sepuluh menit, Fail2ban memblokir IP sumber selama 15 menit. Perubahan file menjadwalkan restart Fail2ban. |
| Enable and start Fail2ban | Memastikan layanan Fail2ban berjalan dan ikut aktif saat boot. |
| Enable daily unattended upgrades without automatic reboot | Menetapkan interval harian untuk penyegaran daftar paket dan pemasangan pembaruan dari sumber yang diizinkan. `Automatic-Reboot=false` mencegah reboot otomatis oleh unattended-upgrades. Repositori Docker tidak otomatis masuk daftar sumber yang diizinkan. |
| Enable the APT timers | Memastikan `apt-daily.timer` dan `apt-daily-upgrade.timer` sedang aktif dan diaktifkan saat boot. Timer menjadwalkan pekerjaan APT sesuai konfigurasi systemd pada VM. |

### Handler

| Handler | Cara kerja |
| --- | --- |
| Validate OpenSSH configuration | Menjalankan `/usr/sbin/sshd -t` untuk memeriksa konfigurasi sebelum reload. `changed_when: false` menandai pemeriksaan ini sebagai operasi baca. |
| Reload OpenSSH | Mendengarkan topik `Validate and reload OpenSSH` yang sama. Karena didefinisikan setelah handler validasi, reload berjalan setelah validasi berhasil pada host tersebut. |
| Restart Fail2ban | Memulai ulang Fail2ban agar konfigurasi jail terbaru dibaca. Handler dijadwalkan ketika task yang menulis konfigurasi melaporkan perubahan. |

### Jalankan hardening

Periksa sintaks sebelum menerapkan playbook. Pada opsi `-Kk`, `-K` meminta password eskalasi hak akses dan `-k` meminta password SSH.

```bash
ansible-playbook -i inventory.ini hardening.yml --syntax-check
```

![syntax checking](./img/pekan-14/palybook-check-hardening-syntax.png)

```bash
ansible-playbook -i inventory.ini hardening.yml -Kk
```

![apply all changes](./img/pekan-14/install-devsecops.png)
