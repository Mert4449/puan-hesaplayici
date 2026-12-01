# 📊 Puan Hesaplayıcı

**Özyeğin Üniversitesi İngilizce hazırlık öğrencileri için MCD, CPG ve MAT puan hesaplayıcı.**

Sınav bölümlerinden aldığın ham puanları gir; ağırlıklı MCD puanını, CPG'ni ve geçmek için MAT'tan kaç alman gerektiğini anında gör.

🔗 **Canlı sürüm:** [mert4449.github.io/puan-hesaplayici](https://mert4449.github.io/puan-hesaplayici/)

<p align="center"><img src="docs/screenshot.png" alt="Puan Hesaplayıcı ekran görüntüsü" width="320"></p>

## ✨ Özellikler

- Altı sınav bölümü için ağırlıklı **MCD** hesabı ve ilerleme çubuğu
- **CPG** girişi: puanı doğrudan yaz ya da 5 notu ayrı ayrı gir
- **MAT için gereken puan** ve **TRACE'siz geçmek** için gereken puan
- Duruma göre renkli uyarı (MAT'sız geçiyorsun / 100 üzeri gerekiyor vb.)
- **PWA:** telefonda "Ana ekrana ekle" ile uygulama gibi açılır
- Kurulum yok, tek bir HTML dosyası; veriler hiçbir yere gönderilmez

## 🧮 Hesaplama

| Bölüm | Ham puan | Ağırlık |
| :--- | :---: | :---: |
| Reading / Listening | 30 | 6 |
| Language | 25 | 7 |
| Process Writing | 9 | 3 |
| Timed Writing | 15 | 8 |
| Speaking — Presentation | 25 | 5 |
| Speaking — Discussion | 20 | 6 |

```
MCD        = Σ (ham puan / maks. puan) × ağırlık          (en fazla 35)
CPG        = doğrudan değer  veya  (5 notun toplamı) / 2
MAT gerekli = (65 − MCD − CPG) × 2
TRACE'siz   = (80 − MCD − CPG) × 2
```

> ℹ️ Bu resmi bir araç değildir; güncel kurallar için okulun duyurularını esas al.

## 🛠️ Teknolojiler

Saf **HTML, CSS ve JavaScript** — framework veya derleme adımı yok. GitHub Pages üzerinde yayınlanır.

## 💻 Yerelde çalıştırma

```bash
git clone https://github.com/Mert4449/puan-hesaplayici.git
cd puan-hesaplayici
# index.html dosyasını tarayıcıda aç
```

## 👤 Geliştirici

**Mert Sezer** — Özyeğin Üniversitesi, Endüstri Mühendisliği · [GitHub](https://github.com/Mert4449)
