# NexTech Academy — Sayt (MVP)

Bakıdakı NexTech Academy kurslarının ictimai (public) tanıtım saytı. Sadə statik
HTML/CSS/JS — heç bir backend və ya build alətinə ehtiyac yoxdur, Docker vasitəsilə
lokal olaraq nginx üzərində göstərilir.

## Səhifələr

- `index.html` — Ana səhifə
- `haqqimizda.html` — Haqqımızda
- `tedrislerimiz.html` — Tədrislərimiz (Helpdesk + Sysadmin)
- `muellimlerimiz.html` — Müəllimlərimiz (hazırda placeholder kartlar)
- `elaqe.html` — Əlaqə / Müraciət et forması

## Lokal işə salmaq (Docker)

Docker Desktop (və ya Docker Engine) kompüterinizdə quraşdırılmış olmalıdır.

```bash
cd nextech-site
docker compose up
```

Sonra brauzerdə açın: **http://localhost:8080**

Faylda dəyişiklik etdikdə səhifəni sadəcə yeniləyin (refresh) — `docker-compose.yml`
qovluğu canlı bağladığı üçün konteyneri yenidən qurmağa ehtiyac yoxdur.

Dayandırmaq üçün: `Ctrl+C`, sonra `docker compose down`.

### Docker olmadan sürətli baxış (alternativ)

Docker quraşdırmaq istəmirsinizsə, Python ilə də yoxlaya bilərsiniz:

```bash
cd nextech-site
python3 -m http.server 8080
```

və brauzerdə `http://localhost:8080` açın.

## Müraciət formasını aktiv etmək

`elaqe.html` faylındakı forma hazırda **Formspree**-ə (pulsuz forma-email servisi)
göndərmək üçün hazırlanıb, amma işə düşməsi üçün 2 addım lazımdır:

1. https://formspree.io ünvanında pulsuz hesab yaradın, yeni forma yaradın.
2. Formspree-nin verdiyi form ID-ni `elaqe.html` faylında tapıb (axtarın:
   `YOUR_FORM_ID`) öz ID-nizlə əvəz edin.

Bundan sonra hər müraciət birbaşa qeydiyyat zamanı göstərdiyiniz e-poçta gələcək.

## WhatsApp düyməsini aktiv etmək

`elaqe.html` faylında `994000000000` yer tutucusunu real WhatsApp nömrənizlə
əvəz edin (ölkə kodu ilə, `+` və boşluqsuz — məsələn `994501234567`).

## Sonrakı addımlar (MVP-dən sonra)

- Müəllim məlumatları hazır olanda `muellimlerimiz.html`-də placeholder kartları
  real ad/şəkil/bio ilə əvəz edin.
- Real ünvan və e-poçt `elaqe.html`-də yeniləyin.
- Sayt hazır olanda domen alıb istənilən statik hostinq (Netlify, Vercel,
  Cloudflare Pages) və ya öz serverinizdə (bu eyni Docker image ilə) yayımlaya
  bilərsiniz — kod dəyişmədən, faylları köçürmək kifayətdir.
