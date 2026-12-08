# Day 0: laboratoriyani tayyorlash

## Maqsad
Linux'ni amalda örganish uchun öz kompyuterimda xavfsiz labaratoriya qurish: Hyper-V'da Ubuntu Server VM, SSH orqali ulanish, VS Code Remote-SSH va konspektlar uchun GitHub repozitoriysi.

## Lab sxemasi
```mermaid
flowchart LR
    W["Windows host (Hyper-V, Windows Terminal, VS Code)"] -->|SSH| V["Ubuntu Server VM (VMubuntu01)"]
    V -->|git push over SSH| G["GitHub: linux-lab"]
```

## Muhit
| Qism | Tafsilot |
|---|---|
| Host | Windows 11, Hyper-V Manager |
| VM | `VMubuntu01`, Generation 2 |
| Guest OS | Ubuntu Server 26.04.1 LTS (Resolute Raccoon) |
| Resurslar | RAM 4096 MB (Linux'da `free -h` ~3.3 GiB körsatadi); virtual disk 30G, root volume (LVM) 14G (`df -h`) |
| Tarmoq | Hyper-V **Default Switch** (NAT), DHCP |
| Foydalanuvchi | `student` |
| Boshqaruv | SSH (Windows Terminal), VS Code Remote-SSH |
| Repozitoriy | github.com/shukrullo-olimov/linux-lab (public) |

## Qadamlar

### 1. VM yaratish (Hyper-V)
- Ubuntu Server LTS ISO'ni yukladim va Hyper-V Manager'da yangi VM yaratdim: **Generation 2**, tarmoq **Default Switch**, ISO DVD'ga ulangan.
- Generation 2 VM'da Secure Boot shabloni **"Microsoft UEFI Certificate Authority"** ga qöyilganini tekshirdim (aks holda Ubuntu yuklanmaydi).

### 2. Ubuntu Server örnatish
- Til va klaviatura, tarmoq DHCP orqali (Default Switch NAT, `172.28.x.x`), disk: guided storage (LVM).
- Server nomi `ubuntu01`, foydalanuvchi `student`, **OpenSSH server** belgilandi.

### 3. Birinchi yuklash
- Muammo: konsolda qora ekran va `waiting for cloud-init...` xabari chiqib qoldi.
- Yechim: kutdim va VM'ni qayta ishga tushirishdan oldin RAM ni 4096 MB ga özgartirdim (boshida 2048 MB edi). Keyin `Enable Dynamic Memory` ni ham öchirdim va Startup RAM ham 4096 MB böldi. Shundan keyin VM ishlab ketdi va `ubuntu01 login:` prompti chiqdi.

### 4. Yangilash va checkpoint
```bash
ip -br a
sudo apt update && sudo apt upgrade -y
sudo reboot
sudo poweroff
```
- `Use automatic checkpoints` belgisini öchirdim va Hyper-V özi yaratgan **`Automatic Checkpoint`** ni ham öchirdim: unga **Revert** qilish Ubuntu örnatilishidan oldingi holatga qaytarar edi.
- 53 ta yangilanishni örnatdim, VM'ni **reboot** qildim va checkpoint tozaroq bölishi uchun uni öchirib qöydim. 
- **`00-clean-install`** checkpoint'ini yaratdim. 

### 5. SSH orqali ulanish (Windows Terminal)
```powershell
ssh student@<VM-IP>
ssh student@ubuntu01.mshome.net
```
- Birinchi ulanishda host key fingerprint söradi, `yes` deb javob berdim, kalit `known_hosts` ga yoziladi.
- Default Switch IP'ni özgartirib turadi (`172.28.172.250` → `172.28.170.188`), shuning uchun **`ubuntu01.mshome.net` nomidan** foydalanaman.

### 6. VS Code Remote-SSH
- VS Code'ga **Remote - SSH** kengaytmasini örnatdim, `F1` → `Remote-SSH: Connect to Host...` → `student@ubuntu01.mshome.net`.
- Terminal (Terminal → New Terminal) VM ichida ochiladi. Tekshiruv:
```bash
pwd
hostname
echo $SHELL
git --version
```
Natija: `/home/student`, `ubuntu01`, `/bin/bash`, `git version 2.53.0`.

### 7. Git va GitHub

**7.1. Git'ni sozlash** (VM'da, bir marta):
```bash
git config --global user.name "Shukrullo Olimov"
git config --global user.email "<GitHub noreply email>"
git config --global init.defaultBranch main
git config --global --list
```
- Commit'larda ism va email yoziladi, shuning uchun GitHub'ning yashirin (noreply) manzilini ishlatdim.

**7.2. GitHub'da repozitoriy yaratish:** New repository → `linux-lab`, **public**, README / .gitignore / license **belgilanmagan** (bösh repozitoriy).

**7.3. Papkalar va lokal repozitoriy:**
```bash
mkdir -p ~/linux-lab/{notes,scripts,configs}
cd ~/linux-lab
touch scripts/.gitkeep configs/.gitkeep
git init
```
- Bösh papkalar Git'da kuzatilmaydi, shuning uchun `scripts/.gitkeep` va `configs/.gitkeep` fayllarini qöydim.
- VS Code'da papkani ochib, `README.md` va `notes/day0-setup.md` fayllarini yozdim. Ichma-ich `notes/notes/` papkasini `mv` va `rmdir` bilan tuzatdim ("Muammolar" jadvaliga qarang).

**7.4. SSH kalit va GitHub'ga ulanish:**
```bash
ssh-keygen -t ed25519 -C "linux-lab-vm"
cat ~/.ssh/id_ed25519.pub
ssh -T git@github.com
```
- `ssh-keygen` kalitni `~/.ssh/` ga yozadi: `id_ed25519` — maxfiy (hech kimga bermayman va commit qilmayman), `id_ed25519.pub` — ochiq.
- `cat` bilan ochiq kalitni körib, uni GitHub → Settings → SSH and GPG keys ga qöshdim.
- `ssh -T` birinchi marta host fingerprint'ini söradi, `yes` deb javob berdim. Natija: muvaffaqiyatli autentifikatsiya xabari.

**7.5. Birinchi commit va push:**
```bash
git status
git add .
git status
git commit -m "Add README and Day 0 notes"
git remote add origin git@github.com:shukrullo-olimov/linux-lab.git
git push -u origin main
git log --oneline
```
- `git status` ni `add` dan oldin va keyin ishlatib, fayllar "untracked" dan "to be committed" ga ötganini kördim.
- Birinchi commit: `064bdfb`. `git push -u` main tarmog'ini `origin/main` ga bog'ladi, keyingi safar faqat `git push` yetadi.

## Tekshiruv
| Tekshiruv | Natija |
|---|---|
| VM yuklanadi va login prompti chiqadi | bajarildi |
| SSH: IP va `mshome.net` nomi bilan | ishlaydi |
| VS Code Remote-SSH, ichki terminal | ishlaydi |
| `echo $SHELL` | `/bin/bash` |
| GitHub'ga SSH autentifikatsiya | muvaffaqiyatli |
| Birinchi push | `main -> main` |
| Checkpoint `00-clean-install` | olingan |

## Muammolar va yechimlar
| Muammo | Sabab / yechim |
|---|---|
| Qora ekran, `waiting for cloud-init` | kutdim va RAM ni kengaytirib qayta ishga tushirdim |
| `ssh student@<IP>` xato berdi (`The syntax of the command is incorrect`) | `<IP>` namuna belgi edi, uni haqiqiy manzil bilan almashtirish kerak. `ip -br a` dan IP'ni aniqlab ulandim |
| VM IP'si `reboot` dan keyin özgardi | Default Switch DHCP har safar boshqa IP berishi mumkin, shuning uchun `ubuntu01.mshome.net` nomi bilan ulanaman |
| `notes/notes/` ichma-ich papka qilib yubordim | `mv` va `rmdir` bilan tuzatdim |
| Markdown'da `~` matnni chizib qöydi | backtick ichida yozish kerak ekan (`` `~` ``) |

## Xulosalar
- Checkpoint — zaxira nusxa (backup) emas, u xuddi "Ctrl+Z" kabi; xavfli ish oldidan checkpoint qilib qöyish kerak.
- Hyper-V Default Switch IP'ni özgartirishi mumkin, nomdan foydalanish ishonchliroq.
- Maxfiy SSH kalit hech qachon repozitoriyga tushmasligi kerak, `ssh-keygen` uni `~/.ssh/` ga yozadi.
- Git sikli: `git add` → `git commit` → `git push`.
