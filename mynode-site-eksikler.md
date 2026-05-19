# MyNode Web Sitesi — Yayın Öncesi Eksik Analizi

**Tarih:** 19 Mayıs 2026  
**Hazırlayan:** Claude (AI Asistan)  
**Konu:** mynode-website.html dosyasının production ortamına çıkmadan önce tamamlanması gereken tüm eksiklikler

---

## 1. İşlevsel Eksiklikler

### 1.1 İletişim Formu Çalışmıyor

Mevcut form tamamen statik HTML. "Send Message" butonuna tıklandığında hiçbir işlem gerçekleşmiyor. Form verisi hiçbir yere gönderilmiyor.

**Yapılması gereken:**

- Bir form backend servisi entegre edilmeli. Seçenekler: Formspree (formspree.io), EmailJS, Getform, ya da kendi Node.js/Python backend API'niz.
- Form validation eklenmeli — boş alan kontrolü, email format doğrulaması.
- Gönderim sonrası kullanıcıya başarı/hata mesajı gösterilmeli.
- Spam koruması için reCAPTCHA veya honeypot alanı eklenmeli.
- KVKK uyumu için form altına "Kişisel verilerimin işlenmesini kabul ediyorum" checkbox'ı eklenmeli.

### 1.2 Navigasyon Bağlantıları Eksik

Şu an sadece Services, About ve Contact anchor linkleri var. Gerçek bir kurumsal site için aşağıdaki sayfalar düşünülmeli:

- Ayrı servis detay sayfaları (her hizmet için genişletilmiş açıklama, case study, teknoloji stack'i)
- Portföy / Referanslar sayfası
- Blog / İçerik sayfası (SEO için kritik)
- Kariyer sayfası (ileride büyüme planı varsa)
- SSS (Sıkça Sorulan Sorular) sayfası

### 1.3 Mobil Menü Geliştirme

Hamburger menü çalışıyor ancak:

- Menü açıkken arka plandaki scroll engellenmeli (body overflow hidden).
- Hamburger ikonu açık/kapalı durumda animasyonlu X'e dönüşmeli.
- Menü dışına tıklandığında kapanma özelliği eklenmeli.

---

## 2. İçerik Eksiklikleri

### 2.1 Placeholder / Sahte Veriler

Aşağıdaki veriler şu an uydurma (placeholder). Ya gerçek verilerle değiştirilmeli ya da tamamen kaldırılmalı:

- "150+ Projects Deployed" — Gerçek proje sayınız neyse o yazılmalı. Yeni kurulan bir şirketseniz bu bölümü kaldırın veya "Launching 2026" gibi bir ifade kullanın.
- "99.9% Uptime SLA" — Bu iddialı bir taahhüt. Bunu sunabilecek altyapınız yoksa yazmayın.
- "40+ Enterprise Clients" — Henüz müşteriniz yoksa bu bölüm güveni kırar, kaldırın.
- About bölümündeki "3.2ms Avg Response", "47TB Data Processed", "↑ 340% ROI Increase" metrikleri — Bunlar tamamen dekoratif placeholder. Ya gerçek metriklerle değiştirin ya da kaldırın.

### 2.2 Şirket Hikayesi Eksik

About bölümü genel ve jenerik. Aşağıdakiler eklenmeli:

- Kurucu ekibi tanıtımı (isim, fotoğraf, uzmanlık alanı)
- Şirketin kuruluş hikayesi ve vizyonu
- Neden MyNode? Farkınız ne?
- Kullandığınız teknoloji stack'i (somut olarak)

### 2.3 Dil Sorunu

Site tamamen İngilizce. Eğer hedef kitleniz:

- **Sadece Türkiye:** Türkçe olmalı veya en azından Türkçe ana dil, İngilizce ikincil.
- **Uluslararası:** İngilizce kalabilir ama Türkçe seçeneği de sunulmalı.
- **Her ikisi:** i18n (internationalization) yapısı kurulmalı, dil değiştirme butonu eklenmeli.

### 2.4 Servis Açıklamaları Yetersiz

Her servis kartında 1-2 cümlelik genel açıklama var. Müşteri "Tamam ama bana ne yapacaksınız, ne kadara, ne sürede?" sorusunu soracak. Her servis için:

- Detaylı açıklama sayfası
- Süreç akışı (nasıl çalışıyorsunuz)
- Örnek projeler / case study
- Fiyatlandırma modeli (sabit fiyat mı, saat bazlı mı, proje bazlı mı)

---

## 3. Teknik / SEO Eksiklikleri

### 3.1 Meta Tag'ler Yetersiz

Şu an sadece temel title ve description var. Eklenmesi gerekenler:

```html
<!-- Open Graph (Facebook, LinkedIn, WhatsApp paylaşımı için) -->
<meta property="og:title" content="MyNode — Next-Gen Software & Hyper-Automation">
<meta property="og:description" content="AI-driven automation, smart city infrastructure...">
<meta property="og:image" content="https://mynode.com/og-image.jpg">
<meta property="og:url" content="https://mynode.com">
<meta property="og:type" content="website">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="MyNode — Next-Gen Software">
<meta name="twitter:image" content="https://mynode.com/og-image.jpg">

<!-- Geo & Yerelleştirme -->
<meta name="geo.region" content="TR-32">
<meta name="geo.placename" content="Isparta">
<meta name="language" content="Turkish">
```

### 3.2 Structured Data (Schema.org) Yok

Google'da düzgün görünmek için JSON-LD yapısal veri eklenmeli:

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareCompany",
  "name": "MyNode",
  "description": "...",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Isparta",
    "addressCountry": "TR"
  },
  "url": "https://mynode.com",
  "sameAs": ["LinkedIn URL", "Twitter URL", "GitHub URL"]
}
```

### 3.3 Sitemap ve Robots.txt Yok

- `sitemap.xml` — Arama motorlarının sayfalarınızı bulması için gerekli.
- `robots.txt` — Hangi sayfaların indexlenmesini istediğinizi belirtir.

### 3.4 Canonical URL Yok

```html
<link rel="canonical" href="https://mynode.com/">
```

Bu olmadan duplicate content sorunları çıkabilir.

### 3.5 Heading Hiyerarşisi

Şu an h1, h3 kullanılıyor ama h2 atlanmış. SEO açısından h1 → h2 → h3 sıralaması korunmalı.

### 3.6 Alt Text Eksik

Şu an sitede görsel yok ama ileride eklenecek görsellere mutlaka açıklayıcı alt text yazılmalı.

---

## 4. Tasarım ve Marka Eksiklikleri

### 4.1 Logo

"MyNode" sadece CSS gradient ile yazılmış text. Profesyonel bir logo gerekiyor:

- SVG formatında vektörel logo
- Minimum 2 varyant: açık arka plan için, koyu arka plan için
- Favicon versiyonu (16x16, 32x32, 192x192)
- Sosyal medya profil fotoğrafı versiyonu

### 4.2 Favicon

Tarayıcı sekmesinde varsayılan boş ikon görünüyor. Eklenmesi gereken:

```html
<link rel="icon" type="image/svg+xml" href="/favicon.svg">
<link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png">
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
```

### 4.3 OG Image (Sosyal Medya Paylaşım Görseli)

Biri sitenizi LinkedIn'de veya WhatsApp'ta paylaştığında görünecek 1200x630px bir görsel hazırlanmalı.

### 4.4 Tutarlı İkonografi

Servis kartlarındaki SVG ikonlar generic. Her hizmetle daha doğrudan ilişkili, tutarlı bir ikon seti kullanılmalı.

---

## 5. Performans Eksiklikleri

### 5.1 Font Yükleme Optimizasyonu

3 ayrı Google Font ailesi dışarıdan yükleniyor (Exo 2, Rajdhani, IBM Plex Mono). Bu sayfa yüklenme süresini artırıyor.

- Font dosyalarını self-host edin (WOFF2 formatında).
- `font-display: swap` kullanın.
- Kritik fontları preload edin:

```html
<link rel="preload" href="/fonts/exo2.woff2" as="font" type="font/woff2" crossorigin>
```

### 5.2 Canvas Animasyonu Mobil Performansı

18 adet floating shape sürekli render ediliyor. Mobil cihazlarda:

- Shape sayısını azaltın (8-10).
- `requestAnimationFrame` yerine düşük fps moduna geçin.
- Veya mobilde canvas animasyonunu tamamen devre dışı bırakın.
- `prefers-reduced-motion` media query'sine saygı gösterin.

### 5.3 CSS/JS Minification

Tüm CSS ve JavaScript tek HTML dosyasında ve minify edilmemiş durumda.

- CSS'i ayrı dosyaya çıkarın ve minify edin.
- JavaScript'i ayrı dosyaya çıkarın ve minify edin.
- Veya build tool (Vite, Webpack) kullanarak otomatik bundle edin.

### 5.4 Lazy Loading

İleride eklenecek görseller için `loading="lazy"` attribute'ü kullanılmalı.

---

## 6. Güvenlik Eksiklikleri

### 6.1 SSL Sertifikası

Site henüz deploy edilmemiş ama yayına alındığında HTTPS zorunlu. Cloudflare, Let's Encrypt veya hosting sağlayıcınızın SSL'ini kullanın.

### 6.2 Security Headers

Sunucu tarafında aşağıdaki HTTP header'ları ayarlanmalı:

- `Content-Security-Policy`
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Strict-Transport-Security`
- `Referrer-Policy: strict-origin-when-cross-origin`

### 6.3 Form Güvenliği

- XSS koruması (input sanitization)
- CSRF token
- Rate limiting (spam formları engellemek için)
- Honeypot alanı veya reCAPTCHA

---

## 7. Hukuki / Yasal Eksiklikler

### 7.1 KVKK Aydınlatma Metni

Türkiye'de ticari web sitesi işletiyorsanız KVKK (6698 sayılı Kişisel Verilerin Korunması Kanunu) kapsamında:

- Aydınlatma metni sayfası (zorunlu)
- Kişisel veri işleme politikası
- Formda açık rıza checkbox'ı

### 7.2 Çerez Politikası

İleride analytics veya reklam pikseli eklerseniz:

- Çerez bildirimi (cookie banner)
- Çerez politikası sayfası
- Tercih yönetimi (kabul/red seçeneği)

### 7.3 Gizlilik Politikası

Standart bir gizlilik politikası sayfası oluşturulmalı.

### 7.4 Kullanım Koşulları

Site kullanım şartları sayfası eklenmeli.

### 7.5 Şirket Bilgileri

Footer'da veya ayrı bir sayfada: ticaret unvanı, vergi numarası, Mersis numarası, iletişim adresi, telefon numarası gibi bilgiler bulunmalı. Bunlar e-ticaret ve ticari site yönetmeliği gereği gereklidir.

---

## 8. Analytics ve İzleme Eksiklikleri

### 8.1 Web Analytics

Aşağıdakilerden en az biri entegre edilmeli:

- Google Analytics 4 (GA4)
- Microsoft Clarity (ücretsiz, ısı haritası ve oturum kaydı)
- Plausible veya Fathom (gizlilik odaklı alternatifler)

### 8.2 Google Search Console

Siteyi Google Search Console'a kaydedin:

- Sitemap gönderin
- Indexleme durumunu takip edin
- Arama performansını izleyin

### 8.3 Conversion Tracking

İletişim formunu göndermek bir "conversion" sayılmalı. GA4'te bunu event olarak tanımlayıp takip edin.

### 8.4 Hata İzleme

JavaScript hatalarını izlemek için Sentry veya benzeri bir servis entegre edin.

---

## 9. Hosting ve Altyapı Eksiklikleri

### 9.1 Domain

mynode.com veya mynode.com.tr gibi bir domain alınmalı. .io, .dev, .tech gibi alternatifler de düşünülebilir.

### 9.2 Hosting Seçimi

Statik site olduğu için en uygun seçenekler:

- **Vercel** — Ücretsiz tier, otomatik deploy, hızlı CDN
- **Netlify** — Benzer avantajlar, form handling dahil
- **Cloudflare Pages** — Ücretsiz, global CDN, hızlı
- **GitHub Pages** — Basit ve ücretsiz

### 9.3 CDN

Global erişim için CDN (Content Delivery Network) kullanılmalı. Vercel ve Cloudflare bunu otomatik sağlıyor.

### 9.4 Yedekleme

Kodun Git repository'de (GitHub/GitLab) tutulması yeterli yedekleme sağlar.

---

## 10. Erişilebilirlik (Accessibility) Eksiklikleri

### 10.1 ARIA Etiketleri

- Navigasyon: `<nav aria-label="Ana menü">`
- Hamburger menü: `aria-expanded="true/false"`, `aria-controls="navLinks"`
- CTA butonları: `aria-label` eklenmeli

### 10.2 Klavye Navigasyonu

- Tüm interaktif elementler Tab ile erişilebilir olmalı.
- Focus göstergesi (outline) görünür olmalı — şu an bazı yerlerde eksik.
- Skip to content linki eklenmeli.

### 10.3 Renk Kontrastı

Cyan (#00f0ff) koyu arka plan üzerinde yeterli kontrastı sağlıyor ancak gri tonlar (#8888a0, #4a4a60) yetersiz kalabilir. WCAG AA standardına uygunluk kontrol edilmeli.

### 10.4 Reduced Motion Desteği

Epilepsi veya hareket hassasiyeti olan kullanıcılar için:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## 11. Sosyal Medya ve Dış Bağlantılar

### 11.1 Sosyal Medya Linkleri

Footer'da veya nav'da sosyal medya ikonları eklenmeli:

- LinkedIn (kurumsal müşteriler için en önemli)
- GitHub (yazılım şirketi olarak kod göstermek güven verir)
- Twitter/X
- Instagram (opsiyonel)

### 11.2 Google Business Profile

Yerel SEO için Google Business Profile kaydı yapılmalı. "Isparta yazılım şirketi" aramasında haritada çıkmak için önemli.

---

## Öncelik Sıralaması

Yayına almadan önce mutlaka yapılması gerekenler (kritik):

1. Placeholder verileri düzeltmek veya kaldırmak
2. İletişim formunu çalışır hale getirmek
3. KVKK aydınlatma metni ve gizlilik politikası eklemek
4. Gerçek bir logo ve favicon eklemek
5. SSL sertifikası ile deploy etmek
6. Google Analytics entegre etmek
7. Dil kararı vermek (Türkçe/İngilizce)

İkinci aşamada yapılabilecekler:

8. SEO meta tag'lerini tamamlamak
9. Ayrı servis sayfaları oluşturmak
10. Blog bölümü eklemek
11. Performans optimizasyonları
12. Erişilebilirlik düzenlemeleri
13. Sosyal medya entegrasyonları
14. Google Search Console ve Business Profile kaydı

---

*Bu doküman MyNode web sitesinin mevcut durumuna göre hazırlanmıştır. Her madde tamamlandıkça işaretlenip güncellenebilir.*
