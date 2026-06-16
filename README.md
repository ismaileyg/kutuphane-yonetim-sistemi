#  Kütüphane Yönetim Sistemi

Modern arayüze sahip, API tabanlı geliştirilmiş bir **Kütüphane Yönetim Sistemi** projesidir.

Bu proje, **Bilgisayar Programcılığı** bölümü **Bilgisayar Çalışmaları ve Proje** dersi final ödevi kapsamında geliştirilmiştir.

---

##  Proje Amacı

Bu projenin amacı;

* Kütüphane işlemlerini dijital ortama taşımak
* Kitap ve üye yönetimini kolaylaştırmak
* API mimarisi kullanarak Frontend-Backend haberleşmesini sağlamak
* Veritabanı ile veri kalıcılığı oluşturmak
* CRUD işlemlerini gerçek bir sistem üzerinde uygulamak

---

## Kullanılan Teknolojiler

### Backend

* Python 3.12+
* Flask
* Flask SQLAlchemy
* Flask CORS
* Flask JWT Extended (JWT Authentication)
* Jinja2 Render Template

### Frontend

* HTML5
* CSS3
* JavaScript

### Veritabanı

* PostgreSQL

### Grafik Sistemi

* Chart.js

---

##  Kimlik Doğrulama ve Yetkilendirme

Sistem içerisinde JWT (JSON Web Token) tabanlı giriş sistemi bulunmaktadır.

### Admin Yetkileri

* Kitap ekleme
* Kitap silme
* Kitap güncelleme
* Üye ekleme
* Üye silme
* Ödünç verme
* Kitap teslim alma

### Kullanıcı Yetkileri

* Kitap görüntüleme
* Kitap arama
* Grafik görüntüleme

---

##  Özellikler

### Kitap Yönetimi

* Kitap ekleme
* Kitap listeleme
* Kitap güncelleme
* Kitap silme
* Kitap arama

###  Üye Yönetimi

* Üye ekleme
* Üye listeleme
* Üye güncelleme
* Üye silme

###  Ödünç Sistemi

* Kitap ödünç verme
* Kitap teslim alma
* Stok kontrolü
* Aktif işlem takibi

###  Dashboard

* Toplam kitap sayısı
* Toplam üye sayısı
* Aktif ödünç sayısı
* Stokta olmayan kitaplar
* Grafik sistemi

###  Modern Arayüz

* Dark Mode tasarım
* Sidebar menü
* Responsive yapı
* Hover efektleri
* Modern kart sistemi
* Modal popup sistemi

---

##  Proje Yapısı

```bash
kutuphane-yonetim-sistemi/
│
├── backend/
│   ├── app.py
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── png/
│   └── ekran_goruntuleri
│
├── kutup.backup
└── README.md
```

---

##  Gereksinimler

* Python 3.12+
* PostgreSQL 17+
* Flask 3+

---

##  Kurulum

### 1. Projeyi Klonlayın

```bash
git clone REPOSITORY_LINKI
```

veya ZIP olarak indiriniz.

### 2. Backend klasörüne girin

```bash
cd backend
```

### 3. Sanal ortam oluşturun

```bash
python -m venv venv
```

### 4. Sanal ortamı aktifleştirin

Windows:

```bash
venv\Scripts\activate
```

### 5. Gerekli paketleri kurun

```bash
pip install -r requirements.txt
```

### 6. PostgreSQL Veritabanını Oluşturun

```sql
CREATE DATABASE kutuphane_db;
```

### 7. Veritabanı bağlantısını düzenleyin

`app.py` içerisindeki:

```python
app.config['SQLALCHEMY_DATABASE_URI']
```

kısmını kendi PostgreSQL bilgileriniz ile güncelleyin.

Örnek:

```text
postgresql://postgres:1234@localhost/kutuphane_db
```

---

##  Uygulamayı Çalıştırma

Backend klasöründe:

```bash
python app.py
```

Başarılı çalışırsa:

```text
Running on http://127.0.0.1:5000
```

çıktısı görünür.

Frontend için:

```text
frontend/index.html
```

dosyasını tarayıcıda açın veya VS Code Live Server kullanın.

---

##  API Endpointleri

### Books API

| Method | Endpoint        | Açıklama            |
| ------ | --------------- | ------------------- |
| GET    | /api/books      | Tüm kitapları getir |
| POST   | /api/books      | Yeni kitap ekle     |
| PUT    | /api/books/<id> | Kitap güncelle      |
| DELETE | /api/books/<id> | Kitap sil           |

### Members API

| Method | Endpoint          | Açıklama          |
| ------ | ----------------- | ----------------- |
| GET    | /api/members      | Tüm üyeleri getir |
| POST   | /api/members      | Yeni üye ekle     |
| PUT    | /api/members/<id> | Üye güncelle      |
| DELETE | /api/members/<id> | Üye sil           |

### Borrow API

| Method | Endpoint                 | Açıklama            |
| ------ | ------------------------ | ------------------- |
| GET    | /api/borrows             | Tüm ödünç işlemleri |
| POST   | /api/borrows             | Yeni ödünç işlemi   |
| PUT    | /api/borrows/<id>/return | Kitap teslim işlemi |

### Login API

| Method | Endpoint   | Açıklama               |
| ------ | ---------- | ---------------------- |
| POST   | /api/login | Kullanıcı giriş işlemi |

---

## 🗄 Veritabanı Yapısı

### books

* id
* title
* author
* category
* stock

### members

* id
* full_name
* school_number
* phone
* email

### borrow_transactions

* id
* member_id
* book_id
* borrow_date
* return_date
* status

---

## 🛡 Hata Yönetimi

* Boş alan kontrolü
* Aynı okul numarası kontrolü
* Stok kontrolü
* Hatalı giriş kontrolü
* HTTP Status Code kullanımı
* Validation işlemleri
* JWT koruma
* Render Template desteği

---

## 📷 Ekran Görüntüleri

![Login](png/loginbp.png)

![Dashboard](png/adminbp.png)

![Dashboard](png/admi2nbp.png)

![Dashboard](png/admin3bp.png)

![Dashboard](png/admin4bp.png)

![Kullanıcı](png/kullanicibp.png)

![Kullanıcı](png/kullanici2bp.png)

---

## 👨‍💻 Geliştiriciler

* İsmail Eyioğlu
* Şerif Efe Yörük
* Muhammet Ahmet Küçük

**Bölüm:** Bilgisayar Programcılığı
**Ders:** Bilgisayar Çalışmaları ve Proje
**Yıl:** 2026
