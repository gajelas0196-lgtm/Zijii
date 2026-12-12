# Changelog — Z'LIGHT

Semua perubahan penting pada aplikasi akan didokumentasikan di file ini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com/id/1.0.0/).

---

## [1.0.0] - 2026-12-12

### Added
- Rilis awal aplikasi Z'LIGHT.
- Fitur login dengan validasi perangkat (androidId).
- Fitur dashboard dan home page.
- Fitur seller panel.
- Fitur admin panel.
- Integrasi konten dinamis dari GitHub Raw (changelog, TOS, privacy, news, banner).
- Runtime config override — domain bisa diganti tanpa build ulang.
- Build-time config baking — fallback domain dijamin tersedia offline.

### Fixed
- Perbaikan navigasi route.
- Perbaikan penanganan error koneksi server.

### Security
- Validasi session key di setiap request.
- Auto-logout jika masa akses habis.

---

## [Unreleased]

### Planned
- Push notification.
- Dark/light theme toggle.
- Multi-bahasa (ID/EN).
