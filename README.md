# IT Center Merged Site

`it center (2).zip` dagi dizayn va `zip.zip` dagi Telegram/back-end logikasi birlashtirilgan tayyor loyiha.

## Ishga tushirish

Server `.env` yoki `local-secrets.js` dagi Telegram sozlamalarini o'qiydi.

PowerShell:

```powershell
node .\server.js
```

Agar `npm` PowerShell policy sabab ishlamasa, quyidagini ham ishlatish mumkin:

```powershell
npm.cmd start
```

Sayt manzili:

```text
http://localhost:3000
```

Tekshiruv endpointlari:

```text
http://localhost:3000/healthz
http://localhost:3000/api/leads
```

## Lead yuborish

`contact.html` sahifasidagi forma va kurslardan yuborilgan so'rovlar `/api/leads` orqali Telegram botga yuboriladi.

## Deploy

Loyiha `Node` service, `Docker`, yoki Vercel serverless endpoint bilan ishlashga tayyor.
# IT-center
# IT-center-Beshariq
