# Kali Linux — Commands & Cheat-sheet

**Kompakt cheat-sheet va foydali buyruqlar toʻplami** — Kali Linux/Ubuntu asosida kiberxavfsizlik mashqlari uchun.  
Ushbu repo boshlangʻich va oʻrta darajadagi amaliyotlar uchun tezkor eslatma (reference) vazifasini oʻtaydi.

---

## 📁 Fayllar
- `commands.md` — asosiy buyruqlar va qisqacha izohlar (shartli bo‘limlangan)
- `README.md` — ushbu fayl (profil uchun kirish)
- `notes/` (ixtiyoriy) — qoʻshimcha skriptlar, misollar yoki config fayllar

---

## 🚀 Maqsad
- Tezda kerakli buyruqlarni topish (network troubleshooting, scanning, packet capture, Metasploit va boshqalar).
- Lab mashgʻulotlarda va CTF vazifalarida vaqtni tejash.
- Yangi boshlovchilar uchun amaliy qoʻllanma.

---

## ⚙️ Asosiy bo‘limlar (summary)
1. Asosiy tizim buyruqlari  
2. Tarmoq (IP/interfaces, routing)  
3. Skanerlash (Nmap)  
4. Trafik yozish va tahlil (tcpdump, Wireshark)  
5. Metasploit asosiy buyruqlari  
6. OSINT va foydali utilitalar  
7. Python va skript ishga tushirish

---

## 🧾 Toʻliq buyruqlar (tezkor reference)

### 1. Asosiy
- `sudo su` — rootga oʻtish  
- `sudo -i` — interactive root shell  
- `apt update && apt upgrade -y` — tizim va paketlarni yangilash  
- `dpkg -l | grep <package>` — paket holatini tekshirish  
- `chmod +x file.sh && ./file.sh` — skriptga ruxsat berish va ishga tushirish

### 2. Tarmoq (interfaces & routing)
- `ip a` — tarmoq interfeyslarini va IP manzillarni koʻrish  
- `ip link set dev eth0 up` — interfeysni yoqish  
- `ip route` yoki `ip route show` — routing jadvali  
- `ip neigh` — ARP jadvali  
- `ifconfig` — (eski, lekin foydali)  
- `route -n` — routing jadvali (qoʻshimcha)

### 3. Tarmoq tekshiruvlari
- `ping 8.8.8.8 -c 4` — ping test (4 paket)  
- `traceroute example.com` yoki `traceroute -n example.com` — marshrutni koʻrish  
- `ss -tuln` — ochiq portlar va listening socketlar  
- `netstat -tulpn` — (agar mavjud boʻlsa) tarmoqqa bogʻlangan protsesslarni koʻrsatadi

### 4. Nmap (skanerlash)
- `nmap -sS -Pn -p 1-1024 192.168.1.1` — TCP SYN scan (tezyurar)  
- `nmap -sV -sC -oN result.txt target` — service/version + default scripts  
- `nmap -A -T4 target` — aggressive detection (OS, version, scripts)  
- `nmap -oX output.xml target` — XML format output

### 5. Trafik yozish va tahlil
- `tcpdump -i eth0 -w capture.pcap` — pcap faylga yozish  
- `tcpdump -i eth0 port 80 -w http.pcap` — port filtr bilan yozish  
- `tcpdump -r capture.pcap` — pcapni oʻqish  
- `wireshark` — GUI tahlil (pcap ochish)

### 6. Metasploit (tezkor)
- `msfconsole` — Metasploit konsoli ishga tushurish  
- `search vsftpd` — eksploit qidirish  
- `use exploit/path/name` — eksploitni tanlash  
- `set RHOSTS 192.168.1.10` — maqsadni sozlash  
- `set LHOST 10.10.14.5` — callback IP  
- `run` yoki `exploit` — ekspluit qoʻllash

### 7. Web & HTTP
- `curl -I https://example.com` — headerlarni koʻrish  
- `curl -v http://example.com` — verbose HTTP request  
- `nikto -h http://target` — web server scanning (nikto)

### 8. HTTP bruteforce / fuzzing (ogohlantirish)
- `wfuzz -c -z file,wordlist.txt --hc 404 http://target/FUZZ` — URL fuzzing  
- `dirb http://target /usr/share/wordlists/dirb/common.txt` — directory brute

### 9. OSINT & yordamchi utilitalar
- `theHarvester -d example.com -l 500 -b google` — email/user harvesting  
- `whois example.com` — domen maʼlumotlari  
- `dig +short example.com ANY` — DNS maʼlumotlari

### 10. Python & skriptlar
- `python3 scanner.py 192.168.1.1-50 20-1024` — misol skaner ishga tushirish  
- `python3 -m http.server 8000` — oddiy file server

---

## 🔐 Xavfsizlik va etik qoidalar
Ushbu repositorydagi buyruqlar va vositalar kuchli imkoniyatlarga ega. Ularni faqat:
- o‘z test muhitlaringizda, yoki  
- ruxsat berilgan maqsadlarda ishlating.  

Ruxsatsiz skanerlash yoki ekspluatatsiya qilish qonuniy masalalarga olib kelishi mumkin.

---

## 📚 Qo‘shimcha resurslar
- Kali Linux docs: https://www.kali.org/docs/  
- Nmap guide: https://nmap.org/book/  
- Metasploit Unleashed: https://www.offensive-security.com/metasploit-unleashed/  
- The OSINT Framework: https://osintframework.com/

---

## 📝 Hissangiz va yangilanishlar
Agar foydali qoʻshimchalar, xatoliklar yoki yaxshilash takliflaringiz boʻlsa — issues oching yoki pull request yuboring.  
Mazkur cheat-sheetni muntazam yangilab boraman.

---

**Muallif:** Azatov Abdusamat — Cybersecurity Student  
**Bog‘lanish:** abdusamatazatov120@gmail.com
