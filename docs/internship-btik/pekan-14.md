---
title: "Pekan 14: Ansible Dasar"
description: "Mengelola VM dengan Ansible menggunakan inventory INI, perintah ad-hoc, variabel, handler, dan template Jinja2. Mempratinjau perubahan dengan --check --diff dan menguji idempotensi playbook."
sidebar_label: "Pekan 14"
sidebar_position: 28
tags:
  - ansible
  - inventory
  - playbook
  - jinja2
  - idempotency
---

Saya mengerjakan lab Ansible ini di komputer CoE. VM `infra` berperan sebagai *control node*, yaitu tempat saya menyimpan inventory, template, dan playbook serta menjalankan perintah Ansible. Dari `infra`, Ansible mengelola `manager1`, `worker1`, dan `worker2` melalui SSH. VM `infra` juga menjadi target playbook dan dikelola melalui koneksi lokal.

## Instal Ansible di VM `infra`

Saya menginstal Ansible dari repositori APT yang dikonfigurasi di VM `infra`. `apt update` memperbarui indeks paket, lalu `apt install` memasang Ansible. Perintah `ansible --version` menampilkan versi yang terpasang beserta informasi seperti lokasi konfigurasi dan versi Python di control node.

```bash
sudo apt update
sudo apt install -y ansible
ansible --version
```

![Instalasi Ansible dan pengecekan versi](./img/pekan-14/install-ansible-apt.png)

Untuk menjalankan modul Python seperti `ansible.builtin.command` di node remote, saya perlu memastikan akun SSH dapat terhubung dan Python tersedia di node tersebut.

## Buat inventory INI

Inventory mendefinisikan host yang akan dikelola, pengelompokan host, dan variabel yang digunakan Ansible saat terhubung atau menjalankan task. Ansible mendukung format INI dan YAML. Di lab ini saya memakai `inventory.ini`, sehingga variabel host dapat ditulis dalam bentuk `key=value` pada baris yang sama dengan nama host.

```ini title="inventory.ini"
[swarm]
manager1 ansible_host=192.168.56.11 node_role=manager
worker1  ansible_host=192.168.56.12 node_role=worker
worker2  ansible_host=192.168.56.13 node_role=worker

[infrastructure]
infra ansible_connection=local node_role=infrastructure

[all:vars]
ansible_user=ubuntu
lab_name=DevOps
```

![Konfigurasi inventory INI](./img/pekan-14/inventory-ini.png)

| Entri | Fungsi |
| --- | --- |
| `[swarm]` | Mengelompokkan `manager1`, `worker1`, dan `worker2` agar bisa ditargetkan dengan satu nama grup. |
| `[infrastructure]` | Mengelompokkan VM `infra`. |
| `ansible_host` | Menentukan alamat IP tujuan koneksi. Nama seperti `worker1` tetap digunakan sebagai nama host di inventory. |
| `ansible_user` | Menentukan akun login SSH untuk node remote. |
| `ansible_connection=local` | Menjalankan task pada `infra` menggunakan akun lokal yang menjalankan Ansible. |
| `node_role` | Menyimpan peran masing-masing host untuk digunakan di template. |
| `[all:vars]` | Mendefinisikan variabel untuk seluruh host. Di sini `lab_name` memiliki nilai yang sama di setiap node. |

Saya menyimpan informasi seperti alamat host dan username di inventory. Untuk password yang dibutuhkan saat pengujian, saya menggunakan prompt Ansible agar password tidak tersimpan sebagai teks biasa di repositori.

## Jalankan perintah ad-hoc

Saya mulai dengan memeriksa bagaimana Ansible membaca file inventory. Opsi `-i` memilih file inventory, sedangkan `--graph` menampilkan hubungan antara grup dan host.

```bash
ansible-inventory -i inventory.ini --graph
```

![Grafik grup dan host dalam inventory Ansible](./img/pekan-14/ansible-inventory-graph.png)

Setelah struktur inventory terbaca, saya menjalankan `hostname` pada ketiga node dalam grup `swarm`. Ini adalah perintah *ad-hoc*, yaitu perintah untuk menjalankan satu task langsung dari CLI tanpa menulis playbook.

```bash
ansible -i inventory.ini swarm -m ansible.builtin.command -a 'hostname' -k
```

![Hasil perintah hostname pada grup swarm](./img/pekan-14/ansible-check-hostname.png)

`-m` memilih modul `ansible.builtin.command`, sedangkan `-a` memberikan argumen berupa perintah `hostname`. Nama pada awal output menunjukkan host yang ditargetkan dari inventory. Keluaran `hostname` menunjukkan nama yang dikembalikan oleh sistem operasi VM tersebut. Modul `command` bisa menampilkan status `CHANGED` karena perintah berhasil dijalankan, meskipun `hostname` hanya membaca nama host.

:::note
Gunakan `-k` jika login SSH masih memakai password. Jika SSH key sudah berfungsi dari `infra` ke node tujuan, opsi `-k` bisa dihilangkan. Opsi `-K` digunakan untuk meminta password eskalasi hak akses, misalnya password `sudo`.
:::

## Buat template Jinja2 dan playbook

Saya membuat satu template Jinja2 untuk menghasilkan file `/etc/devops-lab.conf` di setiap VM. Ansible mengisi ekspresi `{{ ... }}` menggunakan variabel yang berlaku untuk masing-masing host.

```jinja2 title="templates/devops-lab.conf.j2"
# Managed by Ansible

LAB_NAME="{{ lab_name }}"
NODE_NAME="{{ inventory_hostname }}"
NODE_ROLE="{{ node_role }}"
```

![Template Jinja2 untuk konfigurasi lab](./img/pekan-14/file-conf.png)

`lab_name` mengambil nilai dari `[all:vars]`, sedangkan `node_role` mengambil nilai dari baris masing-masing host. `inventory_hostname` adalah variabel bawaan Ansible yang berisi nama host di inventory. Sebagai contoh, pada `worker1`, hasil render akan memuat `LAB_NAME="DevOps"`, `NODE_NAME="worker1"`, dan `NODE_ROLE="worker"`.

```yaml title="baseline.yml"
---
- name: Configure the DevOps lab nodes
  hosts: all
  become: true
  gather_facts: false

  tasks:
    - name: Generate the lab configuration
      ansible.builtin.template:
        src: templates/devops-lab.conf.j2
        dest: /etc/devops-lab.conf
        owner: root
        group: root
        mode: '0644'
      notify: Report configuration change

  handlers:
    - name: Report configuration change
      ansible.builtin.debug:
        msg: "Lab configuration updated on {{ inventory_hostname }}"
```

![Playbook baseline untuk membuat file konfigurasi](./img/pekan-14/baseline-yml.png)

| Pengaturan | Fungsi |
| --- | --- |
| `hosts: all` | Menjalankan play di seluruh host dalam inventory, termasuk `infra`. |
| `become: true` | Menaikkan hak akses agar Ansible dapat menulis ke `/etc`. |
| `gather_facts: false` | Melewati pengumpulan informasi sistem karena task ini cukup memakai variabel inventory dan `inventory_hostname`. |
| `ansible.builtin.template` | Merender template dan memastikan isi, pemilik, grup, serta izin file tujuan sesuai deklarasi. |
| `mode: '0644'` | Memberi izin baca dan tulis kepada pemilik serta izin baca kepada grup dan pengguna lain. |
| `notify` | Menjadwalkan handler pada host yang task-nya berstatus `changed`. |

Handler di lab ini menampilkan pesan perubahan pada akhir play. Jika file tujuan sudah sesuai, task template berstatus `ok` sehingga handler tidak dijalankan untuk host tersebut.

## Simulasikan perubahan, terapkan, dan uji idempotensi

### 1. Periksa sintaks playbook

```bash
ansible-playbook -i inventory.ini baseline.yml --syntax-check
```

![Pemeriksaan sintaks playbook Ansible](./img/pekan-14/ansible-playbook-cek-syntax.png)

`--syntax-check` memeriksa apakah Ansible dapat membaca definisi playbook. Pemeriksaan koneksi SSH dan izin `sudo` dilakukan saat task dijalankan terhadap host.

### 2. Simulasikan perubahan di `worker1`

```bash
ansible-playbook -i inventory.ini baseline.yml --check --diff --limit worker1
```

![Simulasi perubahan file konfigurasi di worker1](./img/pekan-14/ansible-playbook-cek-diff.png)

`--check` meminta modul yang mendukung *check mode* untuk memprediksi perubahan tanpa menerapkannya. `--diff` menampilkan perbedaan isi file yang diprediksi oleh modul `template`, sedangkan `--limit worker1` membatasi pengujian ke satu VM. Jika koneksi SSH atau eskalasi `sudo` masih memerlukan password, tambahkan `-k` atau `-K` sesuai kebutuhan, termasuk saat menjalankan simulasi.

### 3. Terapkan playbook ke semua node

```bash
ansible-playbook -i inventory.ini baseline.yml -k -K
```

![Penerapan playbook ke seluruh node](./img/pekan-14/playbook-implement-all-nodes.png)

Pada host yang file tujuannya belum ada atau berbeda, task template melaporkan `changed` dan menjadwalkan handler. Jika SSH key dan `sudo` tanpa password sudah berfungsi, kedua opsi prompt dapat dihilangkan.

### 4. Jalankan ulang untuk menguji idempotensi

```bash
ansible-playbook -i inventory.ini baseline.yml -k -K
```

![Hasil eksekusi kedua playbook baseline](./img/pekan-14/playbook-baseline-second-running.png)

Idempotensi berarti playbook dapat dijalankan berulang kali untuk mencapai keadaan yang sama. Pada eksekusi kedua, selama variabel, template, dan file tujuan masih sesuai, indikator yang dicari di `PLAY RECAP` adalah `changed=0`, `failed=0`, dan `unreachable=0` pada setiap host.

### 5. Verifikasi isi file pada seluruh node

```bash
ansible -i inventory.ini all -m ansible.builtin.command \
  -a 'cat /etc/devops-lab.conf'
```

![Verifikasi isi file konfigurasi di seluruh node](./img/pekan-14/ansible-cek-hostname.png)

Saya mencocokkan `NODE_NAME` dan `NODE_ROLE` dengan inventory. `LAB_NAME` seharusnya sama pada seluruh VM, sedangkan nama dan peran mengikuti nilai masing-masing host. Karena file berizin `0644`, akun biasa dapat membacanya tanpa `sudo`. Tambahkan `-k` jika node remote masih meminta password SSH.

## Referensi

- [Dokumentasi Ansible untuk inventory INI](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/ini_inventory.html)
- [Dokumentasi Ansible untuk perintah ad-hoc](https://docs.ansible.com/ansible/latest/command_guide/intro_adhoc.html)
- [Dokumentasi Ansible untuk handler](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_handlers.html)
- [Dokumentasi Ansible untuk check mode dan diff mode](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html)
- [Contoh verifikasi idempotensi oleh Jeff Geerling](https://www.jeffgeerling.com/blog/2014/highly-available-infrastructure-provisioning-ansible/)