# Uy vazifa: 3 ta ochiq API

**Sana:** 2026-12-03  
**Maqsad:** Kalit talab qilmaydigan ochiq API’larni Postman orqali chaqirish va javobdan bitta maydonni olish.

Quyidagi barcha so‘rovlar Postman collection ichiga kiritilgan. Ularni `postman_collection.json` faylini Postman’ga import qilib ishga tushirish mumkin.

## Hisobot

| № | URL | Metod | Status kodi | Javobdan bitta maydon |
|---|---|---|---:|---|
| 1 | `https://jsonplaceholder.typicode.com/todos/1` | GET | 200 | `title`: `delectus aut autem` |
| 2 | `https://api.github.com/users/octocat` | GET | 200 | `login`: `octocat` |
| 3 | `https://api.open-meteo.com/v1/forecast?latitude=41.2995&longitude=69.2401&current=temperature_2m` | GET | 200 | `current.temperature_2m`: `4.3` °C |

## 1. JSONPlaceholder

- **URL:** `https://jsonplaceholder.typicode.com/todos/1`
- **Metod:** `GET`
- **Status kodi:** `200 OK`
- **Javobdan maydon:** `title`
- **Javob qiymati:** `delectus aut autem`

Javob namunasi:

```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```

## 2. GitHub API

- **URL:** `https://api.github.com/users/octocat`
- **Metod:** `GET`
- **Status kodi:** `200 OK`
- **Javobdan maydon:** `login`
- **Javob qiymati:** `octocat`

Javobdagi asosiy qism:

```json
{
  "login": "octocat",
  "id": 583231,
  "type": "User"
}
```

## 3. Open-Meteo

- **URL:** `https://api.open-meteo.com/v1/forecast?latitude=41.2995&longitude=69.2401&current=temperature_2m`
- **Metod:** `GET`
- **Status kodi:** `200 OK`
- **Javobdan maydon:** `current.temperature_2m`
- **Tekshiruv vaqtidagi qiymat:** `4.3` °C

Javob namunasi:

```json
{
  "latitude": 41.3,
  "longitude": 69.24,
  "current": {
    "temperature_2m": 4.3
  }
}
```

> Eslatma: Open-Meteo’dagi harorat vaqt va ob-havoga qarab o‘zgaradi. Shuning uchun keyinroq yuborilganda qiymat boshqacha chiqishi normal.

## Xulosa

Uchta API ham API key talab qilmaydi va so‘rovlar `200 OK` bilan ishladi. Postman collection ichidagi `Tests` skriptlari status kodini hamda kerakli javob maydonlarini avtomatik tekshiradi.
