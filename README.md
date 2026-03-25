# 📱 ARENAX — GitHub Pages orqali o'rnatish qo'llanmasi

## Kerakli fayllar (hammasi bir papkada bo'lsin)

```
arenax/
├── index.html          ← Asosiy dastur
├── manifest.json       ← PWA sozlamalari
├── sw.js               ← Offline ishlash
├── icon-192.png        ← Ilova ikonkasi (kichik)
├── icon-512.png        ← Ilova ikonkasi (katta)
└── README.md           ← Bu fayl
```

---

## 1-qadam: Ikonkalarni yaratish

**`icon_generator.html`** faylini brauzerda oching va **"Generate & Download Icons"** tugmasini bosing.
→ `icon-192.png` va `icon-512.png` yuklaydi.

Ularni `arenax/` papkasiga qo'ying.

---

## 2-qadam: GitHub akkaunt

1. **https://github.com** ga kiring
2. Agar akkaunt yo'q bo'lsa → **Sign up** → email, parol kiriting
3. Email orqali tasdiqlang

---

## 3-qadam: Yangi repository yaratish

1. GitHub asosiy sahifasida **"New"** yashil tugmasini bosing
2. **Repository name**: `arenax` yozing (yoki ixtiyoriy nom)
3. **Public** tanlang (muhim! GitHub Pages public repo uchun bepul)
4. **"Create repository"** tugmasini bosing

---

## 4-qadam: Fayllarni yuklash

### Variant A — Brauzerdan (eng oson):
1. Repository sahifasida **"uploading an existing file"** havolasini bosing
2. Barcha fayllarni drag & drop qiling:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. **"Commit changes"** tugmasini bosing

### Variant B — GitHub Desktop ilovasi:
1. **https://desktop.github.com** dan yuklab o'rnating
2. Ilovada `File → Clone repository` → sizning repo
3. Fayllarni papkaga nusxalang
4. `Commit to main` → `Push origin`

---

## 5-qadam: GitHub Pages yoqish

1. Repository sahifasida **Settings** (sozlamalar) tugmasini bosing
2. Chap menuda **Pages** bo'limini toping
3. **Source** → **Deploy from a branch** tanlang
4. **Branch**: `main` → `/root` → **Save**
5. 1-2 daqiqa kuting

---

## 6-qadam: Linkni olish

Settings → Pages sahifasida:
```
Your site is published at:
https://SIZNING_ISMINGIZ.github.io/arenax/
```

Bu link — sizning doimiy ARENAX manzilingiz! 🎉

---

## 7-qadam: Telefondan o'rnatish

### Android (Chrome):
1. Telefonda Chrome brauzerini oching
2. Yuqoridagi linkni kiriting
3. Biroz ishlating (birinchi yuklanish ~3-5 sek)
4. Chrome menyusida **"Bosh ekranga qo'shish"** / **"Add to Home screen"**
5. **"O'rnatish"** → Tayyor! 📱

### Android (avto-taklif):
- Ba'zan Chrome pastda banner ko'rsatadi: **"ARENAX ilovasini o'rnating"**
- Yoki sahifada **"📲 O'rnatish"** tugmasi paydo bo'ladi

### iOS (Safari):
1. Safari brauzerida linkni oching
2. Pastdagi **Share** (ulashish) tugmasini bosing
3. **"Add to Home Screen"** ni tanlang
4. **"Add"** → Tayyor!

---

## Offline ishlash

O'rnatilgandan so'ng internet bo'lmasa ham:
- ✅ Dastur to'liq ishlaydi
- ✅ Turnir ma'lumotlari saqlanadi
- ✅ Faqat birinchi marta internet kerak bo'ladi

---

## Yangilash (update)

Kelajakda yangi versiya chiqsa:
1. GitHub da `index.html` faylini yangilang
2. Telefon ilovasi avtomatik yangilanadi (internet bo'lganda)

---

## Muammolar va yechimlar

| Muammo | Yechim |
|--------|--------|
| "O'rnatish" tugmasi ko'rinmaydi | Sahifani HTTPS orqali oching (github.io ✅) |
| Offline ishlamayapti | Birinchi marta internetda to'liq yuklang |
| Yangilanmayapti | Brauzerda `Ctrl+Shift+R` bosing |
| iOS da o'rnatish yo'q | Safari ishlatish kerak, Chrome emas |

---

## Texnik ma'lumot

- **Framework**: Vanilla HTML/CSS/JS (hech qanday server kerak emas)
- **Ma'lumotlar**: `localStorage` (qurilmada saqlanadi)
- **Hajm**: ~110 KB (juda kichik)
- **Cache**: Service Worker orqali barcha resurslar keshlanadi

---

*ARENAX v3 — Kibersport Turnir Boshqaruvi*
