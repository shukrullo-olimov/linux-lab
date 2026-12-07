whoami
hostname
pwd
uname -a
cat /etc/os-release
uptime
df -h
free -h
whoami kim, hostname qaysi mashina, pwd qaysi papkadaman.
uname -a yadro (kernel) versiyasi, os-release — Ubuntu versiyasi.
df -h disklar (13 GB kök disk), free -h xotira (inson o'qiydigan birliklar: -h).

ls
ls -l
ls -la ~
cd /
ls
cd /etc
pwd
cd ..
cd -
cd ~
cd /var/log
ls
cd ~

ls -l — tafsilotli ro'yxat, -a — yashirin fayllar (nuqta bilan boshlanadi: .bashrc, .ssh).
cd .. bir daraja yuqoriga, cd - oldingi joyga qaytish, cd ~ uyga (/home/student).
Mutlaq yo'l / dan boshlanadi (/etc/ssh), nisbiy yo'l hozirgi joydan (../notes).

Asosiy shoxlar (esda tuting, bir marta ls / bilan körib chiqing):

Papka	Nima uchun
/etc	tizim va dasturlar sozlamalari
/var	o'zgaruvchan ma'lumot, /var/log — loglar
/home	foydalanuvchilar papkalari
/usr	dasturlar va kutubxonalar
/tmp	vaqtinchalik fayllar
/proc, /dev	yadro va qurilmalar ("fayl" körinishida)

Qulaylik: Tab — nomni tugatadi (bir necha marta bossangiz variantlarni körsatadi), ↑ — oldingi buyruq, Ctrl+R — tarixdan qidirish, Ctrl+C — buyruqni to'xtatish, Ctrl+L — ekranni tozalash.


cd ~ va cd /

Ikkalasi turli papkaga olib boradi:

Buyruq	Qayerga	To'liq yo'l	Windows'da qanday
cd ~	home directory (sizning uyingiz)	/home/student	C:\Users\shaolimov ga o'xshash
cd /	root directory (butun daraxtning eng tepasi)	/	har bir diskning C:\ i emas, hamma narsa ostida turgan yagona tepa

student@ubuntu01:~$ — ~ degani "hozir home'dasiz".
student@ubuntu01:/$ — / degani "hozir root'dasiz".
student@ubuntu01:~/linux-lab$ — home ichidagi linux-lab (~/linux-lab = /home/student/linux-lab).

Tekshirish uchun:

bash
cd ~ && pwd
cd / && pwd
cd ~/lab && pwd
cd && pwd

mkdir -p ~/lab/{docs,scripts,logs,tmp}
cd ~/lab
touch docs/a.txt docs/b.txt scripts/hello.sh
ls -R
sudo apt install -y tree
tree

cp docs/a.txt tmp/
mv tmp/a.txt tmp/c.txt
cp -r docs docs_backup
ln -s docs/b.txt link_b
ls -l

O'chirish:

bash
rm tmp/c.txt
rm -ri docs_backup

Ogohlantirish: Linux'da Recycle Bin yöq. rm fayllarni butunlay öchiradi. Shuning uchun rm -r dan oldin har doim pwd va ls bilan qayerdaligingizni tekshiring, va ayniqsa / yoki ~ ni sudo bilan öchirishga urinmang. Mashqda -i (so'rab öchirish) ishlating.

Matn bilan ishlash (15 daqiqa)
bash
cat /etc/hostname
cat /etc/os-release
less /etc/passwd          # chiqish: q
head -5 /etc/passwd
tail -5 /etc/passwd
wc -l /etc/passwd

Matn yozish va yo'naltirish:

bash
echo "salom" > ~/lab/docs/test.txt        # ustidan yozadi
echo "ikkinchi qator" >> ~/lab/docs/test.txt   # oxiriga qöshadi
cat ~/lab/docs/test.txt
ls /mavjud_emas 2> ~/lab/logs/err.txt     # xatoni faylga
cat ~/lab/logs/err.txt
> — fayl ustidan yozadi, >> — oxiriga qöshadi, 2> — xato oqimini yo'naltiradi.
Tahrirlash: nano ~/lab/docs/test.txt (saqlash Ctrl+O + Enter, chiqish Ctrl+X), yoki VS Code Explorer'da ochasiz.
E. Qidirish va "quvur" (30 daqiqa, chuqurroq blok)

Quvur (|) bir buyruqning natijasini keyingi buyruqqa uzatadi, xuddi PowerShell'dagidek, lekin Linux'da uzatiladigan narsa matn.

bash
grep root /etc/passwd
grep -i "ubuntu" /etc/os-release
grep -n -v "nologin" /etc/passwd
grep -c "bash" /etc/passwd
cut -d: -f1 /etc/passwd | sort
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -nr

grep qidirish (-i harf farqsiz, -n qator raqami, -v teskari, -c soni), cut -d: -f1 ustunni ajratish, sort saralash, uniq -c takrorlarni sanash.

bash
find /etc -name "*.conf" 2>/dev/null | head
find ~ -type f -size +1k 2>/dev/null | head
find /var/log -type f 2>/dev/null

find papka bo'ylab qidiradi (-name nom, -type f fayl, -size hajm). 2>/dev/null ruxsat xatolarini yashiradi.

Asosiy vazifa (loglarni tahlil qilish). Avval log qayerda ekanini tekshiring:

bash
ls /var/log

Agar auth.log bölsa:

bash
sudo cut -d' ' -f5- /var/log/auth.log | sort | uniq -c | sort -nr | head

Bölmasa (yangi Ubuntu'larda loglar journald da), shunday qiling:

bash
sudo journalctl -n 200 --no-pager | cut -d' ' -f5- | sort | uniq -c | sort -nr | head

cd

PowerShell	Bash
Get-ChildItem	ls
Get-Location / Set-Location	pwd / cd
Get-Content	cat, less
Select-String	grep
Measure-Object -Line	wc -l
Group-Object / Sort-Object	sort | uniq -c
Get-Help	man, --help