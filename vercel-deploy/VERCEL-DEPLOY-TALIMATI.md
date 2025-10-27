# 🚀 Vercel Deployment Talimatları

Bu klasör Vercel'e deploy edilmek için hazırdır!

## 📦 İçindekiler

```
vercel-deploy/
├── index.html ✅
├── blog-yazi-*.html (3 dosya) ✅
├── fiyatlandirma.html ✅
├── odeme.html ✅
├── kvkk.html ✅
├── cerez-politikasi.html ✅
├── case-study-*.html ✅
├── manifest.webmanifest ✅
├── sw.js ✅ (Service Worker)
├── robots.txt ✅
├── sitemap.xml ✅
├── vercel.json ✅ (Vercel ayarları)
├── package.json ✅ (Proje bilgisi)
├── README.md ✅
├── .gitignore ✅
├── css/ (Resimler ve dosyalar) ✅
├── icons/ ✅ (PWA iconları)
├── scripts/ ✅
└── styles/ ✅
```

## 🎯 Deploy İşlemi - 3 Yöntem

### Yöntem 1: GitHub ile (ÖNERİLEN) ⭐

**Adım 1: Git Repository Oluşturun**
```bash
cd vercel-deploy
git init
git add .
git commit -m "Initial commit - Vercel deployment"
```

**Adım 2: GitHub'a Push Edin**
```bash
# GitHub'da yeni repository oluşturun
# Sonra push edin:
git remote add origin https://github.com/KULLANICIADI/REPO_ADI.git
git branch -M main
git push -u origin main
```

**Adım 3: Vercel'e Bağlayın**
1. https://vercel.com adresine gidin
2. "Add New Project" tıklayın
3. GitHub hesabınızı bağlayın
4. Repository'i seçin
5. "Deploy" butonuna tıklayın

✅ **Hepsi bu kadar! Otomatik deploy olur.**

---

### Yöntem 2: Vercel CLI ile

**Adım 1: Vercel CLI Yükleyin**
```bash
npm install -g vercel
```

**Adım 2: Login Olun**
```bash
vercel login
```

**Adım 3: Deploy Edin**
```bash
cd vercel-deploy
vercel --prod
```

✅ **Canlıya alındı!**

---

### Yöntem 3: Manuel Drag & Drop

**Adım 1: Vercel Dashboard**
1. https://vercel.com adresine gidin
2. "Add New Project" tıklayın
3. "Deploy" sekmesine gidin

**Adım 2: Klasörü Sürükleyin**
1. `vercel-deploy` klasörünü sürükleyip bırakın
2. "Deploy" butonuna tıklayın

✅ **Canlıya alındı!**

---

## ⚙️ Yapılandırma Dosyaları

### vercel.json
```json
{
  "version": 2,
  "builds": [{
    "src": "**/*",
    "use": "@vercel/static"
  }]
}
```

### package.json
- Proje bilgileri
- Deploy script'leri

## 🔒 Güvenlik

- ✅ XSS koruması aktif
- ✅ Clickjacking koruması aktif
- ✅ Content-type sniffing kapalı
- ✅ Güvenlik başlıkları ayarlandı

## 📊 Analytics

Web sitesi şu ID'lerle entegre:
- **Analytics:** G-E5GV521YJP
- **Google Ads:** AW-17674565408
- **GTM:** GT-NNVJ33LN

## 🎨 Özellikler

- ✅ Responsive Design
- ✅ Dark Mode
- ✅ PWA Support (Offline)
- ✅ SEO Optimized
- ✅ Service Worker
- ✅ Fast Loading

## 🚨 Dikkat

1. **Domain Ayarları:** Vercel otomatik domain verir (örn: site.vercel.app)
2. **Custom Domain:** Eğer kaliversee.online kullanmak isterseniz:
   - Vercel Dashboard → Project → Settings → Domains
   - Domain ekleyin ve DNS ayarlarını yapın

3. **Environment Variables:** Gerekli yok (ID'ler kodda)

## ✅ Deployment Sonrası Kontroller

- [ ] Site açılıyor mu?
- [ ] Responsive çalışıyor mu?
- [ ] Dark mode aktif mi?
- [ ] Tüm linkler çalışıyor mu?
- [ ] Analytics tracking çalışıyor mu?

## 📞 Destek

Sorun yaşarsanız:
- Vercel Dokümantasyon: https://vercel.com/docs
- Vercel Support: support@vercel.com

---

**Hazır! 🚀 Deploy edebilirsiniz!**

Son güncelleme: 2025-01-23
