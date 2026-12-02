<div align="center">

<img src="docs/hero.png" alt="Bilet Çək" width="100%">

# Bilet Çək

**Kollokvium və imtahan biletini çək, cavab ver, süni intellektdən 10 ballıq qiymət al.**

[![Canlı sayt](https://img.shields.io/badge/canlı-bilet--cek.vercel.app-7a2a2a?style=flat-square)](https://bilet-cek.vercel.app)
[![Vercel](https://img.shields.io/badge/deploy-Vercel-1f2226?style=flat-square)](https://vercel.com)
[![Gemini](https://img.shields.io/badge/AI-Gemini-4a4f57?style=flat-square)](https://aistudio.google.com)

**[Saytı aç →](https://bilet-cek.vercel.app)**

</div>

---

Universitetdə kollokvium günü sual siyahısından bilet çəkilir və cavab verilir. Bu sayt həmin anı evdə sınamaq üçündür: fənni seçirsən, real biletdəki kimi suallar düşür, cavabını **səslə və ya yazılı** verirsən, sonra süni intellekt cavabı etalonla müqayisə edib qiymət və ətraflı rəy verir.

**Hər kəs öz fənnini əlavə edə bilər.** Sual PDF-ni, Word faylını və ya mətnini yüklə: sistem ondan sualları çıxarıb sənin üçün ayrıca sınaq yaradır. Fayl serverə göndərilmir, yalnız sənin brauzerində qalır.

## Necə işləyir

<table>
<tr>
<td width="25%" align="center"><img src="docs/home.png" alt="Fənn seç"><br><b>1. Fənni seç</b><br><sub>Hazır fənlər və ya öz yaratdığın sınaq.</sub></td>
<td width="25%" align="center"><img src="docs/draw.png" alt="Bilet çək"><br><b>2. Bilet çək</b><br><sub>Masada 10 bilet var, birini götürürsən.</sub></td>
<td width="25%" align="center"><img src="docs/question.png" alt="Cavab ver"><br><b>3. Cavab ver</b><br><sub>Hər suala ayrıca, səslə və ya yazılı. Kod tapşırıqları kod bloku ilə göstərilir.</sub></td>
<td width="25%" align="center"><img src="docs/result.png" alt="Nəticə"><br><b>4. Bal al</b><br><sub>Kollokvium balı 10 üzərindən; hər sualda niyə bu bal və cavabının 10 ballıq variantı.</sub></td>
</tr>
</table>

```mermaid
flowchart LR
    A[Fənni seç] --> B[Bilet çək]
    B --> C[Hər suala cavab:<br/>səslə və ya yazılı]
    C --> D[/api/grade<br/>Vercel funksiyası/]
    D --> E[Gemini:<br/>etalonla müqayisə]
    E --> F[Kollokvium balı<br/>10 üzərindən]
```

## Fənlər

| Fənn | Sual növü | Cavab forması | Qiymətləndirmə |
|---|---|---|---|
| **ADİAK** | 30 nəzəri sual (hər onluqdan 1) | səslə (yazılı da olar) | etalon cavabla müqayisə |
| **Fizika** | 19 nəzəri sual + 10 məsələ | yazılı (səslə də olar) | nəzəriyyədə etalonla, məsələdə düzgün həll və cavabla |
| **XDİAK** (ingilis dili) | 25 speaking mövzusu | səslə (yazılı da olar) | qrupun **səviyyəsinə** görə: Elementary-dən Upper-Intermediate-ə; leksik və qrammatik səhvlər sayılır, səviyyədən yuxarı söz tələb olunmur |
| **Proqramlaşdırma** (Python) | 20 nəzəri mövzu + 10 kod izləmə tapşırığı | yazılı | nəzəriyyədə etalonla, tapşırıqda çıxışın düzgünlüyü ilə |
| **Riyazi analiz** | 10 nəzəri sual + 20 çalışma | yazılı | nəzəriyyədə etalonla, çalışmada həll və cavabla |
| **Xətti cəbr** | 10 nəzəri sual (rəsmi siyahı) + 20 misal (eyni tiplərdə, addım-addım həll; kodla yoxlanılıb) | səslə (vaxta qənaət üçün; real kollokvium yazılıdır) | yalnız məzmun, nitq qiymətləndirilmir; hər etalonun sonunda "Sadə dillə" izahı |

**Şifahi və yazılı fənlər:** nitq yalnız ADİAK və XDİAK-da qiymətləndirilir. Real imtahanı vərəqdə yazılan fənlərdə (Xətti cəbr, Fizika, Python, Riyazi analiz) səslə cavab yalnız vaxta qənaətdir: səs düsturlarla mətnə çevrilir, yalnız məzmun yoxlanılır və "10 ballıq cavab" vərəqdə yazılacaq formada verilir.

Yeni hazır fənn əlavə etmək `build_subjects.py`-də bir funksiya yazmaq deməkdir.

## Öz sınağını yarat (başqa universitet, başqa fənn)

Fənn seçimi ekranında **"Öz sınağını yarat"**: PDF, Word (.docx), .txt faylı yüklə və ya mətni yapışdır. Fayl **brauzerdə** oxunur. Sonra:

- **Sualları tap:** süni intellekt sənədin içindən sualları çıxarır (başlıq, təlimat, səhifə nömrəsi atılır; fayldakı cavablar varsa götürülür).
- **Nömrələrə görə ayır:** süni intellektsiz, sürətli yol. Nömrələnmiş siyahıda (`1.`, `2)`, `Sual 3.`) nömrədən nömrəyə qədər olan mətn bir sual sayılır: PDF-də bir neçə sətrə bölünmüş sual birləşir, ilk nömrədən əvvəlki başlıq və səhifə nömrələri atılır. Nömrə yoxdursa, hər sətir bir sualdır.
- **Materialdan sual yarat:** yalnız dərs mətnin varsa, ondan sual və etalon cavab yazılır.
- **Etalon cavabları materialdan yarat:** cavabsız suallar üçün, yalnız sənin materialına əsaslanaraq (materialda olmayan "(Materialda yoxdur)" kimi işarələnir).
- Siyahını redaktə et, maksimum balı (10–100), cavab dilini (az, en, ru, tr) və növü (nəzəri / məsələ / ingilis speaking) seç.
- **Bilet, yoxsa variant?** Sınağın formasını seç:
  - **Bilet:** masadan bilet çəkirsən, biletdə 1–10 sual.
  - **Variant: bütün suallar:** bazadakı hər sual düşür, sıra hər cəhddə qarışdırılır.
  - **Variant: təsadüfi N sual:** bazadan N sual təsadüfi və təkrarsız düşür (məs. 50 suallıq bazadan 30). N bazanın ölçüsündən çox ola bilməz; variantda ən çox 100 sual olur. Ardıcıl iki cəhddə eyni sual dəsti düşmür.

<img src="docs/variant.png" alt="Bilet və ya variant seçimi" width="640">

Bəzi universitetlərdə kollokvium belə keçir: tələbəyə 50 sual verilir, imtahanda onlardan 30-u təsadüfi düşür. Variantda cavab ekranında yalnız cari sual göstərilir ("Sual 7 / 30" və irəliləyiş xətti), bütün variant açılan siyahıdadır. Qiymətləndirmədə eyni anda ən çox 4 sorğu gedir ki, 30 sual pulsuz Gemini limitini bir anda doldurmasın.

Etalon cavab məcburi deyil: olmasa, süni intellekt öz fənn biliyinə görə yoxlayır. Fənlər **yalnız sənin brauzerində** saxlanılır (serverdə heç nə yoxdur); **Paylaş** düyməsi `.json` faylı verir, dostun "Dostun fənnini yüklə" ilə açır. Yüklənən fayllar təmizlənir (yalnız mətn, uzunluq limitləri).

## Xüsusiyyətlər

- **Real imtahan hissi:** bilet çəkmə, hazırlıq vaxtı; danışma limiti istəyə bağlıdır (defolt limitsiz).
- **Uzun cavablar:** Vercel-də bir sorğu ən çox 4.5 MB-dır (~2 dəq WAV). Daha uzun səs brauzerdə pauzalardan ~2 dəqiqəlik hissələrə bölünür, hər hissə ayrıca mətnə çevrilir, sonra bütöv mətn şifahi cavab kimi qiymətləndirilir. Səs həmişə 16 kHz qalır.
- **Səs → mətn → qiymət bir addımda:** Gemini həm danışığı mətnə çevirir, həm qiymətləndirir. Brauzerin nitq tanıması işlədilmir (iPhone Safari Azərbaycan dilini tanımır).
- **Sual növünə uyğun qiymətləndirmə:** nəzəri sual, məsələ və ya kod tapşırığı (həll yolu və son cavab) və ingilis dilində danışıq (task, qrammatika, lüğət, axıcılıq) üçün ayrı meyarlar.
- **Kollokvium 10 baldır:** hər sual 0–10 keyfiyyət qiyməti alır (Təhsil Nazirliyinin 1060 saylı əsasnaməsindəki meyarlara uyğun), biletin balı bu ortalamadır. Fənn üzrə dəyişmək üçün `max` sahəsi var.
- **Ətraflı rəy:** düzgün fikirlər, çatışmayanlar (ingilis dilində: səhvlər və düzəlişlər), nitq qeydi.
- **"Cavabın necə olsaydı 10 olardı":** hər sualda balın səbəbi (bir cümlə), səhv dediklərin ("dedin → düzgünü"), sənin **öz cavabının** 10 ballıq variantı (əlavə olunan və düzəldilən hissələr vurğulanır), ideal cavabın planı və növbəti dəfə üçün 2–3 konkret addım. Məsələlərdə tam həll addım-addım, ingilis dilində səviyyənə uyğun inkişaf etdirilmiş cavab.
- **Profillər, tarixçə, zəif suallar:** nəticələr fənnə görə ayrı saxlanır; "zəif suallara üstünlük" rejimi.
- **Telefon və kompüter:** masaüstündə geniş sayt görünüşü; telefonda alt menyu (imtahan zamanı gizlənir ki, təsadüfən çıxmayasan), tam enli düymələr, cavab ekranında "Növbəti sual" ekranın altına yapışır, iPhone-un çentik/ev zolağı nəzərə alınır.

<details>
<summary><b>Masaüstü görünüşü</b></summary>
<br>
<img src="docs/desktop-home.png" alt="Masaüstü" width="100%">
</details>

## Məxfilik və arxitektura

- Nəticələr, profillər və öz fənlərin yalnız **sənin brauzerində** (localStorage) saxlanır. Serverdə verilənlər bazası yoxdur.
- Hər istifadəçi **öz pulsuz Gemini açarını** işlədir. Açar brauzerdə saxlanır və yalnız qiymətləndirmə sorğusu ilə bu saytın serverinə göndərilir, kodda açar yoxdur.
- `/api/grade` funksiyası etalon cavabı və promptu serverdə qurur, ona görə hazır fənlərin etalon cavabı qiymətləndirmə zamanı brauzerə ötürülmür.
- Gemini limiti dolsa, server avtomatik ehtiyat modelə keçir.

## Texnologiyalar

Build addımı yoxdur: sadə **HTML + CSS + JavaScript** (framework yoxdur), **Vercel Functions** (Node 20+), **MediaRecorder / Web Audio API**, **Gemini API** (strukturlu JSON cavab). Dizayn: mat kağız tonları, bordo vurğu, parıltı və neon effekt yoxdur.

## Fayllar

```
index.html, style.css, app.js     sayt
api/grade.js                      Vercel funksiyası: sual növünə görə prompt, Gemini sorğusu
build_subjects.py                 mənbə fayllardan (docx, md, pdf) subjects.js və api/_data.js yaradır
subjects.example.js               fənn məlumatının nümunəsi
api/_data.example.js              eyni məlumat, server üçün
docs/                             README şəkilləri
```

> Real etalon cavablar (`subjects.js`, `api/_data.js`, `answers/`) dərs materiallarına əsaslandığı üçün bu repo-da yoxdur. Nümunə fayllarla sayt işləyir, cavabları öz materialına görə doldurmaq lazımdır.

## Özün işə salmaq

1. `cp subjects.example.js subjects.js` və `cp api/_data.example.js api/_data.js`, ya da `python build_subjects.py` (öz mənbə fayllarınla).
2. Yerli: `npx vercel dev`. Yerləşdirmə: `npx vercel --prod`. Mikrofon yalnız HTTPS-də işləyir.
