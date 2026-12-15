# 01 — Birinchi suhbat (2026-12-15)

Manba: 3 ta ovozli xabar + TZ (`projects/mall-portal/inputs/`) va dasturchining 5 ta savolga javobi.

## Buyurtmachi nima istaydi (qisqa)
Savdo markazi uchun zamonaviy, premium, minimalistik sayt: do'konlarni qavatlar xaritasida topish,
kategoriya va qidiruv, do'kon kartochkasi (telefon, Telegram), aksiyalar, haqiqiy fotolar/dron video,
barcha qurilmalarda ishlash. Do'konlar ma'lumotini o'zi yangilashi (Telegram bot / kabinet). Kelajakda marketplace.

## Dasturchi javoblari
| # | Savol | Javob |
|---|---|---|
| 1 | Foydalanuvchilar | Do'kon egasi (ijarachi) ham, mijoz (tashrif buyuruvchi xaridor) ham uchun qulaylik. (Dasturchi birinchi variantni tuzatdi.) |
| 2 | Maqsad | Asosiy sabab: markazning zamonaviy onlayn imidji. Trafik o'sishi va do'konlar bilan bog'lanish ko'payishi keyinroq, hozir bizga bog'liq emas |
| 3 | Funksiyalar | Hammasi doirada (buyurtmachi talablarida hammasi bor). PRD ga moslangan |
| 4 | Cheklov / ustuvorlik | PRD dagi MoSCoW bo'yicha: avval Must (sayt, xarita, katalog, aksiyalar, admin panel), keyin Should (Mini App, 2 til, rollar), vaqt qolsa Could (bot, ijarachi kabineti, analitika, CSV). Dasturchining asl javobi `ai-log/raw/` da, uni PRD ga moslab o'zgartirdik |
| 5 | Dizayn | Tashkent City Mall dizayni referens; 3 ta variant; premium, toza, minimalistik |

## Qarorlar
- Ustuvorlik MoSCoW bo'yicha: **Must** sayt + xarita + katalog + aksiyalar + admin panel; **Should** Telegram Mini App; **Could** bot, ijarachi kabineti, analitika, CSV import. (**ASSUMPTION**: 3 va 4 javoblar o'rtasidagi ziddiyatni shunday hal qildim.)
- Marketplace, to'lov, buyurtma bu versiyada yo'q (TZ ham MVP ga kiritmaslikni aytadi).
- Demo markaz: o'ylab topilgan nom, soxta ma'lumot.
- Dizayn variantlari Faza 3 dan oldin so'raldi: dasturchi override, `decisions.md` da yozilgan.

## G'oyalar
- Mini App = saytning mobil sahifasi Telegram ichida ochilishi. Sayt qurilsa, Mini App uchun asosan Telegram initData tekshiruvi va kirish nuqtasi qo'shiladi, shuning uchun u botdan arzonroq.
- Pilot: 1 qavat va 10–15 do'kon bilan boshlash (TZ ham tavsiya qiladi).

## Noaniq joylar (ovozli xabarlarda)
- 1-xabar "tanlab," so'zida uzilgan.
- "to'lov moslashgan" ehtimol "qurilmaga moslashgan" bo'lgan (**ASSUMPTION**).
- Ijarachi narx/mahsulotni yangilashi: MVP da qanchalik chuqur, noma'lum.

## Ochiq savollar
`../OPEN_QUESTIONS.md` ga ko'chirildi.
