# Sedap: restoran uchun buyurtma tizimi

YB-3146 guruhining o'quv loyihasi. Mijoz saytdan taom buyurtma qiladi, restoran xodimlari uni admin panelda qabul qiladi, tayyorlaydi va yetkazadi.

Admin panel dizayni: [Sedap maketi](https://themeforest.net/item/sedap-modern-restaurant-admin-dashboard-xd-template/31129012). Mijoz sayti maketda yo'q, uni o'zimiz chizamiz.

> Bu loyiha arxitekturasi. Kodni guruh o'zi yozadi.

## Uch qism

| Repozitoriy | Nima | Kim ishlatadi | Stek | Port |
|---|---|---|---|---|
| [sedap-backend](https://github.com/3146sedap/sedap-backend) | API, baza, rollar | ikkala sayt | Node.js, Express, Prisma, SQLite | 4000 |
| [sedap-admin](https://github.com/3146sedap/sedap-admin) | Boshqaruv paneli | xodimlar | React, Vite, Tailwind | 5173 |
| [sedap-client](https://github.com/3146sedap/sedap-client) | Buyurtma sayti | mijozlar | React, Vite, Tailwind | 5174 |

```mermaid
flowchart LR
  M[Mijoz] --> C[sedap-client]
  X[Xodim] --> A[sedap-admin]
  C -->|JSON, token| B[sedap-backend]
  A -->|JSON, token| B
  B --> D[(Baza)]
```

Saytlar bazaga to'g'ridan-to'g'ri ulanmaydi va bir-birini bilmaydi. Hammasi backend orqali.

## Buyurtma yo'li

```mermaid
stateDiagram-v2
  [*] --> NEW: mijoz buyurtma berdi
  NEW --> ACCEPTED: operator
  ACCEPTED --> COOKING: oshpaz
  COOKING --> ON_DELIVERY: kuryer
  ON_DELIVERY --> DELIVERED: kuryer
  NEW --> CANCELED: mijoz yoki operator
  ACCEPTED --> CANCELED: operator
  COOKING --> CANCELED: operator
  ON_DELIVERY --> CANCELED: operator
  DELIVERED --> [*]
  CANCELED --> [*]
```

Egasi va menejer ham bu o'tishlarning hammasini qila oladi.

## Rollar

Har bir foydalanuvchida bitta rol bor. Rol bu ruxsatlar to'plami.

| Rol | Nima qila oladi |
|---|---|
| **owner** (egasi) | Hammasi, shu jumladan rollarni boshqarish |
| **manager** (menejer) | Rollarni boshqarishdan tashqari hammasi |
| **operator** | Buyurtmani qabul va bekor qilish, mijozlar, sharhlar, chat |
| **chef** (oshpaz) | Buyurtmani tayyorlash, menyuni o'zgartirish |
| **courier** (kuryer) | Buyurtmani yetkazish |
| **customer** (mijoz) | Faqat mijoz sayti va o'z buyurtmalari |

**Yangi rol qo'shish uchun kod yozilmaydi.** Egasi admin paneldagi "Rollar" sahifasida nom beradi va ruxsatlarni belgilaydi, masalan "Ofitsiant". Shuning uchun kodda rol nomi emas, ruxsat tekshiriladi:

```js
if (user.role === 'manager')      // noto'g'ri: yangi rol qo'shilsa ishlamaydi
if (can(user, 'orders.accept'))   // to'g'ri
```

Ruxsatlarning to'liq ro'yxati [sedap-backend](https://github.com/3146sedap/sedap-backend) da.

## Ish tartibi

1. **Asos.** Backend: baza, kirish, rollar, taomlar. Admin: karkas, kirish, yon menyu. Client: karkas, bosh sahifa.
2. **Buyurtma.** Client: menyu, savat, rasmiylashtirish. Backend: buyurtmalar. Admin: buyurtmalar ro'yxati va tafsiloti.
3. **Boshqaruv.** Taomlar, mijozlar, sharhlar, xodimlar va rollar.
4. **Qolgani.** Statistika, hamyon, kalendar, chat.

Har bosqich oxirida uchala qism birga ishlashi kerak.

## Git qoidalari

- `main` ga to'g'ridan-to'g'ri push qilinmaydi. Har bir vazifa alohida branchda: `sarvar/orders`, `madina/calendar`.
- Tayyor bo'lsa Pull Request ochiladi, ustoz ko'rib merge qiladi.
- `.env`, parol va tokenlar GitHub'ga yuklanmaydi. Repozitoriylar hammaga ochiq.
- API shakli o'zgarsa, avval `sedap-backend` README o'zgaradi, keyin kod.
