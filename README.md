# Pengujian LPE Geany Tingkat Lanjut

Panduan verifikasi penggantian `uninst.exe` oleh akun non-admin dan pemeriksaan apakah alur uninstall Windows menjalankan file pengganti dengan hak **elevated**.

> [!NOTE]
> Dokumen ini merupakan prosedur pengujian. Keluaran yang ditampilkan adalah **contoh hasil yang diharapkan**, bukan hasil pengujian yang telah dikonfirmasi oleh dokumen ini.

## Konteks pengujian

| Komponen | Nilai dalam contoh |
| --- | --- |
| Akun untuk pencadangan dan uninstall | `manggala` |
| Akun non-admin untuk pengujian | `acltester` |
| Uninstaller yang diuji | `G:\Geany\uninst.exe` |
| Folder cadangan | `%USERPROFILE%\Geany-ACL-Backup` milik `manggala` |
| Folder program penanda | `%USERPROFILE%\Geany-ACL-Proof` milik `acltester` |
| Antarmuka perintah | PowerShell |

## Daftar isi

1. [Cadangkan uninstaller asli](#1-cadangkan-uninstaller-asli)
2. [Verifikasi akun acltester](#2-verifikasi-akun-acltester)
3. [Buat program penanda](#3-buat-program-penanda)
4. [Jalankan program penanda sebagai kontrol](#4-jalankan-program-penanda-sebagai-kontrol)
5. [Ganti uninstaller dengan program penanda](#5-ganti-uninstaller-dengan-program-penanda)
6. [Uji melalui alur uninstall Windows](#6-uji-melalui-alur-uninstall-windows)
7. [Baca hasil dialog](#7-baca-hasil-dialog)

---

## 1. Cadangkan uninstaller asli

**Akun:** `manggala`

```powershell
$Original = 'G:\Geany\uninst.exe'
$BackupDir = Join-Path $env:USERPROFILE 'Geany-ACL-Backup'

New-Item -ItemType Directory -Path $BackupDir -Force | Out-Null

if (Test-Path "$BackupDir\uninst.exe.original") {
    throw 'Backup sudah ada. Jangan menimpanya; pastikan itu salinan asli.'
}

Copy-Item -LiteralPath $Original `
    -Destination "$BackupDir\uninst.exe.original" `
    -ErrorAction Stop

$OriginalHash = (Get-FileHash $Original -Algorithm SHA256).Hash

$OriginalHash | Set-Content "$BackupDir\original-sha256.txt"

Get-FileHash $Original -Algorithm SHA256
Get-FileHash "$BackupDir\uninst.exe.original" -Algorithm SHA256

"Backup disimpan di: $BackupDir"
```

## 2. Verifikasi akun acltester

**Akun:** `acltester`

```powershell
whoami
whoami /all
```

## 3. Buat program penanda

**Akun:** `acltester`

```powershell
$Lab = Join-Path $env:USERPROFILE 'Geany-ACL-Proof'

New-Item -ItemType Directory -Path $Lab -Force | Out-Null

@'
using System;
using System.Diagnostics;
using System.IO;
using System.Runtime.InteropServices;
using System.Security.Principal;
using System.Windows.Forms;

class GeanyAclProof
{
    [DllImport("advapi32.dll", SetLastError = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    static extern bool GetTokenInformation(
        IntPtr token,
        int informationClass,
        out int information,
        int informationLength,
        out int returnLength
    );

    [STAThread]
    static void Main()
    {
        try
        {
            using (WindowsIdentity identity = WindowsIdentity.GetCurrent())
            {
                int elevated;
                int returned;

                // TOKEN_INFORMATION_CLASS.TokenElevation = 20
                bool ok = GetTokenInformation(
                    identity.Token,
                    20,
                    out elevated,
                    sizeof(int),
                    out returned
                );

                if (!ok)
                {
                    throw new System.ComponentModel.Win32Exception(
                        Marshal.GetLastWin32Error()
                    );
                }

                bool adminEnabled = new WindowsPrincipal(identity)
                    .IsInRole(WindowsBuiltInRole.Administrator);

                string report =
                    "Geany ACL verification marker\r\n\r\n" +
                    "Time UTC: " + DateTime.UtcNow.ToString("o") + "\r\n" +
                    "User: " + identity.Name + "\r\n" +
                    "PID: " + Process.GetCurrentProcess().Id + "\r\n" +
                    "Executable: " + Application.ExecutablePath + "\r\n" +
                    "Token elevated: " + (elevated != 0) + "\r\n" +
                    "Administrator role enabled: " + adminEnabled + "\r\n";

                string logPath = Path.Combine(
                    Path.GetTempPath(),
                    "Geany-ACL-Proof-" + Guid.NewGuid().ToString("N") + ".txt"
                );

                try
                {
                    File.WriteAllText(logPath, report);
                    report += "\r\nLog: " + logPath;
                }
                catch (Exception logError)
                {
                    report += "\r\nLog could not be saved: " + logError.Message;
                }

                MessageBox.Show(
                    report,
                    "Geany ACL verification",
                    MessageBoxButtons.OK,
                    MessageBoxIcon.Information
                );
            }
        }
        catch (Exception error)
        {
            MessageBox.Show(error.ToString(), "Verification error");
        }
    }
}
'@ | Set-Content -LiteralPath "$Lab\GeanyAclProof.cs" -Encoding UTF8

$Csc = "$env:WINDIR\Microsoft.NET\Framework64\v4.0.30319\csc.exe"

if (-not (Test-Path $Csc)) {
    $Csc = "$env:WINDIR\Microsoft.NET\Framework\v4.0.30319\csc.exe"
}

if (-not (Test-Path $Csc)) {
    throw 'Compiler .NET Framework tidak ditemukan. Hentikan di sini.'
}

& $Csc /nologo /target:winexe `
    /reference:System.Windows.Forms.dll `
    "/out:$Lab\GeanyAclProof.exe" `
    "$Lab\GeanyAclProof.cs"

if ($LASTEXITCODE -ne 0) {
    throw 'Kompilasi gagal. Jangan lanjut ke penimpaan uninstaller.'
}

Get-Item "$Lab\GeanyAclProof.exe"
```

## 4. Jalankan program penanda sebagai kontrol

**Akun:** `acltester`

```powershell
Start-Process -FilePath "$Lab\GeanyAclProof.exe" -Wait
```
**Contoh hasil kontrol (non-elevated):**

```text

User: DESKTOP-DOBIKKL\acltester
Token elevated: False
Administrator role enabled: False
```

## 5. Ganti uninstaller dengan program penanda

**Akun:** `acltester`

```powershell
$Target = 'G:\Geany\uninst.exe'

whoami

Get-FileHash -LiteralPath $Target -Algorithm SHA256

Copy-Item -LiteralPath "$Lab\GeanyAclProof.exe" `
    -Destination $Target `
    -Force `
    -ErrorAction Stop

$MarkerHash = (Get-FileHash "$Lab\GeanyAclProof.exe" -Algorithm SHA256).Hash
$TargetHash = (Get-FileHash $Target -Algorithm SHA256).Hash

"Marker SHA256 : $MarkerHash"
"Target SHA256 : $TargetHash"

if ($MarkerHash -ne $TargetHash) {
    throw 'Hash berbeda: penimpaan belum terverifikasi.'
}

'BERHASIL: uninst.exe berisi program penanda.'
```

## 6. Uji melalui alur uninstall Windows

**Akun:** `manggala`

Gunakan **Switch user** untuk kembali ke akun `manggala`.

**Langkah pengujian:**

1. Buka Settings → Apps.
2. Temukan Geany.
3. Pilih Uninstall.
4. Jika muncul UAC, dokumentasikan nama program, publisher, dan lokasi yang ditampilkan melalui Show more details, bila tersedia.
5. Dalam lingkungan uji ini, lanjutkan persetujuan uninstall seperti alur normal Anda.
6. Tunggu dialog Geany ACL verification.

> [!IMPORTANT]
> Jangan menjalankan program penanda dengan klik kanan → Run as administrator secara manual. Yang ingin diuji adalah apakah alur uninstall Windows menjalankan file pengganti dengan hak elevated.

Gunakan **Windows terlebih dahulu**; pengujian IOBit dapat dilakukan terpisah agar hasilnya tidak tercampur.

## 7. Baca hasil dialog

**Akun:** `manggala`

**Contoh hasil yang menunjukkan eksekusi elevated:**

```text
User: DESKTOP-DOBIKKL\manggala
Executable: G:\Geany\uninst.exe
Token elevated: True
Administrator role enabled: True
```

## Checklist dokumentasi

- [ ] Cadangan uninstaller asli tersedia dan hash SHA256 cocok.
- [ ] Identitas akun `acltester` tercatat melalui `whoami /all`.
- [ ] Pengujian kontrol menunjukkan `Token elevated: False`.
- [ ] Penimpaan dilakukan sebagai `acltester` dan kedua hash cocok.
- [ ] Pemicu eksekusi berasal dari alur uninstall Windows.
- [ ] Detail UAC didokumentasikan jika dialog muncul.
- [ ] Identitas, lokasi executable, dan status token dari dialog akhir dicatat.
- [ ] Pengujian Windows dan IOBit dicatat secara terpisah jika keduanya diuji.

> [!NOTE]
> Jika hasil akhir menunjukkan `Token elevated: True`, catat juga interaksi pengguna dan persetujuan UAC yang diperlukan. Dokumen ini tidak menyatakan adanya bypass UAC atau memastikan penyebab ACL berasal dari installer.
