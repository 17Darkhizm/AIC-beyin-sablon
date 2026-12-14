# AIC ikinci beyin şablonu

Bu repo AIC icmasının paylaşdığı «ikinci beyin» iş düzənidir: qovluq quruluşu, qeyd şablonları və süni intellekt agentləri ilə işləmə qaydaları. Hamısı Azərbaycan dilindədir. İçində heç kimin şəxsi qeydi yoxdur: beyin qovluğunu hər kəs özü doldurur.

**Nə verir:** Claude Code kimi agentlər hər yeni söhbətdə səni unudur. Beyin qovluğu onlara yaddaş verir: sessiya başlayanda son işlər, yarımçıq məsələlər və sənin qaydaların agentə özü çatır, iş bitəndə agent nə etdiyini qeyd edir.

Beyin aləti (AvenoxBeyin) bu repoda deyil. Onu rəsmi mənbədən quraşdır: [github.com/avenoxai/avenoxbeyin](https://github.com/avenoxai/avenoxbeyin), MIT lisenziyası.

## Quraşdırma

1. **Beyin qovluğu (vault) üçün boş qovluq seç**, məsələn `C:\Users\<sən>\Desktop\Beynim`. Bu qovluq başqa bir git reposunun içində olmasın.
2. **Beyini quraşdır.** Claude Code-u həmin qovluqda aç və bunu yapışdır:

   ```text
   https://avenox.io/beyin.md ünvanını oxu və bu qovluqda ikinci beynimi qur.
   Lazım olan yükləmə və quraşdırma addımlarını özün et. Sonda bir nümunə
   məlumatı yadda saxla, yeni sessiyada onu geri oxu və birlikdə yoxlayaq.
   Mənimlə Azərbaycan dilində danış.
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

## Beyinlə necə danışım

Agentə adi Azərbaycan dilində yaz. Bu cümlələr işləyir:

| Nə istəyirsən | Belə yaz |
|---|---|
| Sessiyanı başlatmaq | «Söhbəti ikinci beyində başlat» |
| Harada qaldığını bilmək | «Dünən harada qalmışdıq?» · «Bu gün nə etdik?» |
| Bir şeyi yadda saxlatmaq | «Bunu yadda saxla: …» · «Bunu qeyd et» |
| Qeydlərdə axtarmaq | «Beyində axtar: …» · «… haqqında nə yazmışdıq?» |
| Qayda qoymaq | «Bundan sonra həmişə …» · «Bir daha … etmə» |
| Layihə açmaq | «Yeni layihə aç: …, qovluğu …» |
| Tapşırıq əlavə etmək | «Tapşırıq əlavə et: …» |
| İşi bağlamaq | «Bu işi beyinə yaz» |
| Beyinin işlədiyini yoxlamaq | «Beyin işləyirmi? Yoxla» |
| Yeniləmək | «Beyini yenilə» |

**Qeyd:** AvenoxBeyin türk müəllifin alətidir, ona görə öz daxili faylları (`Kurallar.md`, `Last-Session.md`, `Threads.md`) və təlimatları türkcədir. Bu adlara toxunma. `AGENTS-elave.md` agentə bütün cavabları və qeydləri Azərbaycan dilində yazmağı tapşırır.

## Ortaq qaydalar

- Hər qeyd və cavab təmiz Azərbaycan dilindədir, türkcə kalka olmur. Qısaltma «Sİ» yox, «Aİ»dir: [03 Bilik/Azərbaycan dili qaydaları.md](03%20Bilik/Azərbaycan%20dili%20qaydaları.md).
- Rəqəm, tarix, sitat yalnız ilkin mənbədən gəlir: [03 Bilik/Fakt yoxlama qaydaları.md](03%20Bilik/Fakt%20yoxlama%20qaydaları.md).
- Bir neçə süni intellekt modeli varsa, eyni brifi hamısına ver, sonra biri variantları birləşdirsin, başqası dili yoxlasın: [03 Bilik/Agentlərlə iş axını.md](03%20Bilik/Agentlərlə%20iş%20axını.md).

Bu repoya yalnız hamıya aid olan qaydalar və şablonlar düşür. Qayda dəyişəndə PR aç.
