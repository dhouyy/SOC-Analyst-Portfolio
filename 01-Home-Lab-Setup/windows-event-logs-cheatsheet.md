# Windows Event Logs Cheat Sheet (Day 3 - SOC Analyst Lab)

Dokumentasi simulasi dan analisis Windows Security Event Logs di endpoint lab (`SOC-Windows`) menggunakan Event Viewer untuk mendeteksi aktivitas otentikasi mencurigakan, pembuatan akun backdoor, dan eskalasi privilege.

## 10 Windows Event ID Krusial (SOC Tier 1)

| Event ID | Log Channel | Deskripsi | Indikasi Serangan / Kenapa Penting |
| :--- | :--- | :--- | :--- |
| **4624** | Security | Successful Logon | Memantau login berhasil. Cek **Logon Type** (`2` = lokal, `3` = network, `5` = service, `10` = RDP) dan IP sumber. |
| **4625** | Security | Failed Logon | Deteksi awal **Brute Force** atau **Password Spraying** bila muncul berulang dalam waktu singkat. |
| **4634** | Security | Account Logged Off | Memetakan durasi sesi pengguna atau penyerang (*session timeline*). |
| **4648** | Security | Logon Using Explicit Credentials | Sering muncul saat *lateral movement* atau penggunaan kredensial akun lain (`runas`). |
| **4672** | Security | Special Privileges Assigned | Menandai login akun dengan hak istimewa tinggi (Admin / System). |
| **4688** | Security | New Process Created | Melacak eksekusi program baru (lebih lengkap jika digabung dengan **Sysmon Event ID 1**). |
| **4720** | Security | User Account Created | Indikasi *persistence* — penyerang membuat akun lokal baru sebagai pintu belakang. |
| **4726** | Security | User Account Deleted | Deteksi upaya menghapus jejak akun sementara yang dibuat penyerang. |
| **4732** | Security | Member Added to Local Group | Indikasi *privilege escalation*, misalnya memasukkan akun baru ke grup `Administrators`. |
| **1102** | Security | Audit Log Was Cleared | Tanda bahaya (*defense evasion*): seseorang sengaja menghapus seluruh Security Event Log. |

*(Catatan tambahan: **Sysmon Event ID 1** melengkapi 4688 dengan mencatat command-line penuh dan hash file eksekusi).*

## Bukti Simulasi & Analisis di Home Lab (`SOC-Windows`)

### 1. Failed Logon (`4625`)
![Event ID 4625 Failed Logon](./event-4625.PNG)
- **Temuan:** `SOC-WINDOWS\vboxuser` (Logon ID `0x1FDE6`) menjalankan percobaan login lokal (`Logon Type: 2`, proses `seclogo`, alamat sumber `::1`) ke akun non-eksisten `fakeuser` (`Status: 0xC000006D`, `Sub Status: 0xC0000064`) pada `12/19/2026 12:44:29 PM`.

### 2. Successful Logon (`4624`)
![Event ID 4624 Successful Logon](./event-4624.PNG)
- **Temuan:** Contoh aktivitas normal layanan Windows (`Logon Type: 5` - Service) oleh `NT AUTHORITY\SYSTEM` melalui `C:\Windows\System32\services.exe` (`Elevated Token: Yes`) pada `12/19/2026 12:51:19 PM`.

### 3. New User Created (`4720`)
![Event ID 4720 User Account Created](./event-4720.PNG)
- **Temuan:** Akun `SOC-WINDOWS\akun_test` dibuat oleh `vboxuser` (Logon ID `0x1FDE6`) pada `12/19/2026 12:44:37 PM`.

### 4. Privilege Escalation (`4732`)
![Event ID 4732 Member Added to Administrators](./event-4732.PNG)
- **Temuan:** Korelasi dari sesi Logon ID yang sama (`0x1FDE6`), akun `SOC-WINDOWS\akun_test` ditambahkan ke grup lokal berhak istimewa `BUILTIN\Administrators` pada `12/19/2026 12:44:37 PM`.

## Korelasi Investigasi
Seluruh rangkaian aktivitas simulasi (`4625` → `4720` → `4732`) berbagi **Logon ID `0x1FDE6`** milik `SOC-WINDOWS\vboxuser`, membuktikan bahwa percobaan login gagal, pembuatan akun baru, dan eskalasi privilege ke grup `Administrators` dieksekusi dari satu sesi yang sama.
