# RAYAKS — Risk Analizi Yapan Akıllı Karar Sistemi

> **BTK Akademi Hackathon 2026** · E-Ticaret Kategorisi

🌐 **Canlı Demo:** [rayaks.netlify.app](https://rayaks.netlify.app)

---

## 📌 Proje Hakkında

RAYAKS, e-ticaret alıcılarının satın alma kararlarını daha güvenli ve bilinçli vermesine yardımcı olan yapay zeka destekli bir risk analiz sistemidir.

Kullanıcılar aynı fiyat aralığındaki iki ürünü karşılaştırırken yalnızca fiyata bakar. RAYAKS ise arka planda **satıcı güvenilirliği**, **kullanıcı yorumları**, **iade oranları** ve **fiyat anomalisi** gibi faktörleri analiz ederek her ürün için bir **risk yüzdesi** hesaplar ve Google Gemini AI ile kişiselleştirilmiş bir karar özeti sunar.

---

## 🎯 Temel Özellikler

| Özellik | Açıklama |
|---|---|
| 📊 Risk Skoru | 4 faktörün ağırlıklı ortalamasıyla %0–99 arası hesaplanır |
| 🤖 Gemini AI Analizi | Her ürün için Türkçe, veriye dayalı karar özeti |
| ⚡ Ürün Karşılaştırma | İki ürünü yan yana karşılaştır, AI net kararı söylesin |
| 📈 Risk Grafiği | Fiyat/risk scatter chart — tüm ürünleri görsel haritada gör |
| 🔍 Filtre & Arama | Kategori, risk seviyesi ve ürün adına göre filtreleme |
| 📱 Mobil Uyumlu | Tüm ekran boyutlarında tam uyumlu tasarım |
| 🛡️ Metodoloji | Şeffaf algoritma — hesaplama formülü açık kaynak |

---

## 🧠 Risk Algoritması

```
satici_r  = (1 − (satici_puani − 1) / 4) × 100 × 0.35
yorum_r   = (1 − (yorum_puani  − 1) / 4) × 100 × 0.30
iade_r    = min(iade_orani / 50, 1)        × 100 × 0.25
fiyat_r   = fiyat_anomalisi                × 100 × 0.10

RISK = min(satici_r + yorum_r + iade_r + fiyat_r, 99)
```

| Skor | Risk Seviyesi |
|---|---|
| 0 – 29 | 🟢 Düşük Risk |
| 30 – 64 | 🟡 Orta Risk |
| 65 – 99 | 🔴 Yüksek Risk |

---

## 🤖 Gemini AI Entegrasyonu

Ana yapay zeka motoru olarak **Google Gemini 2.0 Flash** kullanılmaktadır.

- **Ürün Analizi:** Her ürünün risk faktörleri, satıcı bilgisi ve kullanıcı yorumları Gemini'a gönderilir. Gemini Türkçe, veriye dayalı 3–4 cümlelik bir karar özeti üretir.
- **Karşılaştırma Analizi:** İki ürünün tüm verileri karşılaştırmalı olarak Gemini'a iletilir. Gemini hangisinin tercih edilmesi gerektiğini gerekçesiyle açıklar.
- **Fallback sistemi:** API erişimi olmadığında kural tabanlı akıllı analiz devreye girer, sistem kesintisiz çalışır.

---

## 🛠️ Teknolojiler

- **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6+)
- **AI Motoru:** Google Gemini 2.0 Flash API
- **Fontlar:** Syne (başlıklar), DM Sans (metin) — Google Fonts
- **Görseller:** Unsplash (açık lisans)
- **Deploy:** Netlify

---

## 🚀 Kurulum & Çalıştırma

### 1. Repoyu klonla
```bash
git clone https://github.com/LorDina67/rayaks.git
cd rayaks
```

### 2. Gemini API Key al
[aistudio.google.com](https://aistudio.google.com) → **Get API Key** → **Create API Key**

### 3. API Key'i ekle
`index.html` dosyasını aç ve şu satırı bul:
```javascript
const GEMINI_API_KEY = 'BURAYA_API_KEY_YAPISTIR';
```
Kendi API key'inle değiştir.

### 4. Çalıştır
Herhangi bir sunucu gerekmez — `index.html` dosyasını tarayıcıda aç.

---

## 📁 Proje Yapısı

```
rayaks/
│
├── index.html        # Tüm uygulama (tek dosya mimarisi)
└── README.md         # Bu dosya
```

---

<h2>🛍️ Ürün Listesi</h2>

<table>
<tr>
<td valign="top" width="33%">

### 📱 Telefonlar
- NexusMax S24 Ultra
- LunaPhone 15 Ultra
- SpeedX 14 Pro (Leica)
- BudgetMax V12
- PixelView 8 Pro

</td>

<td valign="top" width="33%">

### 💻 Laptoplar
- GameForce FX-15 (144Hz)
- SlimBook Pro X (Gri)
- WorkPad X1 Slim
- ProBook Ultra 15 (i7)
- NovBook Air S3 (2024)

</td>

<td valign="top" width="33%">

### 📟 Tabletler
- MiniTab X10
- AsiaPad Pro 13 (HOS 4)
- WorkPad Tab P12
- NexusPad S9 Ultra
- LunaPad Pro 13" S4

</td>
</tr>
</table>

---

## 📊 Demo Senaryosu

Siteyi açtığında **"⚡ Demo Karşılaştır"** butonuna tıkla:

1. **LunaPhone 15 Ultra** (Risk: %12 — Güvenilir satıcı, düşük iade) ile **BudgetMax V12** (Risk: %72 — Şüpheli satıcı, %27 iade oranı) otomatik seçilir
2. Karşılaştırma tablosu açılır
3. Gemini AI her iki ürünü analiz ederek hangisini almanı gerektiğini söyler

---

<h2>🆚 Karşılaştırma Görselleri</h2>

<p align="center">
  <img src="./images/k1.png" width="45%">
  <img src="./images/k2.png" width="45%">
</p>

<h2>📈 Risk Grafikleri</h2>

<p align="center">
  <img src="./images/rgt.png" width="45%">
  <img src="./images/rgl.png" width="45%">
</p>

<p align="center">
  <img src="./images/rgte.png" width="45%">
  <img src="./images/rgta.png" width="45%">
</p>

---

## ⚖️ Lisans

Bu proje BTK Akademi Hackathon 2026 kapsamında geliştirilmiştir.