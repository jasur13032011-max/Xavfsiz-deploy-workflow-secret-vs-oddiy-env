# Xavfsiz-deploy-workflow-secret-vs-oddiy-env
Repozitoriyangizdagi `deploy-backend.yml` va `deploy-frontend.yml` fayllarining matni hali yuborilmagani uchun ulardagi o‘zgaruvchilarni bevosita fayldan o‘qiy olmadim. Quyida deploy workflow'larida eng ko‘p uchraydigan **9 ta qiymat** bo‘yicha **Secret** va **oddiy `env`** taqsimoti, har biri uchun 1 gaplik asoslash hamda `GITHUB_TOKEN` haqida tushuntirish keltirilgan. Agar fayllaringizda boshqa o‘zgaruvchilar bo‘lsa, ularni yuborsangiz, jadvalni aniq o‘sha fayllarga moslab beraman.

### Secret vs Oddiy `env` jadvali (1 gaplik asoslash bilan)

| Secret sifatida saqlanishi kerak | Oddiy `env` sifatida yetarli |
| --- | --- |
| **`SSH_PRIVATE_KEY`** — Serverga kirish huquqini beruvchi shaxsiy kalit loglarda ham, repozitoriyada ham ochiq ko‘rinmasligi shart. | **`SSH_HOST`** — Server manzili yoki domeni odatda maxfiy kriptografik sir emas va deploy skriptida sozlama sifatida ishlatiladi. |
| **`SSH_PASSWORD`** — Parol oshkor bo‘lsa, ruxsatsiz shaxs masofaviy serverga ulanib, tizimni buzishi mumkin. | **`SSH_USER`** — Masofaviy tizimdagi foydalanuvchi nomi (masalan, `ubuntu` yoki `deploy`) kalit yoki parolsiz yetarli xavfsizlikni bermaydi. |
| **`DEPLOY_TOKEN` / `API_SECRET_KEY`** — Tashqi servis yoki registrga yozish/deploy huquqini beruvchi tokenlar sizib chiqsa, infratuzilma xavf ostida qoladi. | **`SERVICE_NAME`** — `systemd` yoki Docker servis nomi loyiha tuzilmasiga oid oddiy identifikator bo‘lib, oshkor bo‘lishi bevosita kirish huquqi bermaydi. |
| **`DATABASE_URL` (parolli)** — Ulanish satrida ma'lumotlar bazasi paroli bo‘lsa, ma'lumotlarga to‘g‘ridan-to‘g‘ri kirish ochilib qolishi mumkin. | **`REACT_APP_API_URL` / `VITE_API_URL`** — Frontend build jarayoniga qo‘shiladigan API manzili yakuniy brauzer kodida baribir ko‘rinadi, shuning uchun maxfiy sir emas. |
| — | **`NODE_OPTIONS` / `NODE_ENV`** — Xotira limitlari yoki muhit rejimini (`production`) ko‘rsatuvchi texnik sozlamalar maxfiy ma'lumot hisoblanmaydi. |

---

### Nima uchun `GITHUB_TOKEN` repozitoriya secret'lari ro‘yxatida ko‘rinmaydi?

`GITHUB_TOKEN` foydalanuvchi tomonidan **Settings -> Secrets and variables -> Actions** bo‘limida qo‘lda yaratiladigan repozitoriya secret'i emas — uni **GitHub Actions har bir workflow run boshlanishida avtomatik ravishda generatsiya qiladi**. Bu token faqat o‘sha bitta workflow ishlayotgan vaqtda va faqat shu repozitoriyaga nisbatan berilgan ruxsatlar (`permissions`) doirasida amal qiladi hamda run tugashi bilan bekor qilinadi. Shu sababli u statik secret'lar ro‘yxatida saqlanmaydi va ko‘rinmaydi.
