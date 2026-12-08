# Day 1: shell va fayl tizimi

## Nima qildim
Ubuntu Server VM'da (Hyper-V) terminal orqali Linux fayl tizimida yurishni, fayl va papkalar bilan ishlashni, matn fayllarini öqish va qidirishni, `grep`, `cut`, `sort`, `uniq` buyruqlarini quvur (pipe) bilan ulashni mashq qildim. Kun oxirida konspektni Git orqali GitHub'ga yubordim.

## Mening muhitim
- VM: `VMubuntu01` (Hyper-V), Ubuntu Server 26.04.1 LTS (Resolute Raccoon), yadro 7.0.0-44-generic
- Foydalanuvchi: `student`, SSH orqali Windows Terminal va VS Code Remote-SSH bilan ulanaman
- Root filesystem: `/dev/mapper/ubuntu--vg-ubuntu--lv`, 14G, `/` ga ulangan (LVM logical volume)
- `/boot` — `/dev/sda2` (2.0G), `/boot/efi` — `/dev/sda1` (1.1G); `tmpfs` bölimlari RAM'da
- RAM 3.3Gi, swap 2.5Gi (`/swap.img` fayli)

## Asosiy tushunchalar
- Linux'da bitta fayl daraxti bor, ildizi `/` (Windows'dagi `C:\`, `D:\` yöq). Katta-kichik harf farq qiladi.
- `cd ~` — home (`/home/student`), `cd /` — root (daraxtning tepasi). `/root` esa root foydalanuvchisining home papkasi, `/` bilan adashtirmaslik kerak.
- Root filesystem — `df -h` da "Mounted on" ustunida `/` ga ulangan fayl tizimi.
- `rm` Recycle Bin'siz öchiradi, `rm -r` dan oldin `pwd` va `ls` bilan tekshiraman.
- `>` ustidan yozadi, `>>` oxiriga qöshadi, `2>` xatolarni faylga yönaltiradi.
- Bash — shell (terminal oynasi ichida buyruqlarni bajaradigan dastur), PowerShell'ning Linux'dagi qarindoshi.

## Muhim buyruqlar
| Buyruq | Nima qiladi |
|---|---|
| `pwd`, `ls -la`, `cd` | qayerdaman, röyxat (yashirin fayllar bilan), yurish |
| `mkdir -p`, `touch`, `cp`, `mv`, `rm -ri`, `ln -s` | yaratish, nusxa, köchirish/nomini özgartirish, öchirish, symlink |
| `cat`, `less`, `head`, `tail`, `wc -l` | faylni öqish va sanash |
| `grep -i -n -v -c` | qidirish (harf farqsiz, qator raqami, teskari, soni) |
| `cut -d: -f1`, `sort`, `uniq -c` | ustun ajratish, saralash, takrorlarni sanash |
| `find /etc -name "*.conf"` | fayl qidirish |
| `df -h`, `free -h`, `uname -a`, `uptime` | disk, xotira, yadro, ishlash vaqti |

## Natijalar va xulosalar
**`/etc/passwd`** 33 qator. Shell böyicha taqsimot (`cut -d: -f7 | sort | uniq -c`): 29 tasi `/usr/sbin/nologin`, 2 tasi `/bin/bash` (root va student), 1 tasi `/bin/sync`, 1 tasi `/bin/false`. 29 + 2 + 1 + 1 = 33, `wc -l` bilan mos. Ya'ni köp tizim akkauntlari login qila olmaydi.

**Quvur (pipe) misoli:**
```bash
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -nr
```

**`/var/log`** da `auth.log`, `syslog`, `kern.log`, `dpkg.log`, `journal/`, `apt/`, `installer/` kabi fayllar va papkalar bor.

**`auth.log` tahlili** (`sudo cut -d' ' -f5- /var/log/auth.log | sort | uniq -c | sort -nr | head`): eng köp takrorlangani `session closed for user root` (38) va `session opened for user root(uid=0) by root(uid=0)` (33). Ular `sudo`/tizim jarayonlari ochgan va yopgan sessiyalar. `session opened for user student ... by student(uid=0)` (17) — student uchun sessiyalar (taxminan SSH kirishlarim va tizim sessiyalari). `listening on port 22` — sshd ishga tushishi.

**`journalctl -n 200`** natijasi: `sysstat-collect.service` tez-tez ishga tushadi (statistikani yig'ish), `fwupd-refresh.service` firmware metadata'sini yangilaydi, `chronyd` vaqtni sinxronlaydi (`2.ntp.ubuntu.com`).

## PowerShell ↔ Bash
| PowerShell | Bash |
|---|---|
| `Get-ChildItem` | `ls` |
| `Get-Location` / `Set-Location` | `pwd` / `cd` |
| `Get-Content` | `cat`, `less` |
| `Select-String` | `grep` |
| `Measure-Object -Line` | `wc -l` |
| `Group-Object` / `Sort-Object` | `sort \| uniq -c` |
| `Get-Help` | `man`, `--help` |

PowerShell buyruqlar orasida obyektlarni, Bash esa matnni uzatadi.

## Xatolarim va nimani örgandim
- `notes` papkasini ichma-ich yaratib qöygandim (`notes/notes/`), `mv` va `rmdir` bilan tuzatdim.
- Faylda oxirgi satr newline bilan tugamasa, `cat` natijasi keyingi prompt bilan yopishib qoladi. VS Code'da "Insert Final Newline" ni yoqdim.
- Markdown'da kod bloklari (```) va `~` belgisini backtick ichida yozish kerak, bölmasa matn chizilib qoladi.
- Dastlab "kök disk" deb yozgandim, tög'risi — root filesystem (`/`).
