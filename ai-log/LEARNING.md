# Bilim bo'shliqlari jurnali (Learning log)

> AI siz so'ramagan texnik qaror qilganda yoki siz bilmagan narsa chiqqanda shu yerga yozadi.
> Bu fayl portfoliongizning eng qimmatli qismi: u nimani **o'rganganingizni** ko'rsatadi.
> `savol` buyrug'i bilan `needs review` mavzulari bo'yicha o'zingizni tekshiring.

<!-- Format:
## YYYY-MM-DD — <Mavzu> (masalan: SQLite va PostgreSQL)
- **Faza / stage:**
- **Qaror / vaziyat:** nima bo'ldi
- **Nega:** oddiy tilda tushuntirish
- **Muqobil:** nima tanlanmadi va qachon u yaxshiroq bo'lardi
- **Tekshiruv savoli:** ...
- **Holat:** needs review | understood
-->

## 2026-12-15 — MoSCoW: hammasini qilish o'rniga ustuvorlik berish
- **Faza / stage:** Faza 1
- **Qaror / vaziyat:** Siz "hammasini qilamiz" dedingiz, lekin keyin "vaqt qolsa qolganlarini" dedingiz. Men funksiyalarni Must / Should / Could ga ajratdim (PRD 5-bo'lim).
- **Nega:** Muddat 1–2 hafta. Hammasini bir vaqtda boshlasangiz, hech biri tugamaydi. Must tugaganda ham ishlaydigan mahsulot bo'ladi.
- **Muqobil:** Hamma modulni parallel boshlash. Katta jamoa va ko'p vaqt bo'lsa mumkin.
- **Tekshiruv savoli:** Nega Telegram Mini App ni botdan oldin qo'ydik? (Maslahat: Mini App nima va u saytga qanday bog'liq?)
- **Holat:** needs review

## 2026-12-15 — Telegram Mini App va bot farqi
- **Faza / stage:** Faza 1
- **Qaror / vaziyat:** Mini App ni Should, botni Could qildim.
- **Nega:** Mini App Telegram ichida ochiladigan oddiy veb-sahifa. Sayt tayyor bo'lsa, unga asosan Telegram bergan ma'lumotni serverda tekshirish (initData) qo'shiladi. Bot esa alohida buyruqlar va javoblar mantiqini talab qiladi.
- **Muqobil:** Faqat bot. Foydalanuvchi veb-sahifa ochmasdan, matnli javob olishini xohlasa yaxshiroq.
- **Tekshiruv savoli:** Mini App dan kelgan foydalanuvchi ma'lumotiga nega brauzer tomonida ishonib bo'lmaydi?
- **Holat:** needs review
