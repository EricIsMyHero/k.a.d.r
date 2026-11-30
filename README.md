# K.A.D.R

K.A.D.R Azərbaycan dilində şəxsi video arxivi və pleyerdir. Video axınına baxmaq, başlıq və ya etiket üzrə axtarış etmək, sevimliləri və izləmə tarixçəsini kitabxanada görmək mümkündür.

[Video arxivini aç](https://unecstudentshub.com/k.a.d.r/)

## İşə salmaq

Repozitoriyanın kök qovluğunda Python 3 ilə statik server başladın.

```bash
python3 -m http.server 3000 --bind 127.0.0.1
```

Brauzerdə `http://127.0.0.1:3000/` ünvanını açın. Tətbiq [data/videos.json](data/videos.json) kataloqunu HTTP vasitəsilə yükləyir. Statik hostinqə köçürərkən qovluq strukturunu qoruyun. Videoların oynadılması kataloqda göstərilən media ünvanlarına giriş tələb edir.

| Fayl | Təyinat |
| --- | --- |
| [index.html](index.html) | Video axını, axtarış və kitabxana bölmələri |
| [app.js](app.js) | Kataloq yoxlaması, pleyer və brauzer yaddaşı |
| [styles.css](styles.css) | Səhifələrin və pleyerin görünüşü |

## Video əlavə etmək

Videonu mövcud R2 bucket-ə yükləyin, sonra `data/videos.json` siyahısına qeyd əlavə edin:

```json
{
  "id": "local-24",
  "title": "Yeni video",
  "file": "qovluq/video.mp4",
  "tags": ["film-edit"],
  "uploadDate": "2026-10-25",
  "poster": "qovluq/sekil.jpg"
}
```

`id` unikal olmalıdır. `poster` istəyə bağlıdır; olmadıqda kartda qrafik örtük göstərilir. `file` və `poster` nisbi yol və ya tam HTTP/HTTPS ünvanı ola bilər. Başlıqlar və etiketlər HTML kimi işlədilmir.

Video sayı göstəricisinə toxunaraq mənbə ayarlarını açın. Kompüterdə yan menyuda da ayar düyməsi var. Mövcud R2 ünvanı ilkin dəyərdir. Öz domeninizi istifadə edirsinizsə, düzgün video MIME tipi, HTTPS və byte-range sorğularını dəstəkləyən hostinq seçin.

## İdarəetmə

- Videoya toxunmaq və ya boşluq düyməsi: oynat/dayandır.
- Axında yuxarı/aşağı oxlar: əvvəlki/növbəti video.
- Böyük pleyerdə sağ/sol oxlar: açıldığı nəticələrdə keçid. Escape: bağla.
- Ürək: sevimlilər. Paylaşma: video üçün `?video=ID` keçidi.
- İzləmə tarixçəsinə qeyd video ən az 3 saniyə və ya müddətinin yarısı izlənəndən sonra əlavə olunur.

Sevimlilər, tarixçə, səs və R2 ayarları yalnız cari brauzerdə saxlanır; cihazlararası sinxronlaşdırma yoxdur. R2 videoları ictimai mənbədədir; bu interfeys girişlə qorunma yaratmır. Mövcud `kadr_favorites`, `kadr_watched`, `kadr_r2_url` açarları qorunur. Təkrarlanan ikinci `local-16` identifikatoru `local-17` ilə düzəldilib; əvvəlki status birinci videoda saxlanır.

## Yoxlama

JavaScript sintaksisi, 23 qeydin unikal ID-ləri və məlumat yoxlamasının normal/səhv məlumat ssenariləri yoxlanılıb. Mühitin brauzer və lokal server icazə məhdudiyyətləri səbəbindən avtomatlaşdırılmış vizual və real R2 oynatma yoxlaması tamamlanmayıb. Yayımlamazdan əvvəl mobil Safari, Android Chrome və masaüstü brauzerdə real videolarla yoxlayın.
