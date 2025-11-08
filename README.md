##README
index.html
# Yeşil Dünya Fidanlık - Web Sitesi

Bu proje, "Yeşil Dünya Fidanlık" adında bir fidanlık ve bitki satış merkezi için oluşturulmuş, duyarlı (responsive) ve modern bir kurumsal web sitesi/tanıtım sayfasıdır.

-----

## 🇹🇷 Türkçe

### 📝 Proje Açıklaması

Bu proje, HTML, CSS ve JavaScript kullanılarak sıfırdan oluşturulmuş **statik bir web sitesidir**. Tüm kodlar (HTML yapısı, CSS stilleri ve JavaScript fonksiyonları) tek bir `index.html` dosyasında toplanmıştır.

Sitenin amacı, fidanlığın hizmetlerini, ürünlerini ve iletişim bilgilerini ziyaretçilere şık ve kullanıcı dostu bir arayüzle sunmaktır.

### ✨ Temel Özellikler

  * **Duyarlı Tasarım (Responsive):** Site, mobil cihazlarda, tabletlerde ve masaüstü bilgisayarlarda düzgün görüntülenmesi için `@media` sorguları kullanılarak tam duyarlı hale getirilmiştir.
  * **Tek Sayfa (Single Page) Arayüzü:** Tüm bölümler (Ana Sayfa, Ürünler, Hakkımızda, İletişim) tek bir sayfada yer alır.
  * **JavaScript Etkileşimleri:**
      * Mobil cihazlar için açılır-kapanır "hamburger" menü.
      * Menü linklerine tıklandığında ilgili bölüme **yumuşak kaydırma (smooth scroll)**.
      * Sayfa kaydırıldığında 300 piksel sonra beliren **"Yukarı Çık" (Scroll to Top)** butonu.
      * **IntersectionObserver API:** `feature-card` ve `product-card` gibi öğeler ekrana geldiğinde "fadeInUp" animasyonunu tetikleyerek dinamik bir giriş efekti sağlar.
      * Basit client-side (istemci taraflı) form ve buton uyar (alert) fonksiyonları.
  * **Modern CSS:**
      * Görsel çekicilik için `linear-gradient` (doğrusal geçiş) kullanımı.
      * `box-shadow` ve `border-radius` ile modern kart tasarımları.
      * `transition` ve `transform` ile pürüzsüz "hover" (üzerine gelme) efektleri.
      * `keyframes` (shimmer, fadeInUp) ile özel animasyonlar.

### 🛠️ Kullanılan Teknolojiler

  * **HTML5:** Sayfanın semantik (anlamsal) yapısı.
  * **CSS3 (Dahili):** Tüm stil kodları, animasyonlar ve duyarlı tasarım için `<style>` etiketi içinde `index.html` dosyasına dahil edilmiştir.
  * **Vanilla JavaScript (Dahili):** Hiçbir harici kütüphane (jQuery, Bootstrap.js vb.) kullanılmadan, modern JavaScript ile `<script>` etiketi içinde tüm etkileşimler sağlanmıştır.

### 🚀 Nasıl Çalıştırılır?

Bu proje statik bir site olduğu için herhangi bir sunucuya veya derleme işlemine ihtiyaç duymaz.

1.  Bu repoyu bilgisayarınıza klonlayın:
    ```bash
    git clone [REPO_URL]
    ```
2.  Proje klasörüne gidin.
3.  `index.html` dosyasına çift tıklayarak herhangi bir modern web tarayıcısında (Chrome, Firefox, Edge vb.) açın.

-----

## 🇬🇧 English

### 📝 Project Description

This project is a **static website** built from scratch using HTML, CSS, and JavaScript. It serves as a modern, responsive landing page for a plant nursery called "Yeşil Dünya Fidanlık" (Green World Nursery). All code—structure, styling, and logic—is contained within a single `index.html` file.

The goal of the site is to present the nursery's services, products, and contact information through a clean, stylish, and user-friendly interface.

### ✨ Key Features

  * **Responsive Design:** The site is fully responsive, using `@media` queries to ensure it displays correctly on mobile devices, tablets, and desktops.
  * **Single Page Interface:** All sections (Home, Products, About, Contact) are located on a single page for easy navigation.
  * **JavaScript Interactivity:**
      * A functional "hamburger" menu for mobile navigation.
      * **Smooth scrolling** when navigation links are clicked.
      * A **"Scroll to Top" button** that appears after 300px of scrolling.
      * **IntersectionObserver API:** Used to trigger a "fadeInUp" animation for elements like `.feature-card` and `.product-card` as they enter the viewport.
      * Simple client-side form and button alert functionalities.
  * **Modern CSS:**
      * Use of `linear-gradient` for visually appealing backgrounds.
      * Modern card designs using `box-shadow` and `border-radius`.
      * Smooth hover effects using `transition` and `transform`.
      * Custom animations (`keyframes` for shimmer and fadeInUp).

### 🛠️ Technologies Used

  * **HTML5:** For the semantic structure of the page.
  * **CSS3 (Internal):** All styling, animations, and responsive design rules are embedded within the `index.html` file inside `<style>` tags.
  * **Vanilla JavaScript (Internal):** All interactivity is powered by modern, plain JavaScript, with no external libraries (like jQuery or Bootstrap.js). The code is included inside `<script>` tags.

### 🚀 How to Run

As this is a static project, it does not require a server or any build steps.

1.  Clone this repository to your local machine:
    ```bash
    git clone [REPO_URL]
    ```
2.  Navigate to the project directory.
3.  Simply double-click the `index.html` file to open it in any modern web browser (e.g., Chrome, Firefox, Edge).
   ____________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________

index2.html
# GreenLife - Fidanlık & Bahçe Çözümleri Web Sitesi

Bu proje, "GreenLife" adında premium fidanlık ve bahçe çözümleri sunan bir işletme için oluşturulmuş, modern, duyarlı (responsive) ve tek sayfalık (single-page) bir kurumsal tanıtım sayfasıdır.

-----

## 🇹🇷 Türkçe

### 📝 Proje Açıklaması

Bu proje, **HTML**, **CSS** ve (hedeflenen) **JavaScript** kullanılarak oluşturulmuş statik bir web sitesidir. Tüm kodlar (HTML yapısı, CSS stilleri) tek bir `index2.html` dosyası içinde yer almaktadır.

Site, premium bir görünüm sunmayı, hizmetleri ve ürünleri profesyonel bir şekilde sergilemeyi amaçlar.

### ✨ Temel Özellikler

  * **Modern & Profesyonel Tasarım:** Saydam (blur) navigasyon çubuğu (`backdrop-filter`), `linear-gradient` renk geçişleri, `box-shadow` ile yaratılan derinlik ve modern kart (card) tasarımları.
  * **Duyarlı Tasarım (Responsive):** `@media` sorguları kullanılarak, sitenin mobil, tablet ve masaüstü cihazlarda sorunsuz görüntülenmesi sağlanmıştır.
  * **Tek Sayfa (Single Page) Arayüzü:** Tüm ana bölümler (`Ana Sayfa`, `Hizmetler`, `Ürünler`, `İletişim`) tek bir sayfada yer alır ve navigasyon, sayfa içi yönlendirme yapar.
  * **CSS Animasyonları & Etkileşimler:**
      * Navigasyon linklerinin üzerine gelindiğinde (hover) beliren alt çizgi efekti.
      * Butonlar ve kartlar için `transform: translateY` ile pürüzsüz geçiş (transition) animasyonları.
      * Hizmet kartlarının üzerine gelindiğinde beliren üst çizgi ve gölge efekti.
  * **Kaydırma (Scroll) Animasyonları:** HTML'e eklenen `animate-on-scroll` ve `fade-in` sınıfları, sayfa kaydırıldıkça öğelerin (JavaScript ile tetiklenmek üzere) ekrana animasyonla gelmesi için tasarlanmıştır.
  * **İkon Kullanımı:** Hizmet ve ürünleri görselleştirmek için `Font Awesome` kütüphanesi (CDN üzerinden) kullanılmıştır.

### 🛠️ Kullanılan Teknolojiler

  * **HTML5:** Sayfanın semantik (anlamsal) yapısı.
  * **CSS3 (Dahili):** Tüm stil kodları, animasyonlar ve duyarlı tasarım kuralları `<style>` etiketi içinde `index2.html` dosyasına dahil edilmiştir.
  * **Vanilla JavaScript (Dahili):** Sayfa içi animasyonları ve potansiyel diğer etkileşimleri yönetmek için (kod dosyasının sonuna eklenmesi hedeflenen) script'ler.
  * **Font Awesome:** İkonlar için (CDN).

### 🚀 Nasıl Çalıştırılır?

Bu proje statik bir site olduğu için herhangi bir sunucuya veya derleme işlemine ihtiyaç duymaz.

1.  Bu repoyu bilgisayarınıza klonlayın:
    ```bash
    git clone [REPO_URL]
    ```
2.  Proje klasörüne gidin.
3.  `index2.html` dosyasına çift tıklayarak herhangi bir modern web tarayıcısında (Chrome, Firefox, Edge vb.) açın.

-----

## 🇬🇧 English (EN)

### 📝 Project Description

This is a modern, responsive, single-page corporate landing page project for "GreenLife," a premium nursery and garden solutions business.

### ✨ Key Features

  * **Modern & Professional Design:** Features a blurred navigation bar (`backdrop-filter`), `linear-gradient` color transitions, depth effects using `box-shadow`, and modern card designs.
  * **Responsive Design:** Fully responsive layout using `@media` queries to ensure a seamless experience on mobile, tablet, and desktop devices.
  * **Single Page Interface:** All main sections (`Home`, `Services`, `Products`, `Contact`) are on one page, with the navigation bar linking to in-page anchors.
  * **CSS Animations & Interactions:**
      * An underline effect appears on navigation links upon hover.
      * Smooth transition animations (`transform: translateY`) for buttons and cards.
      * A top-border and shadow effect appears on service cards on hover.
  * **Scroll Animations:** The HTML includes `animate-on-scroll` and `fade-in` classes, designed to be triggered by JavaScript (via IntersectionObserver, etc.) to animate elements as they enter the viewport.
  * **Iconography:** Uses `Font Awesome` (via CDN) to visually enhance service and product sections.

### 🛠️ Technologies Used

  * **HTML5:** For the semantic structure of the page.
  * **CSS3 (Internal):** All styling, animations, and responsive design rules are embedded within the `index2.html` file inside `<style>` tags.
  * **Vanilla JavaScript (Internal):** Intended for managing scroll animations and other interactions (via a `<script>` tag at the end of the file).
  * **Font Awesome:** For icons (via CDN).

### 🚀 How to Run

As this is a static project, it does not require a server or any build steps.

1.  Clone this repository to your local machine:
    ```bash
    git clone [REPO_URL]
    ```
2.  Navigate to the project directory.
3.  Simply double-click the `index2.html` file to open it in any modern web browser (e.g., Chrome, Firefox, Edge).
