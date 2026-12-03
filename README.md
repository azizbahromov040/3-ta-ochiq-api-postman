# 3 ta ochiq API — uy vazifasi

Bu loyiha kalit talab qilmaydigan uchta ochiq API bilan ishlaydi. Postman collection ichida so‘rovlar va avtomatik testlar tayyor.

## Ishga tushirish

1. Postman’ni oching.
2. `postman_collection.json` faylini **Import** qiling.
3. Collection ichidan **Run collection** ni bosing yoki so‘rovlarni bittadan yuboring.
4. Har bir so‘rovda **Tests** bo‘limi status kodi `200` ekanini va javobdagi bitta maydon mavjudligini tekshiradi.
5. Hisobot uchun `hisobot.md` faylidagi jadvaldan foydalaning.

## Tanlangan API’lar

- JSONPlaceholder — `GET /todos/1`, javob maydoni: `title`
- GitHub REST API — `GET /users/octocat`, javob maydoni: `login`
- Open-Meteo — Toshkent ob-havosi, `GET /v1/forecast`, javob maydoni: `current.temperature_2m`

## Fayllar

- `postman_collection.json` — Postman’ga import qilinadigan collection
- `hisobot.md` — URL, metod, status kodi va javobdan bitta maydon bilan tayyor hisobot
