# AIC ikinci beyin şablonu

Bu repo AIC komandasının «ikinci beyin» iş düzənidir: qovluq quruluşu, qeyd şablonları və agentlərlə işləmə qaydaları. İçində heç kimin şəxsi qeydi yoxdur. Hər kəs öz beyin qovluğunu özü doldurur.

Beyin aləti (AvenoxBeyin) bu repoda deyil. Onu rəsmi mənbədən quraşdır: [github.com/avenoxai/avenoxbeyin](https://github.com/avenoxai/avenoxbeyin), MIT lisenziyası.

## Quraşdırma

1. **Beyin qovluğu (vault) üçün boş qovluq seç**, məsələn `C:\Users\<sən>\Desktop\Beynim`. Bu qovluq başqa bir git reposunun içində olmasın.
2. **Beyini quraşdır.** Claude Code-u həmin qovluqda aç və bunu yapışdır:

   ```text
   https://avenox.io/beyin.md adresini oku. Bu klasöre ikinci beynimi kur.
   Gerekli indirme ve kurulum adımlarını sen yap. Sonunda örnek bir bilgiyi
   kaydedip yeni oturumda geri okuyarak birlikte doğrulayalım.
   ```

   Və ya terminaldan: [SETUP-V3](https://github.com/avenoxai/avenoxbeyin/blob/main/SETUP-V3.md).
3. **Bu repodan beyin qovluğuna kopyala:** `00 Gələnlər`–`04 Mənbələr`, `Gündəlik`, `Şablonlar` qovluqlarını və `İkinci beyin.md` faylını.
4. **`AGENTS-elave.md`-nin mətnini** beyin qovluğundakı `AGENTS.md`-nin sonuna əlavə et. Sonra `<...>` işarəli bütün sahələri öz məlumatınla doldur.
5. **Claude Code-u beyin qovluğunda yenidən aç.** İlk söhbətdə özünü təqdim et: adın, nə ilə məşğul olursan, hansı layihələrin var. Beyin bunu öz `Core.md` faylına yazacaq.

## Nə harada

| Qovluq | Nə üçün |
|---|---|
| `00 Gələnlər` | hələ yerini tapmamış işlər və fikirlər |
| `01 Layihələr` | hər layihə üçün bir qeyd (şablon: `Şablonlar/Layihə.md`) |
| `02 Fikirlər` | işlənməmiş ideyalar |
| `03 Bilik` | təkrar lazım olan qaydalar: dil, fakt yoxlama, agentlərlə iş |
| `04 Mənbələr` | yoxlanmış mənbələr və sitatlar |
| `Gündəlik` | gündəlik qeydlər (Obsidian «Daily note») |
| `Şablonlar` | yeni qeyd şablonları |

Beyinin öz faylları (`🔮 850-Companion`, `receipts`, `daily`, `knowledge`, `.claude` və s.) şəxsidir və maşına bağlıdır. Onları bu repoya və ya başqasının beyin qovluğuna köçürmə.

## Ortaq qaydalar

- Hər qeyd və cavab təmiz Azərbaycan dilindədir, türkcə kalka olmur. Qısaltma «Sİ» yox, «Aİ»dir: [03 Bilik/Azərbaycan dili qaydaları.md](03%20Bilik/Azərbaycan%20dili%20qaydaları.md).
- Rəqəm, tarix, sitat yalnız ilkin mənbədən gəlir: [03 Bilik/Fakt yoxlama qaydaları.md](03%20Bilik/Fakt%20yoxlama%20qaydaları.md).
- Çox agentli işlərdə Grok, Codex və Gemini Neon birlikdə işləyir. Münsif və yekun dil yoxlayıcısı Neon-dur: [03 Bilik/Agentlərlə iş axını.md](03%20Bilik/Agentlərlə%20iş%20axını.md).

Bu repoya yalnız hamıya aid olan qaydalar və şablonlar düşür. Qayda dəyişəndə PR aç.
