# SERVIO — Telegram Direct 1.5.0

SERVIO — admin panelsiz, 90 ta xizmatli onlayn xizmatlar katalogi. Saytning asosiy ko‘rinishi, xizmat kartalari, rasmlari, qidiruv va kategoriyalar saqlangan. Buyurtmalar bevosita Telegram botga yuboriladi.

## Interfeys

- Kompyuter va planshetda navigatsiya yuqorida qoladi.
- Telefonda o‘sha besh bo‘limli shisha kapsula pastki navigatsiyaga o‘tadi; hamburger tugmasi yo‘q.
- Xizmat kartasidagi **Buyurtma berish** tugmasi mos xizmatning dinamik formasini ochadi.
- Buyurtma Telegram'ga muvaffaqiyatli yuborilgach, dialog ichida yashil tasdiq belgisi va buyurtma raqami ko‘rinadi.
- Xatolik yuz bersa, forma yopilmaydi va sabab ko‘rsatiladi.

## ZIP'ni GitHub'ga joylash

ZIP'ni oching va ichidagi fayllarni GitHub repository'ning eng yuqori (root) qismiga joylang. `index.html`, `style.css`, `app.js`, `services.js`, `package.json`, `vercel.json` va `api/` papkasi bir xil root ichida bo‘lishi shart.

```text
index.html
style.css
app.js
services.js
package.json
vercel.json
api/
  orders.js
  health.js
public/
  servio-logo.webp
  favicon.png
  images/
scripts/
  smoke-test.mjs
```

ZIP ichida admin panel yo‘q. Eski `admin.html`, `admin.js`, `admin.css`, admin API fayllarini qo‘shish shart emas.

## Vercel sozlamalari

Vercel → Project → Settings → Environment Variables bo‘limida quyidagi ikkita o‘zgaruvchini kiriting:

| Name | Value |
|---|---|
| `TELEGRAM_BOT_TOKEN` | @BotFather bergan bot tokeni |
| `TELEGRAM_CHAT_ID` | Buyurtmalar keladigan shaxsiy yoki guruh Chat ID |

Qiymatlarni Production (hamda Preview deploy ishlatsangiz Preview) uchun belgilang. Tokenni HTML, JS, GitHub yoki `.env.example` ichiga yozmang. `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`, `SESSION_SECRET` va webhook secret talab qilinmaydi.

### Telegram botni tayyorlash

1. @BotFather orqali bot yarating va token oling.
2. O‘z Telegram akkauntingizdan botga `/start` yuboring. Bot foydalanuvchi birinchi bo‘lib yozmaguncha shaxsiy xabar jo‘nata olmaydi.
3. Shaxsiy yoki guruh Chat ID'ni oling. Guruh uchun botni guruhga qo‘shib, guruh Chat ID'sini kiriting.
4. Ikkala qiymatni Vercel Environment Variables'ga qo‘shing va Redeploy qiling.

## Vercel deploy

- Framework Preset: **Other**.
- Root Directory: repository root (`./`).
- Build Command: `npm run build`.
- Output Directory: bo‘sh/default.
- Install Command: `npm install`.

`api/orders.js` — buyurtmani tekshiradi va Telegram `sendMessage` API'ga yuboradi. `api/health.js` — tokenni `getMe` orqali tekshiradi; token yoki Chat ID qiymatlarini qaytarmaydi.

Deploy tugagach quyidagi manzilni oching:

`https://SIZNING-DOMENINGIZ.vercel.app/api/health`

`ok: true` va bot username ko‘rinsa token to‘g‘ri. `chatIdConfigured: true` bo‘lsa Chat ID kiritilgan. Keyin istalgan xizmatdan sinov buyurtmasi yuboring.

## 90 ta xizmat va test

`services.js` tarkibida 9 kategoriya va har birida 10 tadan — jami 90 ta xizmat bor. Har bir xizmatda rasm, tavsif va alohida buyurtma maydonlari mavjud.

Mahalliy tekshiruv:

```bash
npm install
npm test
```

Testlar 90 ta xizmat, 90 ta buyurtma maydoni to‘plami, Telegram xabar tarkibi, uzun xabarlarni bo‘lish, noto‘g‘ri ma’lumotni rad etish va health endpoint'ni soxta Telegram javobi bilan tekshiradi. Bu haqiqiy botga xabar yubormaydi; haqiqiy tekshiruv Vercel deploy'dan keyin qilinadi.

## Telegram xabarida yuboriladigan ma’lumotlar

- Buyurtma raqami va Toshkent vaqti
- Mijoz ismi va telefon raqami
- Xizmat nomi, xizmat ID va kategoriya
- Budjet va bog‘lanish usuli
- Tanlangan xizmat formasiga yozilgan barcha javoblar

Uzun tafsilotlar Telegram xabar limitiga mos bo‘laklarga ajratiladi.
