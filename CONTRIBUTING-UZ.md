[English](CONTRIBUTING.md) | [O'zbekcha](CONTRIBUTING-UZ.md) | [Русский](CONTRIBUTING-RU.md)

# payuzs loyihasiga hissa qo'shish

O'zbekistonning ochiq kodli to'lov va Banking-as-a-Service (BaaS) ekotizimini rivojlantirishda yordam berayotganingiz uchun rahmat!

## Hissa qo'shish yo'nalishlari

- **Yangi provayder integratsiyalari:** O'zbekistondagi to'lov tizimlari va bank/BaaS API'lari uchun adapterlar qo'shish (masalan, Payme, Uzum, Paynet, Humo/Uzcard, mahalliy bank API'lari).
- **Til va freymvork kutubxonalari:** SDK imkoniyatlarini kengaytirish yoki freymvork misollarini qo'shish (Express, Hono, Fastify, Next.js va boshqalar).
- **Yagona hujjatlar va tarjimalar:** Hujjatlarni **ingliz** (`README.md`), **o'zbek** (`README-UZ.md`) va **rus** (`README-RU.md`) tillarida aniq va dolzarb saqlash.
- **Xatoliklarni tuzatish va testlar:** Chekka holatlarni qayta ishlash, tiplar xavfsizligi va mock testlarni yaxshilash.

## Hujjat tillari qoidasi

`payuzs` tashkilotidagi barcha ommaviy repozitoriylarda hujjatlar uch tilda yuritiladi:

- **Ingliz tili (asosiy):** `README.md`
- **O'zbek tili:** `README-UZ.md`
- **Rus tili:** `README-RU.md`

Foydalanuvchilar uchun mo'ljallangan hujjatlarni o'zgartirganda yoki yangi paket/repozitoriy README qo'shganda iloji boricha uchala til faylini ham yangilang (yoki tarjima ko'rib chiqilishi kerakligini PR'da belgilang).

## Mahalliy ishlab chiqish (`payuzs/payuzs`)

### Talablar

- **Node.js** 22+
- **pnpm**
- **Vite+** (`vp` `pnpm install` orqali loyiha ichida o'rnatiladi)

### O'rnatish va tekshirish

```bash
git clone https://github.com/payuzs/payuzs.git
cd payuzs
pnpm install
pnpm run build
pnpm run check
pnpm run test
```

## To'lov va BaaS integratsiyalari qoidalari

1. **Rasmiy hujjatlar asosida tekshiring:** Hujjatlashtirilmagan endpoint, maydon, xato kodi yoki imzo formulasini taxmin qilmang. Hujjat va PR'larda rasmiy manba havolasi hamda tekshirilgan sanani ko'rsating.
2. **Haqiqiy maxfiy kalitlarni joylamang:** Kod, test yoki namunalarga haqiqiy merchant ID, maxfiy kalit, sertifikat yoki production tokenlarni qo'shmang.
3. **Mock testlardan foydalaning:** Barcha unit va contract testlar oflayn tarzda oldindan tayyorlangan mock javoblar bilan ishlashi kerak.
4. **Adapterlarni modulli saqlang:** Provayderga xos payload va imzo mantiqini umumiy `@payuzs/core` asosidan ajrating.

## Pull Request jarayoni

1. Repozitoriyni fork qiling va `main` dan yangi branch oching (masalan, `feat/payme-adapter`, `docs/uz-readme`, `fix/click-signature`).
2. Commit'larni ixcham va tushunarli saqlang.
3. PR ochishdan oldin `pnpm run build`, `pnpm run check` va `pnpm run test` muvaffaqiyatli o'tganiga ishonch hosil qiling.
4. `main` ga qarata Pull Request oching hamda o'zgarishlar mazmuni va bog'liq issue/rasmiy API havolalarini qo'shing.
