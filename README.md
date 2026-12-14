# Project ANGKEPOS Package

Repository ini berisi kumpulan package Flutter/Dart pihak ketiga yang telah **dimodifikasi dan dikustomisasi** khusus untuk memenuhi kebutuhan project **Angke POS**.

Tujuan dari repository ini adalah memusatkan seluruh perubahan package (bug fix, penyesuaian fitur, kompatibilitas SDK/platform, dll.) di satu tempat agar mudah dikelola, dilacak perubahannya, dan digunakan kembali di project utama Angke POS.

---

## Daftar Package

| Package | Path | Sumber Asli (Upstream) | Deskripsi / Catatan Modifikasi |
| --- | --- | --- | --- |
| `auto_updater` | [`auto_updater/`](./auto_updater) | [leanflutter/auto_updater](https://github.com/leanflutter/auto_updater) | Package auto-update untuk aplikasi desktop (Windows/macOS). _(Tambahkan detail modifikasi spesifik di sini)_ |

> Tambahkan baris baru pada tabel di atas setiap kali menambahkan package modifikasi baru ke dalam repository ini.

---

## Struktur Direktori

```text
Project-ANGKEPOS-Package/
├── auto_updater/                  # Federated plugin workspace (auto_updater)
│   └── packages/
│       ├── auto_updater/
│       ├── auto_updater_macos/
│       ├── auto_updater_platform_interface/
│       └── auto_updater_windows/
├── <nama_package_lain>/           # Package modifikasi lainnya di masa mendatang
└── README.md
```

---

## Cara Menggunakan di Project Angke POS

Package di dalam repository ini dapat digunakan pada `pubspec.yaml` project Angke POS melalui **Git** maupun **Path Lokal**.

### 1. Menggunakan Git (Direkomendasikan untuk Production / Tim)

```yaml
dependencies:
  auto_updater:
    git:
      url: <URL_REPOSITORY_INI>
      ref: master # atau nama branch / tag / commit hash tertentu
      path: auto_updater/packages/auto_updater
```

Jika package yang dimodifikasi berupa **federated plugin** (seperti `auto_updater`) dan modifikasi dilakukan pada sub-package platform (misalnya `auto_updater_windows`), tambahkan juga pada `dependency_overrides`:

```yaml
dependency_overrides:
  auto_updater_windows:
    git:
      url: <URL_REPOSITORY_INI>
      ref: master
      path: auto_updater/packages/auto_updater_windows
```

### 2. Menggunakan Path Lokal (Untuk Development & Testing)

```yaml
dependencies:
  auto_updater:
    path: ../Project-ANGKEPOS-Package/auto_updater/packages/auto_updater
```

Setelah mengubah `pubspec.yaml`, jalankan:

```bash
flutter pub get
```

---

## Panduan Menambahkan atau Memodifikasi Package

1. **Tambahkan folder package** di root repository dengan nama yang jelas sesuai nama package aslinya.
2. **Jangan hapus file `LICENSE`** dari package upstream untuk tetap mematuhi lisensi aslinya.
3. **Dokumentasikan setiap perubahan**:
   - Perbarui tabel **Daftar Package** di `README.md` ini.
   - Catat alasan modifikasi (misal: perbaikan bug, penyesuaian behavior Windows, upgrade dependency, dll.) pada commit message atau di dalam README masing-masing package.
4. **Gunakan commit / tag yang rapi** agar project Angke POS bisa mengunci versi package tertentu (`ref:`) tanpa terpengaruh perubahan yang belum diuji.

---

## Lisensi

Setiap package di dalam repository ini tetap mengikuti lisensi asli dari masing-masing pembuatnya (lihat file `LICENSE` di dalam masing-masing direktori package).
