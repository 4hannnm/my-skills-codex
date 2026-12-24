# Panduan Skill Codex

Skill memberi Codex panduan kerja untuk tugas tertentu. Panduan ini merangkum skill di instalasi Windows yang diperiksa dan memberi contoh prompt yang bisa langsung dipakai.

## Cara memanggil skill

1. Buka repo atau folder proyek di Codex.
2. Sebut nama skill, tugasnya, dan hasil yang kamu inginkan. Untuk skill plugin, pakai nama lengkap seperti `mattpocock-skills:grilling`.
3. Beri konteks seperti file, branch, commit, atau URL PR yang perlu diperiksa. Kalau hanya ingin laporan, tulis batas itu di prompt.

```text
Pakai $ponytail full untuk memperbaiki validasi email di formulir daftar.
Jalankan tes yang relevan dan ringkas perubahan yang perlu saya cek.
```

Kamu juga bisa menulis `Pakai skill ponytail` dengan bahasa biasa.

## Skill pengguna

| Skill | Kapan dipakai | Contoh prompt |
| --- | --- | --- |
| `design-taste-frontend` | Membuat, merombak, atau meninjau antarmuka web. | `Pakai $design-taste-frontend untuk perbaiki dashboard ini di desktop dan HP.` |
| `taste-copywriting` | Menulis teks website, tombol, formulir, dan pesan error. | `Pakai $taste-copywriting untuk ringkas teks onboarding dan pesan error.` |
| `ponytail` | Menerapkan solusi sederhana yang memenuhi kebutuhan. | `Pakai $ponytail full untuk perbaiki login dan jalankan tes terkait.` |
| `ponytail-review` | Meninjau perubahan, commit, atau PR. | `Pakai $ponytail-review untuk review branch ini terhadap main. Urutkan temuan menurut dampaknya.` |
| `ponytail-audit` | Mengaudit satu repo dan menyusun prioritas perbaikan. | `Pakai $ponytail-audit untuk audit repo ini dan berikan laporan saja.` |
| `ponytail-debt` | Mendaftar jalan pintas yang ditandai dengan komentar `shortcut:` dan `ponytail:`. | `Pakai $ponytail-debt untuk daftar shortcut yang masih ada.` |
| `ponytail-gain` | Melihat hasil benchmark yang didokumentasikan Ponytail. | `Pakai $ponytail-gain untuk tampilkan hasil benchmark.` |
| `ponytail-help` | Melihat perintah dan level Ponytail. | `Pakai $ponytail-help untuk jelaskan level yang tersedia.` |
| `ponytail-task-to-pr` | Mengerjakan tugas, menguji perubahan, membuka PR GitHub, dan menindaklanjuti review. | `/ponytail-task-to-pr <deskripsi tugas atau URL tiket>` |
| `grill-me` | Menguji rencana lewat tanya jawab. File lokal ini mengarahkan ke `grilling`. | `Pakai mattpocock-skills:grilling untuk uji rencana migrasi ini. Mulai dari keputusan paling penting.` |

`ponytail` punya level `lite`, `full` (bawaan), dan `ultra`, serta opsi `off`. Panggil `ponytail-task-to-pr` secara eksplisit saat kamu ingin alurnya melakukan push dan menulis di GitHub.

### Subskill desain

| Kebutuhan | Skill |
| --- | --- |
| Wordmark, logo satu warna, atau favicon | `taste-brand-mark` |
| Bagan perbandingan, rentang, jadwal, atau indikator | `taste-data-picture` |
| Ilustrasi produk atau halaman bergaya gambar | `taste-illustrate` |
| Kurasi, urutan, dan crop foto | `taste-image-direction` |
| Maskot dan variasi pose | `taste-mascot` |
| Dashboard operasional atau ruang kerja | `taste-style-operations`, `taste-style-workspace` |
| Portofolio, katalog, atau halaman yang dipimpin tipografi | `taste-style-index`, `taste-style-type` |
| Layout berbasis foto, produk, atau ruang | `taste-style-photographic`, `taste-style-objects`, `taste-style-space` |
| Desain bergaya cetak, visualisasi sinyal, atau karakter interaktif | `taste-style-print`, `taste-style-signal`, `taste-style-character` |

Contoh prompt `Pakai $taste-data-picture untuk menunjukkan perbandingan waktu respons sebelum dan sesudah perubahan.`

## Skill sistem dan plugin

| Tugas | Nama skill |
| --- | --- |
| Membuat atau mengedit gambar | `imagegen` |
| Pertanyaan tentang Codex atau mulai memakai API OpenAI | `openai-docs` |
| Membuat, memperbarui, atau memasang skill | `skill-creator`, `skill-installer` |
| Menentukan akar masalah bug | `mattpocock-skills:diagnosing-bugs`, `superpowers:systematic-debugging` |
| Merancang perubahan, menulis tes, atau memverifikasi hasil | `mattpocock-skills:codebase-design`, `mattpocock-skills:tdd`, `superpowers:writing-plans`, `superpowers:verification-before-completion` |
| Membuat desain atau mengimplementasikan frame Figma | `figma:figma-generate-design`, `figma:figma-design-to-code` |
| Menangani dokumen, PDF, slide, atau spreadsheet | `documents:documents`, `pdf:pdf`, `presentations:Presentations`, `spreadsheets:Spreadsheets` |
| Menulis halaman di ChatGPT Space | `pages:write-page` |
| Membuat situs, visualisasi, atau template dokumen | `sites:sites`, `visualize:visualize`, `template-creator:template-creator` |
| Membuat audio atau memahami video | `audiogen:generate-audio`, `video-tool:video-understanding` |
| Membuat pet animasi di ChatGPT Work | `work-pets:create-pet` |
| Mengoperasikan desktop atau lingkungan cloud | `computer-use:computer-use`, `cloud-environment:cloud-desktop`, `cloud-environment:cloud-environment-runtime` |
| Mengelola plugin | `plugin-management:plugin-management` |

Contoh prompt `Pakai superpowers:systematic-debugging untuk mencari akar masalah timeout sejak commit terakhir. Mulai dari log dan langkah reproduksi.`

## Cek skill di Windows

Jalankan di PowerShell untuk melihat file skill pengguna dan sistem yang ada di disk.

```powershell
$skillRoots = @(
    (Join-Path $env:USERPROFILE '.agents\skills')
    (Join-Path $env:USERPROFILE '.codex\skills')
)

foreach ($skillRoot in $skillRoots) {
    if (Test-Path -LiteralPath $skillRoot) {
        Get-ChildItem -LiteralPath $skillRoot -Recurse -Force -File -Filter SKILL.md |
            Select-Object -ExpandProperty FullName
    }
}
```

Plugin menyimpan file di `%USERPROFILE%\.codex\plugins\cache`. Satu plugin bisa punya beberapa skill atau versi. Untuk mengetahui mana yang bisa dipanggil, tanyakan di chat `Skill apa saja yang tersedia di sesi ini?`

Jika nama skill tidak dikenali, cek ejaan dan awalan plugin. Kamu juga bisa meminta Codex memeriksa file `SKILL.md` dan menjelaskan apakah skill itu tersedia di sesi. Sebagian alur memerlukan koneksi ke layanan terkait, misalnya Figma untuk membaca desain dan GitHub untuk membuka PR.