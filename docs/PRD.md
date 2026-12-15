# PRD — Product Requirements Document

> Faza 1 da birinchi versiya (nima va nega), Faza 3 da batafsil versiya.
> Stakeholder hal qilishi kerak bo'lgan savollar → `OPEN_QUESTIONS.md`. Taxminlar **ASSUMPTION** deb belgilanadi.

- **Versiya:** 0.1 · **Sana:** 2026-12-15 · **Holat:** draft

## 1. Muammo
Katta savdo markazida mehmon kerakli do'konni (masalan, bolalar kiyimi, kosmetika) qayerdan topishni bilmaydi:
qavatlar ko'p, do'konlar ko'p. Aksiyalar haqida xabar tarqoq. Markazning onlayn ko'rinishi zamonaviy emas.
Do'kon egalarida o'z ma'lumotini (aloqa, aksiya) yangilashning qulay yo'li yo'q. Hozir qanday hal qilinayotgani noma'lum
(**ASSUMPTION**: rasmiy sayt yo'q yoki eskirgan).

## 2. Maqsad va muvaffaqiyat mezonlari
- **Asosiy maqsad (buyurtmachi):** markazga mos zamonaviy, premium, minimalistik onlayn vitrina.
- Keyingi bosqich maqsadlari (hozir ustuvor emas): kelgan odamlar ko'payishi va do'konlar bilan bog'lanish ko'payishi.
- O'lchanadigan mezonlar (TZ dan): kerakli do'kon 2–3 bosishda topiladi; mobil Lighthouse Performance ≥ 80; 360 px dan ishlaydi; xarita to'g'ri do'konni ko'rsatadi; muddati o'tgan aksiya ko'rinmaydi.

## 3. Foydalanuvchilar (personas)
| Rol | Kim | Asosiy ehtiyoj |
|---|---|---|
| Mijoz (tashrif buyuruvchi) | Markazga kelgan yoki kelmoqchi odam, asosan telefondan | Do'konni tez topish, qayerdaligini xaritada ko'rish, aksiya va ish vaqtini bilish |
| Do'kon egasi (ijarachi) | Do'kon egasi yoki menejeri | O'z kartochkasi, aloqa va aksiyalarini o'zi yangilash |
| Kontent-menejer / admin | Markaz marketing xodimi | Do'konlar, qavatlar, aksiyalarni boshqarish va ijarachi o'zgarishini tasdiqlash |
| Superadmin / analitik | Markaz rahbariyati | Rollar, o'zgarishlar jurnali, hisobotlar |

## 4. Asosiy foydalanish ssenariylari (user stories)
- Men mijoz sifatida "ayollar kiyimi" ni tanlab, do'konlar ro'yxatini ko'rmoqchiman, chunki qayerga borishni bilmayman.
- Men mijoz sifatida do'konni bossam, xaritada qavat va joyi qizil nuqta bilan ko'rinsin.
- Men mijoz sifatida do'konga qo'ng'iroq qilmoqchi yoki Telegramga o'tmoqchiman.
- Men mijoz sifatida hozirgi aksiya va chegirmalarni ko'rmoqchiman.
- Men mijoz sifatida Telegram ichida (Mini App) shu xaritani ochmoqchiman, saytga o'tmasdan.
- Men do'kon egasi sifatida kartochkam va aksiyamni o'zim yangilamoqchiman.
- Men admin sifatida ijarachi kiritganini tasdiqlab, keyin nashr qilmoqchiman.

## 5. Funksional talablar
Ustuvorlik (MoSCoW) PRD da belgilangan; dasturchining 3 va 4-javoblari shunga moslangan (2026-12-15): hamma modul loyiha doirasida, Must tayyor bo'lgach Should, vaqt qolsa Could.
Qurish tartibi: 1) sayt + xarita + katalog + aksiyalar, 2) admin panel, 3) Telegram Mini App, 4) Should, 5) Could.

| ID | Talab | Muhimlik |
|---|---|---|
| F1 | Bosh sahifa: banner, ish vaqti, manzil, aloqa, qidiruv, aksiyalar | Must |
| F2 | Do'konlar katalogi: nom, kategoriya, qavat bo'yicha qidiruv va filtr | Must |
| F3 | Qavatlar bo'yicha interaktiv SVG xarita, do'kon ajratib ko'rsatiladi, masshtab | Must |
| F4 | Do'kon kartochkasi: foto, tavsif, qavat, ish vaqti, telefon, Telegram | Must |
| F5 | Aksiyalar bo'limi, muddat tugagach avtomatik yashirinadi | Must |
| F6 | Admin panel: do'konlar, qavatlar, aksiyalar, kontent; o'zgarishlar jurnali | Must |
| F7 | Responsive (telefon, planshet, kompyuter), 360 px dan | Must |
| F8 | Ikki til: o'zbek va rus, tilni almashtirish | Should |
| F9 | Telegram Mini App (xarita va qidiruv Telegram ichida, serverda initData tekshiruvi) | Should |
| F10 | Telegram bot (qidiruv, aksiya, manzil, aloqa) | Could |
| F11 | Ijarachi kabineti, nashr admin tasdig'idan keyin | Could |
| F12 | Analitika (qidiruv, kartochka ko'rish, aloqa bosish) | Could |
| F13 | CSV/Excel import | Could |
| F14 | Rollar: superadmin, kontent-menejer, ijarachi, analitik; admin uchun 2FA | Should |

## 6. Nofunksional talablar
Mobil birinchi (mobile-first); Lighthouse mobil ≥ 80; SEO (serverda renderlash); HTTPS; rate limiting;
kiritilgan ma'lumotni tekshirish; 2 til (o'zbek lotin/kirill qidiruvi, rus); asosiy accessibility (klaviatura, kontrast);
reja bo'yicha uptime ≥ 99.5% (o'quv loyiha uchun **ASSUMPTION**: faqat maqsad, kafolat emas).

## 7. Doiradan tashqari (Out of scope)
Marketplace, onlayn buyurtma va to'lov (Click/Payme), yetkazib berish, loyalty, CRM/POS integratsiyasi,
QR-navigatsiya "Siz shu yerdasiz", real trafik hisoblagichi, mahsulot katalogi. Xaridordan ro'yxatdan o'tish talab qilinmaydi.

## 8. Ekranlar / sahifalar ro'yxati
- Bosh sahifa (banner/video, qidiruv, aksiyalar, ish vaqti va manzil)
- Do'konlar (ro'yxat + filtrlar)
- Xarita (qavat tanlash, do'kon ajratilishi)
- Do'kon kartochkasi
- Aksiyalar
- Biz haqimizda / aloqa
- Admin: kirish, do'konlar, qavatlar va xarita zonalari, aksiyalar, o'zgarishlar jurnali

## 9. Texnik yo'nalish (Faza 3 da to'ldiriladi)
Batafsil: `ARCHITECTURE.md`, `decisions.md`. TZ dagi Next.js + PostgreSQL buyurtmachi taklifi: research da tekshiriladi.

## 10. Xavf va taxminlar
- **ASSUMPTION:** demo markaz o'ylab topilgan nom bilan, 3 qavat va ~20 soxta do'kon.
- **ASSUMPTION:** "to'lov moslashgan" = "qurilmalarga moslashgan".
- **ASSUMPTION:** marketplace MVP da yo'q.
- Xavf: 1–2 hafta ichida hammasiga ulgurmaslik. Yechim: Must tayyor bo'lgach Should (Mini App birinchi), keyin Could.
- Dizayn: yo'nalish B (tungi, to'q fon + oltin urg'u). Kunduzgi rejim faqat buyurtmachi talab qilsa qo'shiladi.
- Xavf: real qavat rejalari yo'q, xarita soddalashtirilgan bo'ladi.
- Xavf: referens dizayn (Tashkent City Mall) nusxa bo'lib qolmasligi kerak; faqat uslub yo'nalishi olinadi.
- Qolgan savollar: `OPEN_QUESTIONS.md`.
