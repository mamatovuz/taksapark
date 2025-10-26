# TAXSICHI ELITE BOT

**Tavsif:**  
TAXSICHI ELITE BOT – Telegramda ishlaydigan real taksi buyurtma botidir.  
Foydalanuvchilar: buyurtma berish, yangiliklarni ko‘rish, admin bilan aloqa.  
Adminlar: foydalanuvchilarni boshqarish, yangi admin qo‘shish, buyurtmalar va kontaktlarni kuzatish.

---

## **Loyihaning tuzilishi**
```
taxsichi_elite_bot/
│
├── .env
├── docker-compose.yml
├── bot/
│   ├── main.py
│   ├── database.py
│   ├── utils.py
│   ├── Dockerfile.bot
│   └── requirements.txt
└── admin/
    ├── main.py
    ├── models.py
    ├── database.py
    ├── Dockerfile.admin
    └── requirements.txt
```

---

## **1️⃣ .env sozlamalari**
`.env` faylini root papkada yaratish va quyidagilarni kiritish:
```
BOT_TOKEN=your_bot_token
ADMIN_ID=your_admin_id
POSTGRES_USER=taxsichi
POSTGRES_PASSWORD=taxsichi_pass
POSTGRES_DB=taxsichi
DATABASE_URL=postgresql+asyncpg://taxsichi:taxsichi_pass@postgres/taxsichi
TARIFF_PER_KM=3000
CURRENCY=UZS
REDIS_URL=redis://redis:6379/0
ENV=production
```

---

## **2️⃣ Docker Compose**
`docker-compose.yml` fayli orqali barcha xizmatlarni ishga tushirish:

```bash
docker-compose up -d postgres redis   # DB va Redis ishga tushadi
docker-compose up -d bot              # Telegram bot ishga tushadi
docker-compose up -d admin            # Admin panel ishga tushadi
```

---

## **3️⃣ Bot foydalanuvchi qo‘llanmasi**
- `/start` – ro‘yxatdan o‘tish va boshlash
- `📲 Ro'yxatdan o'tish` – telefon orqali ro‘yxatdan o‘tish
- `🚕 Buyurtma berish` – joylashuvni yuborib taksi chaqirish
- `📰 Yangiliklar` – oxirgi yangiliklarni ko‘rish
- `📞 Aloqa` – admin bilan bog‘lanish
- `👑 Admin Panel` – adminlar uchun maxsus panel

---

## **4️⃣ Admin panel qo‘llanmasi**
- URL: `http://<server-ip>:8000`  
- Endpointlar:
    - `/users` – foydalanuvchilar ro‘yxati
    - `/promote/{user_id}` – foydalanuvchini admin qilish
    - `/contacts` – aloqa xabarlari
    - `/news` – yangilik qo‘shish va ko‘rish
    - `/orders` – buyurtmalar ro‘yxati

---

## **5️⃣ Ishga tushirish**
1. `.env` faylini yaratish va sozlash
2. Docker Compose orqali xizmatlarni ishga tushirish
3. Botni Telegramda tekshirish
4. Admin panelni brauzerda ochish va foydalanuvchi monitoringi

---

## **6️⃣ Texnologiyalar**
- Python 3.11
- Aiogram 3 (Telegram bot)
- FastAPI (Admin panel)
- PostgreSQL (Ma'lumotlar bazasi)
- Redis (State va caching)
- Docker & Docker Compose

---

## **7️⃣ Qo‘shimcha**
- Yangi admin qo‘shish: `Admin Panel -> ➕ Yangi Admin qo‘shish`
- Aloqa xabarlari to‘g‘ridan-to‘g‘ri admin Telegramiga yuboriladi
- Masofa va narx hisoblash avtomatik amalga oshiriladi

---

© TAXSICHI ELITE BOT | Developed by Your Name
