# Tara

Telefonla kitap sayfalarını art arda çek → düzleştirilmiş, tek bir A4 PDF. Kurulum yok, sunucu yok, bağımlılık yok: tek `index.html` (MIT).

## Kullanım
1. Sayfayı çek (çekim düğmesi, istediğin kadar art arda). Belge kenarları otomatik bulunur, perspektif düzeltilir.
2. Yanlış kırpılan sayfaya dokun → köşeleri sürükle, gerekirse döndür / sil → **Tamam**.
3. Üstteki **Mod**: Renkli (gölge giderilmiş) · Siyah-Beyaz (yazıcı için ideal) · Orijinal.
4. **PDF** → tüm sayfalar tek dosyada. **Paylaş / Yazdır** (telefonun yazdırma menüsü) veya **İndir**.

Galeri düğmesi mevcut fotoğrafları da ekler.

## Telefonda açma
**https://imorionoriginal.github.io/camscanner/** adresini telefonda aç, kamera iznini ver, sonra:
- Android Chrome: ⋮ → "Uygulamayı yükle" · iPhone Safari: Paylaş → "Ana Ekrana Ekle". Uygulama gibi açılır, internetsiz de çalışır.

Kamera tarayıcıda yalnızca **HTTPS**'te (veya `localhost`) çalışır. Kendi kopyanı yayınlamak için klasörü GitHub Pages / Netlify Drop / Cloudflare Pages'e yükle; bilgisayarda denemek için `python -m http.server 8123` → `http://localhost:8123`.

Fotoğraflar cihazdan çıkmaz; tüm işlem tarayıcıda yapılır.

## Nasıl çalışıyor
- Kenar bulma: küçültülmüş görüntüde Otsu eşiği → en büyük açık renkli bölge → 4 köşe.
- Düzleştirme: 4 köşeden homografi (perspektif) + bilinear örnekleme.
- Işık düzeltme: her renk kanalı için yerel "kâğıt rengi" haritası çıkarılır (blok ortalaması → kapama: yazıyı siler, gölge kenarını korur) ve piksel bu haritaya bölünür; renkli ışık, sert gölge ve parlama lekesi gider. Kamera −1 EV pozlamayla açılır (kâğıt patlamasın), HD modda flaş kapalıdır.
- Okunabilirlik: küçük/bulanık sayfa 1,6× büyütülür; unsharp mask yazı kenarlarını keskinleştirir; Siyah-Beyaz modda gri yazı siyaha itilir.
- Çekim: kapatıcıya basınca art arda 3 kare alınır, en keskini (gradyan enerjisi) seçilir; kare 4K'ya kadar tam çözünürlükte saklanır.
- OCR ile "yazıyı yeniden yazma" bilerek yok: yanlış okunan harf baskıda kalıcı hata olur ve ~10 MB model gerekir.
- PDF: JPEG'ler elle yazılmış minimal PDF'e gömülür (A4, sayfa yönüne göre dik/yatay).
