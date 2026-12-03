[English](SECURITY.md) | [O'zbekcha](SECURITY-UZ.md) | [Русский](SECURITY-RU.md)

# Xavfsizlik siyosati

`payuzs` kutubxonalari to'lov oqimlari, webhook imzosini tekshirish va Banking-as-a-Service (BaaS) integratsiyalari bilan ishlagani uchun xavfsizlik masalalariga mas'uliyat bilan yondashish zarur.

## Zaiflik haqida xabar berish

**Iltimos, xavfsizlik zaifliklari haqida ommaviy GitHub issue, muhokama (Discussion) yoki pull request'lar orqali xabar bermang.**

Buning o'rniga, ularni tegishli repozitoriyda GitHub'ning **Private Vulnerability Reporting** ("Security" bo'limi -> "Advisories" -> "Report a vulnerability") funksiyasi orqali yopiq tarzda yuboring yoki to'g'ridan-to'g'ri maintainer'ga [nozimurolov1@gmail.com](mailto:nozimurolov1@gmail.com) manziliga yozing.

Xabar yuborayotganda iloji boricha quyidagilarni kiriting:

- Ta'sirlangan paket/repozitoriy va versiya
- Zaiflik tavsifi (masalan, imzo tekshiruvini chetlab o'tish, timing leak, injection, noto'g'ri validatsiya)
- Qayta tiklash bosqichlari yoki soxta/sandbox qiymatlar bilan minimal proof-of-concept (hech qachon haqiqiy merchant maxfiy kalitlarini qo'shmang)

## Maxfiy ma'lumotlar gigiyenasi

- Issue, PR yoki test fixture'larida hech qachon haqiqiy `secretKey`, `merchantId`, `serviceId`, API tokenlari yoki sertifikatlarni commit qilmang.
- Barcha misollar va testlarda aniq soxta (placeholder) qiymatlardan foydalanilishi shart.
