---
jenis: sumber
topik: git, github, inventori projek
dicipta: 2026-11-09
up: "[[Senarai Projek - Laptop dan GitHub]]"
---
# Cari semua projek dalam laptop dengan find, git dan gh

Berkaitan: [[Senarai Projek - Laptop dan GitHub]] · [[PowerShell dan Windows]] · [[2026-11-09]]

## Ringkasan dalam 3 ayat
Untuk inventori projek, cari folder `.git` dahulu, kemudian cari fail penanda projek (`artisan`, `composer.json`, `package.json`, `build.xml`, `*.ino`, `*.pbix`, `*.ipynb`) kerana banyak projek tidak pernah dijadikan repo git. Bandingkan dengan senarai repo dari `gh repo list` untuk tahu apa yang belum dimuat naik. Semak juga folder di akar `C:\` (contoh `C:\UITM`, `C:\MyProject`), kerana projek sering disimpan di luar folder pengguna.

## Perkara penting
- **Cari repo git** (Git Bash). `-prune` melangkau folder berat seperti `node_modules`, `vendor`, `AppData` dan `venv`:
  ```bash
  find . -maxdepth 6 \( -name node_modules -o -name vendor -o -name AppData -o -name .venv -o -name venv \) -prune -o -type d -name .git -print | sed 's#/\.git$##'
  ```
- **Cari fail penanda projek** dengan tarikh ubah suai: guna `-type f \( -name artisan -o -name '*.pbix' -o ... \) -printf '%TY-%Tm-%Td  %p\n'`.
- **Status setiap repo:**
  - `git -C "<folder>" remote get-url origin`: repo GitHub mana yang dipautkan
  - `git -C "<folder>" log -1 --format='%ad %s' --date=short`: commit terakhir
  - `git -C "<folder>" status --porcelain | wc -l`: bilangan perubahan belum commit
- **Senarai repo GitHub termasuk repo peribadi:** `gh repo list <user> --json ... --jq ...`. API awam `api.github.com/users/<user>/repos` hanya tunjuk repo awam. Dalam PowerShell 5.1, elakkan `ConvertFrom-Json`; lihat [[PowerShell 5.1 ConvertFrom-Json papar System.Object[] untuk tatasusunan JSON]].
- Jangan buka folder data peribadi semasa imbasan.

## Sumber asal
- Sesi Claude Code, 2026-11-09
