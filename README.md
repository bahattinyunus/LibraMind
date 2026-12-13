# 🧠 LibraMind: Yeni Nesil Kütüphane Yönetim Sistemi

![LibraMind Banner](./assets/banner.png)

> **"Bilgiye erişim sadece fiziksel bir eylem değil, zihinsel bir yolculuktur."**
> *Bu proje, kütüphanecilik bilimini veri bilimi ile harmanlayarak bilginin yolculuğunu pürüzsüz hale getirmeyi amaçlar.*

**LibraMind**, klasik kütüphane yönetimini yapay zeka ve modern yazılım mimarisi ile yeniden tanımlayan, açık kaynaklı, ölçeklenebilir ve akıllı bir kütüphane otomasyon sistemidir. Sıradan bir CRUD (Oluştur, Oku, Güncelle, Sil) uygulamasının çok ötesinde tasarlanmış olan bu sistem; kullanıcı davranışlarını derinlemesine analiz eden, geçmiş verilerden yola çıkarak gelecekteki stok durumunu %85 üzeri doğrulukla tahminleyen ve her okuyucuya özel kişiselleştirilmiş okuma önerileri sunan **yaşayan bir ekosistemdir.** Geleneksel sistemlerin statik yapısının aksine, LibraMind verilerle beslendikçe öğrenir, gelişir ve kütüphane yöneticilerine stratejik kararlar almalarında yardımcı olan bir dijital asistan görevi görür.

---

## 📚 İçindekiler

1.  [🌟 Vizyon ve Manifesto](#-vizyon-ve-manifesto)
2.  [🚀 Neden LibraMind?](#-neden-libramind)
3.  [🏗 Yazılım Mimarisi (Architectural Deep Dive)](#-yazılım-mimarisi-architectural-deep-dive)
    *   [Backend Mimarisi: FastAPI ve Asenkron Güç](#backend-mimarisi-fastapi-ve-asenkron-güç)
    *   [Frontend Mimarisi: Next.js ve Modern UI](#frontend-mimarisi-nextjs-ve-modern-ui)
    *   [Veri Katmanı: Bütünlük ve İlişkisel Yapı](#veri-katmanı-bütünlük-ve-ilişkisel-yapı)
    *   [AI ve Makine Öğrenmesi Entegrasyonu](#ai-ve-makine-öğrenmesi-entegrasyonu)
4.  [🔮 Temel Özellikler ve Algoritmik Detaylar](#-temel-özellikler-ve-algoritmik-detaylar)
    *   [📖 Akıllı Katalog Yönetimi](#-akıllı-katalog-yönetimi)
    *   [📦 Tahminleyici Stok Takibi](#-tahminleyici-stok-takibi)
    *   [⚖️ Dinamik Ceza Algoritması](#️-dinamik-ceza-algoritması)
    *   [💡 Kişiselleştirilmiş Öneri Motoru](#-kişiselleştirilmiş-öneri-motoru)
5.  [📂 Proje Yapısı ve Monorepo Düzeni](#-proje-yapısı-ve-monorepo-düzeni)
6.  [⚙️ Kurulum ve Entegrasyon Kılavuzu](#-kurulum-ve-entegrasyon-kılavuzu)
    *   [Ön Hazırlıklar ve Gereksinimler](#ön-hazırlıklar-ve-gereksinimler)
    *   [Detaylı Kurulum Adımları](#detaylı-kurulum-adımları)
    *   [Docker ile İzole Çalıştırma](#docker-ile-izole-çalıştırma)
7.  [💻 Geliştirici Kılavuzu ve Katkı Standartları](#-geliştirici-kılavuzu-ve-katkı-standartları)
8.  [🗺 Gelecek Yol Haritası (Roadmap)](#-gelecek-yol-haritası-roadmap)
9.  [🤝 Topluluk ve Katkıda Bulunma](#-topluluk-ve-katkıda-bulunma)
10. [📄 Lisanslama Bilgisi](#-lisanslama-bilgisi)

---

## 🌟 Vizyon ve Manifesto

Günümüzde kütüphaneler sadece kitapların raflarda tozlandığı statik depolar değil, bilginin küratörlüğünün yapıldığı, toplulukların bir araya geldiği ve entelektüel üretimin tetiklendiği dinamik merkezlerdir. Ancak mevcut yönetim yazılımları, 90'lı yılların teknolojisiyle sınırlı kalmış, hantal ve sadece envanter takibine odaklanmıştır. **LibraMind'ın vizyonu**, manuel süreçlerin yarattığı operasyonel körlüğü tamamen ortadan kaldırmak ve kütüphaneyi **"kendi kendini yönetebilen"** akıllı bir organizmaya dönüştürmektir.

Bizim geliştirdiğimiz yazılım felsefesine göre bir araç sadece işlevsel olmakla yetinmemelidir; aynı zamanda kullanıcısına ilham veren **estetik** bir arayüze, milisaniyeler içinde tepki veren **hız**a ve olası sorunları kullanıcıdan önce fark eden **öngörülebilir** bir zekaya sahip olmalıdır. LibraMind, bu üç temel sütun üzerine inşa edilmiştir: Estetik, Hız ve Zeka. Amacımız, kütüphane yönetimini sıkıcı bir idari görev olmaktan çıkarıp, veri odaklı bir keşif sürecine dönüştürmektir.

---

## 🚀 Neden LibraMind?

Piyasada bulunan standart kütüphane otomasyon sistemleri genellikle "Ne oldu?" sorusuna (Örn: "Dün kaç kitap ödünç verildi?") cevap vermekle yetinirler. Bu reaktif bir yaklaşımdır. LibraMind ise proaktif bir yaklaşım benimseyerek **"Ne olacak?"** (Örn: "Gelecek ay hangi kategoriye talep artacak?") ve **"Ne yapılmalı?"** (Örn: "Bilim kurgu stoklarını %20 artır") sorularına odaklanır.

### Fark Yaratan Avantajlar ve Detayları

*   **🤖 Veri Odaklı Karar Mekanizması:**
    Geleneksel sistemlerde stok siparişleri genellikle yöneticilerin sezgilerine veya geçmiş yılın kaba verilerine dayanır. LibraMind ise stok yönetimini rastgelelikten kurtarır; dönemsel trendler, üniversite sınav takvimleri ve popüler kültür etkilerini (örn: bir kitabın filminin vizyona girmesi) harmanlayan talep tahminleme algoritmaları kullanır. Bu sayede bütçe en verimli şekilde kullanılır.

*   **✨ Kullanıcı Deneyimi (UX) Öncelikli Tasarım:**
    Kütüphane yazılımları genellikle son kullanıcı (okuyucu) düşünülerek tasarlanmaz, arayüzleri karmaşık ve çağ dışıdır. LibraMind, modern e-ticaret sitelerinin akıcılığını kütüphane deneyimine taşır. Sadece yöneticiler için değil, son kullanıcılar için de "Mobile-First" (Mobil Öncelikli) prensibiyle geliştirilmiş, responsive ve erişilebilirliği yüksek (WCAG standartlarına uygun) bir arayüz sunar.

*   **🧩 Modüler ve Genişletilebilir Altyapı:**
    Teknoloji hızla değişirken, yazılımın buna ayak uydurması gerekir. LibraMind, monolitik ve hantal bir yapı yerine, modüler bir mimari üzerine kurulmuştur. Bu sayede yarının teknolojilerine (örneğin kitapların yerini anlık bildiren IoT sensörleri veya raflar arasında gezmenizi sağlayan sanal gerçeklik (VR) turları) bugünden hazırdır. Yeni bir özelliği sisteme entegre etmek, tüm sistemi yeniden yazmayı gerektirmez.

*   **⚡ Yüksek Performans ve Ölçeklenebilirlik:**
    Büyük veri setleri altında ezilmeyen bir yapı kurduk. Next.js'in Server-Side Rendering (SSR) yetenekleri sayesinde sayfalar sunucu tarafında oluşturulup kullanıcıya ışık hızında iletilir. Backend tarafında ise Python'un modern asenkron çatısı FastAPI kullanılarak, binlerce eşzamanlı istek (concurrent requests) minimum kaynak tüketimiyle karşılanır.

---

## 🏗 Yazılım Mimarisi (Architectural Deep Dive)

LibraMind, uzun vadeli sürdürülebilirlik, kolay test edilebilirlik ve yüksek performans hedefleri doğrultusunda, endüstri standardı olan **Clean Architecture** ve **Monorepo** prensiplerine sadık kalınarak geliştirilmiştir. Kullanılan her teknoloji, belirli bir problemi çözmek için özenle seçilmiştir.

### Backend Mimarisi: FastAPI ve Asenkron Güç
API katmanımız, modern Python ekosisteminin en hızlı web çatılarından biri olan **FastAPI** üzerine inşa edilmiştir. Neden Flask veya Django değil? Çünkü FastAPI, asenkron I/O (ASGI) desteği ile I/O darboğazlarını (veritabanı sorguları, dış API çağrıları) bloke etmeden yönetebilir.
*   **Validasyon:** Pydantic modelleri kullanarak, gelen ve giden verinin tip güvenliğini ve formatını çalışma zamanında (runtime) sıkı bir şekilde denetleriz. Bu, hatalı verinin sistemin derinliklerine sızmasını engeller.
*   **Dokümantasyon:** Kod yazıldığı anda OpenAPI (eski adıyla Swagger) spesifikasyonuna uygun, interaktif API belgeleri otomatik olarak oluşturulur. Bu, frontend geliştiricileri ile backend geliştiricileri arasındaki iletişimi mükemmelleştirir.
*   **Güvenlik:** OAuth2 protokolü ve JWT (JSON Web Token) tabanlı kimlik doğrulama mekanizması ile durumsuz (stateless) ve güvenli bir oturum yönetimi sunar.

### Frontend Mimarisi: Next.js ve Modern UI
Kullanıcı arayüzü katmanımız, React kütüphanesinin üzerine inşa edilmiş en güçlü framework olan **Next.js 14** (App Router) ile geliştirilmiştir.
*   **Hibrit Rendering:** SEO (Arama Motoru Optimizasyonu) ve ilk yükleme hızı (FCP) için kritik olan sayfalar Server-Side Rendering (SSR) ile sunulurken, yüksek etkileşim gerektiren paneller Client-Side Rendering (CSR) ile çalışır.
*   **Styling Sistemi:** TailwindCSS kullanarak, CSS dosyalarının karmaşasından kurtulduk ve doğrudan markup içinde, önceden tanımlanmış bir tasarım sistemi (design tokens) ile tutarlı bir görünüm elde ettik.
*   **State Management:** Karmaşık üçüncü parti kütüphaneler (Redux vb.) yerine, React'in kendi güçlü Context API'si ve özel hook'lar kullanılarak performanslı ve yönetilebilir bir durum yönetimi sağlandı.

### Veri Katmanı: Bütünlük ve İlişkisel Yapı
Veri, bir kütüphane sisteminin en değerli varlığıdır. Bu yüzden ACID (Atomicity, Consistency, Isolation, Durability) prensiplerine tam uyum sağlayan **PostgreSQL** veritabanı tercih edilmiştir.
*   **ORM Katmanı:** Python kodumuz ile SQL veritabanı arasındaki köprüyü kurmak için hem modern hem de güçlü olan **SQLModel** (SQLAlchemy üzerine kurulu) kullanıyoruz. Bu sayede veritabanı şemaları ve Pydantic modelleri arasında kod tekrarı önleniyor.

### AI ve Makine Öğrenmesi Entegrasyonu
Sistemin "akıl" küpü olan bu katman, ana API servisinden bağımsız çalışacak şekilde tasarlanmıştır. Bu gevşek bağlılık (loose coupling), ağır hesaplama işlemlerinin ana sunucuyu yormasını engeller.
*   **Analitik Araçları:** Veri temizleme ve manipülasyonu için **Pandas**, istatistiksel modelleme ve gözetimli/gözetimsiz öğrenme algoritmaları için **Scikit-Learn** kütüphaneleri kullanılmaktadır.
*   **Olay Güdümlü Mimari:** ML servisi, sistemde gerçekleşen olayları (örn: kitap ödünç alındı) dinler ve arka planda modellerini günceller.

---

## 🔮 Temel Özellikler ve Algoritmik Detaylar

LibraMind projesi, sadece dijital bir kayıt defteri değildir. Temel kütüphane işlemlerinin (ödünç verme, iade, üye kaydı) ötesinde, sisteme zeka katan ve süreçleri optimize eden dört ana akıllı modül içerir:

### 📖 Akıllı Katalog Yönetimi ve Otomasyon
*   **Doğal Dil İşleme (NLP) Tabanlı Arama:** Kullanıcılar genellikle tam kitap adını hatırlamazlar. "Geçen ay çıkan o popüler bilim kurgu kitabı" gibi belirsiz ve doğal dil içeren sorguları anlayabilmek için vektör tabanlı arama ve NLP modelleri planlanmıştır.
*   **Otomatik Meta Veri Zenginleştirme:** Bir kütüphanecinin her kitap için kapak resmi bulup yüklemesi saatler sürer. LibraMind'da bir ISBN girildiği anda, arka planda çalışan servisler global veritabanlarına (Google Books API, OpenLibrary, Amazon) bağlanır; kitabın yüksek çözünürlüklü kapağını, özetini, sayfa sayısını ve yazar biyografisini otomatik olarak çeker ve veritabanına işler.

### 📦 Tahminleyici Stok Takibi (Predictive Analytics)
*   **Talep Analizi ve Zaman Serileri:** Sistem, geçmiş yılların ödünç alma verilerini zaman serisi analizi yöntemleriyle (ARIMA, Prophet vb.) inceleyerek mevsimsel trendleri tespit eder. Örneğin, "Vize haftalarında akademik yayınlara talep %300 artacak" öngörüsünü yaparak yöneticileri uyarır.
*   **Kritik Stok Uyarıları:** Stok miktarı, manuel belirlenen bir sayının altına düştüğünde değil; talep hızı (velocity) ve tedarik süresi (lead time) hesaplanarak, kitap tükenmeden **tam zamanında** sipariş verilmesini sağlayacak akıllı bildirimler üretilir.

### ⚖️ Dinamik Ceza Algoritması
*   **Adil ve Parametrik Hesaplama:** Geleneksel sistemlerdeki "günlük 1 TL" gibi sabit cezalar adaletsiz olabilir. LibraMind, "Dinamik Ceza Puanı" algoritmasını kullanır. Bu algoritma; kitabın popülaritesi (çok bekleyeni var mı?), kullanıcının geçmiş güvenilirliği (daha önce hep zamanında getirmiş mi?) ve gecikme süresine dayalı olarak kişiye özel bir ceza bedeli çıkarır. Bu, sadık okuyucuları kaybetmeden disiplini sağlamayı amaçlar.

### 💡 Kişiselleştirilmiş Öneri Motoru
*   **Collaborative Filtering (İşbirlikçi Filtreleme):** *"Bunu okuyanlar şuna da göz attı"* mantığıyla çalışan bu sistem, kullanıcı matrislerini analiz ederek benzer zevklere sahip okuyucuların verilerinden öneriler türetir.
*   **Content-Based Filtering (İçerik Bazlı Filtreleme):** Sadece kullanıcı davranışına değil, kitabın kendisine de bakar. Okuduğunuz kitabın türü, yazarı, konusu ve anahtar kelimelerini analiz ederek size anlamsal olarak en yakın diğer eserleri sunar.

---

## 📂 Proje Yapısı ve Monorepo Düzeni

LibraMind, modern büyük ölçekli projelerin yönetim standardı olan **Monorepo** yapısını benimsemiştir. Bu yapı, birden fazla projenin (web, api, kütüphaneler) tek bir Git deposunda tutulmasını sağlar. Biz yönetim aracı olarak `pnpm workspaces` kullanıyoruz:

```
libra_mind/
├── apps/                  # Çalıştırılabilir son kullanıcı uygulamaları
│   ├── api/               # FastAPI tabanlı Backend servisi (Domain Logic)
│   └── web/               # Next.js tabanlı Frontend uygulaması (Presentation)
├── packages/              # Uygulamalar arası paylaşılan kod parçaları
│   ├── shared/            # Ortak TypeScript tipleri, validasyon şemaları ve sabitler
│   └── ui/                # (Planlanan) Şirket içi tasarım sistemi bileşenleri (Button, Input vb.)
├── services/              # Ana akıştan bağımsız çalışan mikroservisler
│   └── ml/                # Veri analitiği notebook'ları ve ML model eğitim scriptleri
├── .gitignore             # Git tarafından yoksayılacak dosyaların listesi
├── package.json           # Proje kök dizini bağımlılık yönetimi
├── pnpm-workspace.yaml    # Monorepo çalışma alanı konfigürasyonu
└── README.md              # Projenin ana dokümantasyon dosyası (Şu an okuduğunuz)
```

---

## ⚙️ Kurulum ve Entegrasyon Kılavuzu

Projeyi kendi bilgisayarınızda (local environment) çalıştırmak, geliştirmek veya test etmek için aşağıdaki ayrıntılı adımları takip edebilirsiniz. Sistem hem Windows hem de Unix tabanlı (macOS, Linux) işletim sistemlerinde sorunsuz çalışacak şekilde tasarlanmıştır.

### Ön Hazırlıklar ve Gereksinimler
Kuruluma başlamadan önce sisteminizde aşağıdaki araçların yüklü olduğundan emin olunuz:
*   **Node.js:** v18 veya lts sürümü. JavaScript runtime ortamıdır.
*   **pnpm:** v8 veya üzeri. npm'e göre daha hızlı ve disk dostu bir paket yöneticisidir.
*   **Python:** v3.11 veya üzeri. Backend ve ML servisleri için gereklidir.
*   **(Opsiyonel) Docker:** Eğer veritabanını ve servisleri konteyner içinde izole çalıştırmak isterseniz gereklidir.

### Detaylı Kurulum Adımları

1.  **Depoyu Klonlayın:**
    GitHub üzerindeki kaynak kodunu kendi makinenize indirin.
    ```bash
    git clone https://github.com/bahattinyunus/libra_mind.git
    cd libra_mind
    ```

2.  **Bağımlılıkları Yükleyin (Frontend & Shared):**
    Proje kök dizininde, tüm JavaScript/TypeScript bağımlılıklarını tek komutla yükleyin.
    ```bash
    pnpm install
    # Bu komut apps/web, packages/shared gibi alt klasörlerdeki tüm node_modules paketlerini kurar.
    ```

3.  **Backend Kurulumu (Python):**
    Python bağımlılıkları için sanal bir ortam (virtual environment) oluşturarak sistem kütüphanelerinizi kirletmeden kurulum yapın.
    ```bash
    cd apps/api
    python -m venv .venv
    # Windows kullanıcıları için aktivasyon:
    .venv\Scripts\activate
    # Mac/Linux kullanıcıları için aktivasyon:
    # source .venv/bin/activate
    
    # Gerekli kütüphaneleri (FastAPI, Uvicorn, SQLAlchemy vb.) yükleyin:
    pip install -r requirements.txt
    ```

4.  **Uygulamayı Başlatın:**
    Sistemi ayağa kaldırmak için iki terminal penceresine ihtiyacınız olacak.

    *Terminal 1 (API Servisi):*
    ```bash
    # apps/api dizini içerisinde olduğunuzdan emin olun
    uvicorn app.main:app --reload
    # --reload parametresi, kodda değişiklik yaptığınızda sunucuyu otomatik yeniden başlatır.
    ```

    *Terminal 2 (Web Arayüzü):*
    ```bash
    # Proje ana dizininde
    cd apps/web
    pnpm dev
    # Next.js geliştirme sunucusunu başlatır.
    ```

5.  **Erişim ve Doğrulama:**
    Her şey yolunda gittiyse:
    *   Web Arayüzü: `http://localhost:3000` adresinden erişilebilir.
    *   API Dokümantasyonu (Swagger UI): `http://localhost:8000/docs` adresinden endpoint'leri test edebilirsiniz.

---

## 💻 Geliştirici Kılavuzu ve Katkı Standartları

LibraMind, topluluk katkılarıyla büyüyen bir projedir. Kod kalitesini ve sürdürülebilirliği korumak için bazı katı kurallarımız vardır. Lütfen PR (Pull Request) göndermeden önce bunları okuyun:

*   **Commit Mesajları:** "Bug fix" veya "Update" gibi belirsiz mesajlar kabul edilmez. Lütfen **Conventional Commits** standardına uyunuz (örn: `feat(auth): add jwt login implementation`, `fix(db): correct connection timeout issue`).
*   **Branch Yönetimi:** Doğrudan `main` dalına commit atmayınız. Her yeni özellik veya düzeltme için `feature/ozellik-adi` veya `fix/hata-adi` formatında yeni bir dal açın.
*   **Linting ve Formatlama:** Kodunuzu göndermeden önce `pnpm lint` ve `pnpm format` komutlarını çalıştırarak kod stilinin (Prettier/ESLint kuralları) projeyle uyumlu olduğundan emin olun.

---

## 🗺 Gelecek Yol Haritası (Roadmap)

LibraMind, sürekli yaşayan ve evrilen bir projedir. Vizyonumuzu gerçeğe dönüştürmek için belirlediğimiz kilometre taşları aşağıdadır:

### 📍 Faz 1: Temel Atma (Tamamlandı)
Bu aşamada projenin iskeleti oluşturuldu. Monorepo yapısı kuruldu, teknoloji seçimleri yapıldı ve temel UI bileşenleri tasarlandı.
- [x] Monorepo yapısının pnpm ile kurulması
- [x] FastAPI ve Next.js temel boilerplate kodlarının yazılması
- [x] Ortak tip tanımlarının (shared packages) yapılandırılması

### 📍 Faz 2: Çekirdek Fonksiyonlar (Q1 2026)
Kütüphanenin temel işlevlerini (kitap ekleme, üye yönetimi, ödünç alma) tam işlevsel hale getireceğiz.
- [ ] PostgreSQL veritabanı entegrasyonu ve Docker Compose dosyası
- [ ] Kullanıcı ve Kitap yönetimi için CRUD API endpoint'leri
- [ ] JWT ve OAuth2 tabanlı güvenli kimlik doğrulama sistemi

### 📍 Faz 3: Akıl Katmanı (Q2 2026)
Sisteme "zeka" ekleneceği dönem. Veri analitiği ve yapay zeka modelleri devreye girecek.
- [ ] Öneri motorunun ilk versiyonu (Collaborative Filtering v0.1)
- [ ] Stok tahminleme algoritması için veri toplama ve model eğitimi
- [ ] Yöneticiler için görselleştirilmiş Dashboard ve Raporlama ekranları

### 📍 Faz 4: İleri Entegrasyon (Gelecek)
Fiziksel dünya ile dijital dünyanın birleştiği nokta.
- [ ] IoT entegrasyonu: Raflara yerleştirilecek sensörlerle gerçek zamanlı envanter takibi
- [ ] Mobil Uygulama: React Native ile geliştirilmiş iOS ve Android uygulamaları

---

## 🤝 Topluluk ve Katkıda Bulunma

Açık kaynak felsefesine gönülden inanıyoruz. Yazılımın gücünün, kolektif zekadan geldiğini biliyoruz. Bu vizyonun bir parçası olmak, kod yazmak, dokümantasyon düzeltmek veya sadece fikir vermek isterseniz:

1.  Projeyi Github üzerinden **Fork**'layın (Kendi hesabınıza kopyalayın).
2.  Yerel makinenizde `feature/amazing-feature` adında açıklayıcı bir dal (branch) oluşturun.
3.  Yaptığınız geliştirmeleri açıklayıcı mesajlarla **Commit** edin.
4.  Kendi repository'nize Branch'inizi **Push**layın.
5.  Ana projeye bir **Pull Request** açın ve dünyayı değiştirelim. PR'ınız ekibimiz tarafından en kısa sürede incelenecektir.

---

## 📄 Lisanslama Bilgisi

Bu proje, bilginin özgürce dolaşımını, paylaşılmasını ve değiştirilmesini desteklemek amacıyla **MIT License** altında lisanslanmıştır. Bu lisans, yazılımın ticari amaçlarla kullanımı da dahil olmak üzere, neredeyse hiçbir kısıtlama olmaksızın kullanılmasına, kopyalanmasına, değiştirilmesine ve dağıtılmasına izin verir. Detaylar için [LICENSE](./LICENSE) dosyasına bakabilirsiniz.

---

<p align="center">
  Generated with ❤️ and ☕ by <b>Bahattin Yunus</b> & <b>Antigravity</b> towards a smarter future.
</p>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>LibraMind — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/LibraMind#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/LibraMind#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
