# ☠️ Takhirov Fazliddin C2 Framework v2.0 - Professional Report ☠️

## 🌐 Loyiha haqida (Overview)
**Takhirov Fazliddin C2 Framework** - bu kiberxavfsizlik mutaxassislari va pentesterlar uchun yaratilgan professional Red Teaming platformasi. Tizim masofaviy Windows kompyuterlarni boshqarish, buyruqlar yuborish va ma'lumotlarni yig'ish (C2 - Command & Control) uchun mo'ljallangan. 

Loyiha ikki qismdan iborat:
1.  **C2 Server**: Python Flask & SocketIO asosidagi boshqaruv markazi.
2.  **Windows Agent**: C++ tilida yozilgan, Win32 API va Evasion (himoyalarni chetlab o'tish) texnologiyalariga ega payload.

---

## 🛠 Texnik Imkoniyatlar (Features)
*   **Stealth (Yashirinlik)**: 
    *   Antiviruslarni (AMSI, ETW) chetlab o'tish.
    *   `ntdll.dll` unhooking texnikasi orqali tizim chaqiruvlarini himoya qilish.
    *   Sandbox deteksiyasi (virtual muhitlarda ishga tushmaslik).
*   **Interface**: 
    *   Matrix-style professional Web dashboard.
    *   Real-vaqtda interactive terminal (SocketIO).
*   **Payload Customization**:
    *   Maxsus `exe` nomi berish imkoniyati.
    *   Istalgan `.ico` ikonkasini o'rnatish (Social Engineering uchun).
*   **Stateful Shell**: `cd` buyrug'i orqali papkalar bo'ylab harakatlanish va natijalarni olish.

---

## 🚀 O'rnatish va Ishga tushirish (Usage Guide)

### 1. Talablar (Prerequisites)
Tizim Linux (Kali Linux tavsiya etiladi) muhitida ishlaydi. Quyidagi dasturlar bo'lishi shart:
*   Python 3.x
*   MinGW-w64 (Windows uchun kompilyatsiya qilishga)

### 2. Tezkor Sozlash (Quick Setup)
Loyihani sozlash va birinchi payloadni yaratish juda oson qilingan:

1.  Terminalda loyiha papkasiga kiring.
2.  `quick_setup.sh` skriptini ishga tushiring:
    ```bash
    bash quick_setup.sh
    ```
3.  **Skript sizdan quyidagilarni so'raydi:**
    *   **Server IP**: Kali Linuxingizning IP manzili.
    *   **Portlar**: Agent ulanishi va Web panel uchun portlar.
    *   **Payload Name**: Yaratiladigan `exe` faylning nomi (masalan: `Chrome_Update`).
    *   **Icon**: `.ico` fayl manzili (tanlamasangiz standart qoladi).

### 3. Serverni Boshqarish
Sozlash tugagandan so'ng, serverni quyidagi buyruq bilan start qilasiz:
```bash
python3 c2_server.py
```
*   **Web Panel**: `http://localhost:5000` (yoki siz tanlagan port).
*   **Listener**: Port `4444` agentlar ulanishini kutadi.

---

## 📑 Hujum Strategiyasi (Attack Scenario Report)

### 1-bosqich: Tayyorlov (Weaponization)
Pentester `quick_setup.sh` yordamida `System_Optimizer.exe` nomli fayl yaratadi va unga ishonchli ikonka o'rnatadi. Bu fayl orqa fonda juda kuchli anti-AV funksiyalarni saqlaydi.

### 2-bosqich: Kirish (Delivery & Execution)
Yaratilgan `exe` fayl ijtimoiy muhandislik orqali Windows tizimiga yuboriladi. Foydalanuvchi uni ishga tushirishi bilan, dastur hech qanday oyna ko'rsatmasdan (Silent mode) serverga ulanadi.

### 3-bosqich: Boshqarish (Command & Control)
Serverning Web interfeysida yangi agent paydo bo'ladi. Pentester quyidagi komandalarni bajarishi mumkin:
*   `whoami`, `ipconfig`, `dir` - Tizim haqida ma'lumot olish.
*   `cd [papka]` - Fayl tizimi bo'ylab harakatlanish.
*   `persist` - Tizimda o'rnashib qolish (Registry orqali).

---

## ⚠️ Ogohlantirish (Disclaimer)
Ushbu loyiha faqat ta'lim va qonuniy kiberxavfsizlik testlari (Pentesting) uchun yaratilgan. Muallif ushbu dasturning noto'g'ri yoki noqonuniy qo'llanilishi uchun javobgarlikni zimmasiga olmaydi.

**Developer:** [@Fazliddin_Cyber](https://t.me/Fazliddin_Cyber)
**Edition:** Cyber Pirate Edition ☠️
