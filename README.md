# Hızlı Tamir Teknik Servis

Telefon ve bilgisayar tamiri yapan küçük bir dükkân için hazırladığımız müşteri sitesi.
Müşteri: Emre Bey. Hedef kitle: telefonu bozulmuş, aceleci ve tedirgin her yaştan kullanıcı; öğrenciler ve küçük işletmeler.

**Canlı site:** https://melikegrn.github.io/teknik_servis/
**Depo:** https://github.com/melikegrn/teknik_servis

## Takım

| Üye | Rol |
|---|---|
| Ayşegül Savlı | Tasarımcı |
| Ege Yazan | Kodcu |
| Melike Gören | İçerik (takım başkanı) |
| Ömer Şen | Proje yöneticisi |

## Sitedeki beş bölüm
1. Üst bant ve arıza bildirim formu (zorunlu alanlar işaretli)
2. Hizmet kartları: yaklaşık fiyat ve süre
3. Garanti şartları
4. Müşteri yorumları
5. İletişim ve adres

---

## Hafta 9: Kartlar Grid ile

Hizmet kartları `display:grid` ve `grid-template-columns: repeat(auto-fit, minmax(220px, 1fr))` ile dizildi. Telefonda 1, masaüstünde 3-4 sütun görünür.

### Grid Garden son ekranları

| Ayşegül | Ege | Melike | Ömer |
|---|---|---|---|
| ![Ayşegül](gorseller/gridgarden-aysegul.png) | ![Ege](gorseller/gridgarden-ege.png) | ![Melike](gorseller/gridgarden-melike.png) | ![Ömer](gorseller/gridgarden-omer.png) |

---

## Hafta 10: Stil rehberi ve erişilebilirlik

### Renk paleti (CSS değişkenleri)

| Değişken | Renk | Kullanım |
|---|---|---|
| `--ana` | `#13283B` | Üst bant, başlıklar, metin |
| `--vurgu` | `#FFC21A` | Arama düğmesi, servis fişi şeridi, kart şeridi |
| `--zemin` | `#F2F5F7` | Sayfa arka planı |
| `--basari` | `#1B7F55` | Garanti rozeti ve onay işaretleri |
| `--uyari` | `#B3261E` | Zorunlu alan yıldızı, hata mesajı |

### Yazı tipleri
- **Başlıklar:** Bricolage Grotesque (`--font-baslik`)
- **Metin:** Atkinson Hyperlegible (`--font-metin`). Harfleri birbirine karışmayacak şekilde tasarlanmış, az gören ve yaşlı kullanıcılar için okunaklı bir yazı tipidir.

### Zorluk
Müşterimizin zorluğu **güven**. Ayrıca aceleci ve tedirgin kullanıcılar, yaşlı kullanıcılar ve ekranı kırık telefonla siteye bakanlar var. Bu yüzden: büyük yazı (17 px), koyu metin ve açık zemin arasında yüksek kontrast, renkle birlikte metin ve simge kullanma (garanti dışı durum hem kırmızı hem "✕" ile yazılı), klavyeyle kullanım için belirgin odak çerçevesi.

### Erişilebilirlik raporu (Lighthouse)

- **Erişilebilirlik puanı:** `___ / 100` (F12 > Lighthouse > Accessibility ile ölçülüp buraya yazılacak)

Düzelttiğimiz 3 şey:
1. "Ana içeriğe geç" bağlantısı eklendi (klavye ve ekran okuyucu kullanıcıları için).
2. Form alanlarına `label`, hata mesajlarına `aria-describedby` bağlandı.
3. Metin ve arka plan renk kontrastı artırıldı, yazı tipi okunaklı olanla değiştirildi.

---

## Hafta 11: Figma tasarımı

- **Figma bağlantısı:** `___ (buraya yapıştırılacak)`

### Tasarım ve kod yan yana (kartlar bölümü)

| Figma tasarımı | Canlı sayfa |
|---|---|
| ![Figma](gorseller/figma-kartlar.png) | ![Sayfa](gorseller/sayfa-kartlar.png) |

Bu hafta kodcu rolü: `___` (rol değişimi yapıldıysa yazın).

---

## Hafta 12: İstem karşılaştırması ve denetim

### Kötü ve iyi istem (iletişim formu için)

| | İstem |
|---|---|
| Kötü | "Bana bir iletişim formu yap." |
| İyi | "Telefon ve bilgisayar tamiri yapan bir dükkân için HTML ve CSS ile arıza bildirim formu yaz: cihaz türü (seçim), marka-model, arıza, telefon alanı zorunlu, ad isteğe bağlı. Her alanın `label` etiketi olsun, hata mesajı `aria-describedby` ile bağlansın, telefon numarası Türkiye cep formatında doğrulansın. Mobilde tek sütun, renkler `--ana` ve `--vurgu` değişkenlerinden gelsin." |

### Denetim listesine göre puan (her madde 0-2)

| Denetim maddesi | Kötü istem | İyi istem |
|---|---|---|
| Etiketler (`label`) var mı | | |
| Zorunlu alanlar belli mi | | |
| Hata mesajı anlaşılır mı | | |
| Klavye ile kullanılıyor mu | | |
| Mobilde düzgün mü | | |
| Stil rehberine uyuyor mu | | |
| **Toplam** | | |

### Bulduğumuz hatalar ve düzeltmeler

| # | Hata | Nerede | Düzeltme |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

---

## Hafta 13: Dönem projesi

- Site GitHub Pages ile yayında: https://melikegrn.github.io/teknik_servis/
- Duyarlı (telefon, tablet, masaüstü), erişilebilir, beş bölümlü.

### Kim neyi yaptı

| Üye | Rol | Katkısı |
|---|---|---|
| Ayşegül Savlı | Tasarımcı | Renk, yazı tipi, Figma tasarımı, servis fişi form görünümü |
| Ege Yazan | Kodcu | HTML yapısı, form doğrulama, GitHub Pages yayını |
| Melike Gören | İçerik | Metinler, fiyat ve süre bilgisi, garanti şartları, yorumlar |
| Ömer Şen | Proje yöneticisi | Takvim, teslim takibi, README, denetim raporu |

## Dosya yapısı
```
index.html      Site
README.md       Bu dosya
gorseller/      Ekran görüntüleri
```
