## Bu beyin qovluğuna aid qaydalar (yerli)

- Dil: hər cavab və hər qeyd Azərbaycan dilindədir (təmiz, türkcə kalkasız; "Sİ" yox, "Aİ"). Yuxarıdakı blok türkcədir, amma yazı dili budur.
- İstifadəçi: <ad>, <nə ilə məşğuldur>.
- Beyin qovluğunun öz quruluşu var və o qalır: `00 Gələnlər`, `01 Layihələr`, `02 Fikirlər`, `03 Bilik`, `04 Mənbələr`, `Gündəlik`, `Şablonlar`; ana səhifə `İkinci beyin.md`. Yeni qeyd uyğun qovluğa yazılır və ana səhifəyə link əlavə olunur.
- Bu beyin qovluğu git reposuna commit edilmir. Ortaq qaydalar `AIC-beyin-sablon` reposundadır.

## Bütün işlər buradan başlayır

Hər sessiya bu qovluqda açılır ki, beyin (receipt, Last-Session, Threads, Kurallar) hər işi yadda saxlasın. İş isə layihənin öz qovluğunda görülür: faylları mütləq yolla oxu/yaz, build, git, render, deploy əmrlərini həmin qovluqda işlət. Layihə qovluğunda nə varsa (`AGENTS.md`, `CONTEXT.md`), işə başlamazdan əvvəl onu oxu.

| İş | Qovluq | Əvvəlcə oxu |
|---|---|---|
| <layihə> | `<qovluq>` | `<oxunacaq fayl>` |

Yeni layihə yaranırsa: qovluğunu bu cədvələ, qeydini `01 Layihələr/`-ə əlavə et və ana səhifəyə link qoy.
Layihə qovluqlarındakı faylları beyin qovluğuna kopyalama; burada yalnız qərar, vəziyyət və mənbə qeydləri qalır.

## İş qaydaları

- Çox agentli hər işdə (araşdırma, ssenari, rəy, yoxlama) Grok və Codex-in yanında Gemini Neon da işləyir. Variantları birləşdirən münsif və yekun dil-məntiq yoxlayıcısı Gemini Neon-dur. Ətraflı: `03 Bilik/Agentlərlə iş axını.md`.
- Videonu izləmək və təhlil etmək Gemini ilə olur (video faylı verilir). ffmpeg yalnız kəsmə, kodlama və render üçündür.
- Mətn istifadəçiyə göstərilməzdən əvvəl ayrıca agent onu dil və məntiq baxımından yoxlayır.
- Mesaj göndərmək, post paylaşmaq, `main`-ə push və silmə əməliyyatlarından əvvəl istifadəçidən razılıq alınır. Parol və açarlar qeydlərə yazılmır.
