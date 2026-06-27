# 📅 Sınav Planlama Sistemi

Sınav Planlama Sistemi; eğitim kurumlarında gerçekleştirilen sınavların takvimlerini, gözetmen dağılımlarını ve salon kapasitelerini optimize ederek uçtan uca yöneten web tabanlı bir otomasyon platformudur.

## 🚀 Kullanılan Teknolojiler

*   **Frontend (Arayüz):** HTML5, CSS3, JavaScript (app.js)
*   **Backend (Arka Plan):** Python (main.py, planlama.py)
*   **Veri Tabanı:** SQL / Gelişmiş İlişkisel Veri Tabanı Mimarisi

## 🛠️ Öne Çıkan Teknik Özellikler

Sistem, veri bütünlüğünü ve optimizasyonu en üst düzeyde tutmak amacıyla gelişmiş veri tabanı programlama teknikleri üzerine inşa edilmiştir:

*   **Otomatik Planlama:** Sınav takvimlerini, salon doluluk oranlarını ve gözetmen eşleşmelerini otomatik olarak dağıtan backend algoritmaları barındırır.
*   **Saklı Yordamlar & Tetikleyiciler (Stored Procedures & Triggers):** Veri ekleme, güncelleme ve silme süreçlerinde otomasyonu sağlamak ve manuel hataları engellemek için tetikleyiciler ile optimize edilmiş saklı yordamlar kullanılmıştır.
*   **Özelleştirilmiş SQL Fonksiyonları & Görünümler (Functions & Views):** Karmaşık sorguların performansını artırmak, raporlama ekranlarını hızlandırmak ve dinamik veri analizi sunmak için özel yapılar kurgulanmıştır.
*   **Veri Tabanı Güvenliği & Yedekleme (Security & Backup):** Yetkilendirme protokolleri ve sistem güvenliğini sağlayan rollerin yanı sıra otomatik yedekleme (backup) prosedürleri entegre edilmiştir.

## 📁 Proje Yapısı

```text
sinav-planlama-sistemi/
├── frontend/             # Kullanıcı arayüzü dosyaları
│   ├── index.html        # Ana sayfa yapısı
│   ├── style.css         # Sayfa tasarımları ve responsive düzenler
│   └── app.js            # Frontend dinamikleri ve API tüketimi
├── sql_scripts/          # Gelişmiş veri tabanı betikleri
│   ├── 01_create_tables.sql
│   ├── 02_insert_real_data.sql
│   ├── 03_views.sql
│   ├── 04_functions.sql
│   ├── 05_stored_procedures.sql
│   ├── 06_triggers.sql
│   ├── 07_security.sql
│   ├── 08_backup_procedure.sql
│   └── 09_test_queries.sql
├── main.py               # Uygulama ana giriş noktası
├── planlama.py           # Planlama optimizasyon mekanizması
└── sql_service.py        # Veri tabanı bağlantı ve servis katmanı
