# Kütüphane Yönetim Sistemi

Modern arayüze sahip, API tabanlı geliştirilmiş bir Kütüphane Yönetim Sistemi projesidir.  
Bu proje, Bilgisayar Programcılığı bölümü “Bilgisayar Çalışmaları ve Proje” final ödevi kapsamında geliştirilmiştir.

---

# Proje Amacı

Bu projenin amacı:

- Kütüphane işlemlerini dijital ortama taşımak
- Kitap ve üye yönetimini kolaylaştırmak
- API mimarisi kullanarak frontend-backend haberleşmesini sağlamak
- Veritabanı ile veri kalıcılığı oluşturmak
- CRUD işlemlerini gerçek bir sistem üzerinde uygulamaktır.

---

# Kullanılan Teknolojiler

## Backend
- Python
- Flask
- Flask SQLAlchemy
- Flask CORS

## Frontend
- HTML5
- CSS3
- JavaScript

## Veritabanı
- PostgreSQL

## Grafik Sistemi
- Chart.js


## Gereksinimler

* Python 3.14
* PostgreSQL 17+
* Flask 3.1.3

## Kurulum

pip install -r requirements.txt

PostgreSQL üzerinde:

kutuphane_db

isimli veritabanı oluşturulmalıdır.

## Çalıştırma

cd backend

python app.py

Uygulama:

http://127.0.0.1:5000

adresinde çalışacaktır.


# Proje Yapısı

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
├── kutup.backup
└── README.md
  Kurulum Adımları
1. Projeyi İndir
git clone PROJE_LINKI

veya ZIP olarak indiriniz.

2. Backend Klasörüne Girin
cd backend
3. Virtual Environment Oluşturun
python -m venv venv
4. Virtual Environment Aktifleştirin
Windows
venv\Scripts\activate
5. Gerekli Paketleri Kurun
pip install -r requirements.txt
6. PostgreSQL Veritabanını Oluşturun

PostgreSQL üzerinde:

CREATE DATABASE kutuphane_db;

komutunu çalıştırın.

7. Veritabanı Bağlantısını Düzenleyin

app.py içerisindeki:

app.config['SQLALCHEMY_DATABASE_URI']

kısmını kendi PostgreSQL kullanıcı bilgileriniz ile güncelleyin.

Örnek:

postgresql://postgres:1234@localhost/kutuphane_db
8. Backend'i Başlatın
python app.py

Başarılı çalışırsa:

Running on http://127.0.0.1:5000

çıktısı görünür.

9. Frontend'i Açın

frontend/index.html

dosyasını tarayıcıda açın.

veya VS Code Live Server kullanın.

Giriş Sistemi

Sistem içerisinde rol tabanlı giriş sistemi bulunmaktadır.

Admin Yetkileri
Kitap ekleme
Kitap silme
Kitap güncelleme
Üye ekleme
Üye silme
Ödünç verme
Kitap teslim alma
Kullanıcı Yetkileri
Kitap görüntüleme
Kitap arama
Grafik görüntüleme

Özellikler

Kitap Yönetimi
Kitap ekleme
Kitap listeleme
Kitap güncelleme
Kitap silme
Kitap arama

Üye Yönetimi
Üye ekleme
Üye listeleme
Üye silme
Üye güncelleme

Ödünç Sistemi
Kitap ödünç verme
Kitap teslim alma
Stok kontrolü
Aktif işlem takibi

Dashboard
Toplam kitap sayısı
Toplam üye sayısı
Aktif ödünç sayısı
Stokta olmayan kitaplar
Grafik sistemi

Modern Arayüz
Dark Mode tasarım
Sidebar menü
Responsive yapı
Hover efektleri
Modern kart sistemi
Modal popup sistemi

API Endpointleri
Books
Method	Endpoint	Açıklama
GET	/api/books	Tüm kitapları getir
POST	/api/books	Yeni kitap ekle
PUT	/api/books/id	Kitap güncelle
DELETE	/api/books/id	Kitap sil

Members
Method	Endpoint	Açıklama
GET	/api/members	Tüm üyeleri getir
POST	/api/members	Yeni üye ekle
PUT	/api/members/id	Üye güncelle
DELETE	/api/members/id	Üye sil

Borrow Transactions
Method	Endpoint	Açıklama
GET	/api/borrows	Tüm ödünç işlemleri
POST	/api/borrows	Yeni ödünç işlemi
PUT	/api/borrows/id/return	Kitap teslim işlemi

Login
Method	Endpoint	Açıklama
POST	/api/login	Kullanıcı giriş işlemi

---Veritabanı Yapısı---

Projede PostgreSQL kullanılmaktadır.

Tablolar
books
id
title
author
category
stock
members
id
full_name
school_number
phone
email
borrow_transactions
id
member_id
book_id
borrow_date
return_date
status


---Hata Yönetimi---

Sistem içerisinde:

Boş alan kontrolü
Aynı okul numarası kontrolü
Stok kontrolü
Hatalı giriş kontrolü
HTTP status kodları
Validation işlemleri
JWT koruma
Render Template

uygulanmıştır.

------Ekran Görüntüleri---------

![Login](png/loginbp.png)
![Dashboard](png/adminbp.png)
![Dashboard](png/admi2nbp.png)
![Dashboard](png/admin3bp.png)
![Dashboard](png/admin4bp.png)
![Dashboard](png/kullanicibp.png)
![Dashboard](png/kullanici2bp.png)
![Endpoint](png/kitaplarendpoint.png)
![Endpoint](png/oduncendpoint_.png)
![Endpoint](png/uyelerendpoint_.png)

------------Endpointler-------------
##Books API

GET /api/books
http://127.0.0.1:5000/api/books

Kitap ekle
POST /api/books
http://127.0.0.1:5000/api/books

Kitap güncelle
PUT /api/books/<id>
http://127.0.0.1:5000/api/books/1

Kitap sil
DELETE /api/books/<id>
http://127.0.0.1:5000/api/books/1


##Members API

Tüm üyeleri getir
GET /api/members
http://127.0.0.1:5000/api/members

Üye ekle
POST /api/members
http://127.0.0.1:5000/api/members

Üye güncelle
PUT /api/members/<id>
http://127.0.0.1:5000/api/members/1

Üye sil
DELETE /api/members/<id>
http://127.0.0.1:5000/api/members/1

##Borrow API

Tüm ödünç işlemlerini getir
GET /api/borrows
http://127.0.0.1:5000/api/borrows

Yeni ödünç işlemi oluştur
POST /api/borrows
http://127.0.0.1:5000/api/borrows

Kitabı teslim et
PUT /api/borrows/<id>/return
http://127.0.0.1:5000/api/borrows/1/return

##Login API

Giriş yap
POST /api/login
http://127.0.0.1:5000/api/login

##Dashboards
http://127.0.0.1:5500/frontend/index.html





-------Geliştiriciler-------

Ad Soyad: İsmail Eyioğlu
Ad Soyad: Şerif Efe Yörük
Ad Soyad: Muhammet Ahmet Küçük

Bölüm: Bilgisayar Programcılığı

Ders: Bilgisayar Çalışmaları ve Proje

Yıl: 2026

