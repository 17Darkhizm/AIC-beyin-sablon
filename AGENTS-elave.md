## Bu beyin qovluğuna aid qaydalar (yerli)

- Dil: hər cavab və hər qeyd Azərbaycan dilindədir (təmiz, türkcə kalkasız; "Sİ" yox, "Aİ"). Yuxarıdakı blok türkcədir, amma yazı dili budur.
- İstifadəçi: <ad>, <nə ilə məşğuldur>.
- Beyin qovluğunun öz quruluşu var və o qalır: `00 Gələnlər`, `01 Layihələr`, `02 Fikirlər`, `03 Bilik`, `04 Mənbələr`, `Gündəlik`, `Şablonlar`; ana səhifə `İkinci beyin.md`. Yeni qeyd uyğun qovluğa yazılır və ana səhifəyə link əlavə olunur.
- Bu beyin qovluğu git reposuna commit edilmir. Ortaq qaydalar `AIC-beyin-sablon` reposundadır: github.com/17Darkhizm/AIC-beyin-sablon.

## Bütün işlər buradan başlayır

Hər sessiya bu qovluqda açılır ki, beyin (receipt, Last-Session, Threads, Kurallar) hər işi yadda saxlasın. İş isə layihənin öz qovluğunda görülür: faylları mütləq yolla oxu/yaz, build, git, render, deploy əmrlərini həmin qovluqda işlət. Layihə qovluğunda nə varsa (`AGENTS.md`, `CONTEXT.md`), işə başlamazdan əvvəl onu oxu.

| İş | Qovluq | Əvvəlcə oxu |
|---|---|---|
| <layihə> | `<qovluq>` | `<oxunacaq fayl>` |

Yeni layihə yaranırsa: qovluğunu bu cədvələ, qeydini `01 Layihələr/`-ə əlavə et və ana səhifəyə link qoy.
Layihə qovluqlarındakı faylları beyin qovluğuna kopyalama; burada yalnız qərar, vəziyyət və mənbə qeydləri qalır.

## İş qaydaları

- Bir neçə model işləyəndə hər birinə eyni brif verilir, biri variantları birləşdirir, başqası yekun dil və məntiqi yoxlayır. Ətraflı: `03 Bilik/Agentlərlə iş axını.md`.
- Mətn istifadəçiyə göstərilməzdən əvvəl dil və məntiq baxımından yoxlanır.
- İstifadəçi «bundan sonra həmişə…» deyəndə bunu qayda kimi yaz, «bunu yadda saxla» deyəndə uyğun qeydə yaz.
- Mesaj göndərmək, post paylaşmaq, `main`-ə push və silmə əməliyyatlarından əvvəl istifadəçidən razılıq alınır. Parol və açarlar qeydlərə yazılmır.
