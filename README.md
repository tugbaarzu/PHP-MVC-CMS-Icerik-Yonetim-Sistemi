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


