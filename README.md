# 🎯 PHP MVC CMS - İçerik Yönetim Sistemi

OOP (Object-Oriented Programming) ve MVC (Model-View-Controller) mimarisi kullanılarak geliştirilmiş profesyonel bir içerik yönetim sistemi.

## ✨ Özellikler

- ✅ **MVC Mimarisi**: Temiz ve organize kod yapısı
- ✅ **OOP Tasarım**: Nesne yönelimli programlama
- ✅ **Sayfa Yönetimi**: CRUD işlemleri (Oluştur, Oku, Güncelle, Sil)
- ✅ **Menü Yönetimi**: Dinamik menü sistemi
- ✅ **Ayarlar Yönetimi**: Site ayarları yönetimi
- ✅ **Admin Paneli**: Kullanıcı dostu yönetim paneli
- ✅ **Frontend**: Modern ve responsive tasarım
- ✅ **SQLite Veritabanı**: Hafif ve taşınabilir veritabanı
- ✅ **URL Routing**: Temiz URL yapısı
- ✅ **Autoloader**: Otomatik sınıf yükleme

## 📋 Gereksinimler

- PHP 7.0 veya üzeri
- SQLite desteği
- Web sunucusu (Apache, Nginx, veya PHP built-in server)

## 🚀 Kurulum

1. Projeyi klonlayın veya indirin:
```bash
git clone <repository-url>
cd php-cms
```

2. PHP built-in sunucusu ile çalıştırın:
```bash
php -S localhost:8000 -t public
```

3. Tarayıcınızda açın:
```
http://localhost:8000
```

## 📁 Proje Yapısı

```
php-cms/
├── app/
│   ├── Controllers/          # Controller sınıfları
│   │   ├── AdminController.php
│   │   ├── MenuController.php
│   │   ├── PageController.php
│   │   └── SettingController.php
│   ├── Models/               # Model sınıfları
│   │   ├── Menu.php
│   │   ├── Page.php
│   │   └── Setting.php
│   ├── Views/                # View dosyaları
│   │   ├── admin/            # Admin panel görünümleri
│   │   └── frontend/         # Frontend görünümleri
│   └── Core/                 # Çekirdek sınıflar
│       ├── Autoloader.php
│       ├── BaseController.php
│       ├── BaseModel.php
│       ├── Database.php
│       └── Router.php
├── config/                   # Yapılandırma dosyaları
│   ├── config.php
│   └── database.php
├── data/                     # Veritabanı dosyası
│   └── database.sqlite
├── public/                   # Public dosyalar
│   ├── css/
│   │   ├── style.css
│   │   └── admin.css
│   ├── js/
│   └── index.php            # Ana giriş noktası
├── .htaccess                # Apache yönlendirme
└── README.md
```

## 🏗️ Mimari Yapı

### MVC Pattern

- **Model**: Veri işlemleri ve veritabanı etkileşimi
- **View**: Kullanıcı arayüzü ve görünüm dosyaları
- **Controller**: İş mantığı ve Model-View arası köprü

### Core Classes

- **Router**: URL routing ve yönlendirme
- **Database**: Veritabanı bağlantısı ve sorgular
- **BaseController**: Controller temel sınıfı
- **BaseModel**: Model temel sınıfı
- **Autoloader**: Otomatik sınıf yükleme

## 🛠️ Kullanım

### Admin Paneli

1. Tarayıcıda `/admin` adresine gidin
2. Dashboard'da genel istatistikleri görüntüleyin
3. Sayfalar, Menüler ve Ayarlar bölümlerini yönetin

### Sayfa Yönetimi

- **Sayfa Ekleme**: `/admin/pages/create`
- **Sayfa Düzenleme**: `/admin/pages/{id}/edit`
- **Sayfa Silme**: Admin panelinden silme işlemi

### Menü Yönetimi

- **Menü Ekleme**: `/admin/menus` sayfasından
- **Menü Sıralama**: Sort order ile kontrol
- **Menü Durumu**: Aktif/Pasif olarak ayarlama

### Ayarlar

- **Site Başlığı**: `/admin/settings`
- **Site Açıklaması**: SEO için
- **Anahtar Kelimeler**: Meta keywords

## 📝 Route Yapısı

### Frontend Routes
- `GET /` - Ana sayfa
- `GET /page/{slug}` - Sayfa detay

### Admin Routes
- `GET /admin` - Dashboard
- `GET /admin/pages` - Sayfa listesi
- `GET /admin/pages/create` - Sayfa oluşturma
- `POST /admin/pages/store` - Sayfa kaydetme
- `GET /admin/pages/{id}/edit` - Sayfa düzenleme
- `POST /admin/pages/{id}/update` - Sayfa güncelleme
- `POST /admin/pages/{id}/delete` - Sayfa silme
- `GET /admin/menus` - Menü yönetimi
- `GET /admin/settings` - Ayarlar

## 🔧 Özelleştirme

### Yeni Model Ekleme

1. `app/Models/` klasörüne yeni model sınıfı ekleyin
2. `BaseModel` sınıfından türetin
3. `$table` özelliğini tanımlayın

### Yeni Controller Ekleme

1. `app/Controllers/` klasörüne yeni controller ekleyin
2. `BaseController` sınıfından türetin
3. `Router.php` dosyasına route'ları ekleyin

### Yeni View Ekleme

1. `app/Views/` klasörüne view dosyası ekleyin
2. Controller'dan `$this->view()` metodunu kullanın

## 🔒 Güvenlik

- XSS koruması için `htmlspecialchars()` kullanılmıştır
- SQL injection koruması için PDO prepared statements
- Form validasyonu
- Üretim ortamında ek güvenlik önlemleri alınmalıdır

## 📄 Lisans

Bu proje açık kaynaklıdır ve özgürce kullanılabilir.

## 🤝 Katkıda Bulunma

Katkılarınızı bekliyoruz! Pull request göndermekten çekinmeyin.

## 🚧 Gelecek Özellikler

- [ ] Kullanıcı girişi ve yetkilendirme
- [ ] Medya yönetimi
- [ ] WYSIWYG editör
- [ ] Çoklu dil desteği
- [ ] Tema sistemi
- [ ] Eklenti sistemi
- [ ] API endpoints

---

⭐ Beğendiyseniz yıldız vermeyi unutmayın!

