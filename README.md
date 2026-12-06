# Linux Hardening Scripts

Kumpulan skrip Bash untuk mengotomatisasi pengamanan (*hardening*) awal pada server/VPS berbasis Debian/Ubuntu sesuai standar **CIS Benchmark** dasar.

## Cakupan Kontrol Keamanan (Hardening Baseline)

- [ ] **SSH Hardening (`scripts/01-ssh-hardening.sh`):** Mematikan akses *login* `root` langsung (`PermitRootLogin no`), mewajibkan autentikasi berbasis kunci SSH (`PasswordAuthentication no`), serta membatasi percobaan autentikasi.
- [ ] **Firewall Configuration (`scripts/02-ufw-firewall.sh`):** Mengonfigurasi UFW dengan kebijakan *default-deny* untuk trafik masuk (*incoming*) dan hanya membuka port esensial (SSH, HTTP, HTTPS).
- [ ] **Brute-Force Protection (`scripts/03-fail2ban-setup.sh`):** Memasang dan mengaktifkan Fail2Ban untuk memblokir alamat IP yang melakukan percobaan *brute-force* pada layanan SSH.
- [ ] **Automated Security Updates (`scripts/04-unattended-upgrades.sh`):** Mengaktifkan `unattended-upgrades` untuk menambal celah keamanan sistem operasi secara otomatis dan berkala.
- [ ] **Least Privilege & Kernel Tuning (`scripts/05-sys-hardening.sh`):** Memisahkan akun pengguna administratif dan memperkuat parameter jaringan kernel (`sysctl`).

## Struktur Direktori

```text
├── configs/   # Templat konfigurasi aman (sshd_config, jail.local, sysctl)
├── docs/      # Panduan audit mandiri (Lynis / OpenSCAP) dan verifikasi
└── scripts/   # Skrip otomasi Bash modular
