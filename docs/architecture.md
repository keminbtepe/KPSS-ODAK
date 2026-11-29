# ⚙️ KPSSODAK teknik bakış

[← Uygulama tanıtımına dön](../README.md)

Bu sayfa portföy ziyaretçilerine ürünün genel teknik mimarisini anlatır. Kaynak kodu, özel proje belgeleri, üretim ayarları ve kurulum adımları paylaşılmaz.

## 🧩 Bir ürün, birbirini tamamlayan üç deneyim

📱 **Mobil uygulama**, adayın soru çözme, deneme, harita, kalemle not alma ve ilerleme takibi alanıdır.

🖥️ **Web yönetim paneli**, bu deneyimi besleyen içerik, rol ve operasyon yönetimini sağlar.

🌐 **Tanıtım sitesi**, ürünü, SSS ve yasal bilgi sayfalarını ziyaretçiye sunar.

Mobil uygulama, yönetim paneli ve tanıtım sitesi aynı sunucuyla iletişim kurar. İçerik, değerlendirme, rol yetkileri ve erişim kuralları böylece ortak bir temelde yönetilir.

## 🛠️ Teknoloji tercihleri

| Alan | Ne işe yarar | Kullanılan teknoloji |
| --- | --- | --- |
| 📱 **Mobil uygulama** | Tek kod tabanından iPhone ve Android uygulaması | React Native, Expo, TypeScript, Zustand, Reanimated |
| 🖥️ **Yönetim paneli ve tanıtım sitesi** | Tarayıcıda çalışan yönetim arayüzü ve tanıtım sitesi | React 19, Vite, TypeScript, Tailwind CSS |
| 🧠 **Sunucu servisleri** | Soru, deneme, puan, rol ve üyelik kurallarını yürüten ortak sunucu | .NET 9, ASP.NET Core Web API, C#, Entity Framework Core |
| 🗄️ **Veritabanı** | Hesap, içerik, deneme, abonelik ve ilerleme kayıtları | Microsoft SQL Server |
| ⚡ **Cihaz içi hızlı önbellek** | İstek sayısını azaltan, sürüm kontrollü yerel okuma önbelleği | SQLite (iOS ve Android) |
| ✍️ **Tablette native çizim** | Kalemle yazarken gecikmesiz, cihaza özgü çizim yüzeyi | Apple PencilKit (Swift), Android Ink API (Kotlin) |
| 🔐 **Kimlik ve mağaza ödemeleri** | Sosyal giriş ve sunucu doğrulamalı uygulama içi satın alma | Apple Sign-In, Google Sign-In, Expo IAP |
| 🔄 **Güncelleme ve teşhis** | Kesintisiz uygulama güncellemeleri ve gizlilik odaklı hata takibi | Expo Updates (EAS OTA), Sıfır-PII Uygulama İçi Teşhis |

Teknoloji adları özel isim olduğu için özgün yazımlarıyla bırakıldı; ne işe yaradıkları yanlarında açıklandı.

## 🏗️ Mimari yaklaşım

<details>
<summary><strong>4 Katmanlı Clean Architecture</strong></summary>

Sunucu tarafı `Domain`, `Application`, `Infrastructure` ve `API` katmanlarına ayrılır. Ortak yanıt sözleşmesi ve merkezi hata yönetimi tüm istemcilere tutarlı bir API yüzeyi sunar.

</details>

<details>
<summary><strong>Rol Tabanlı Yetkilendirme (RBAC) ve Canlı Erişim Eşitlemesi</strong></summary>

Yönetici, eğitmen ve öğrenci rolleri ayrı yetki sınırlarına sahiptir (eğitmen yalnızca kendi deneme ve içerik alanını yönetir). Panelde yapılan paket, özellik ve kota değişiklikleri canlı erişim sinyali sayesinde açık mobil uygulamalara yeniden başlatma veya mağaza güncellemesi gerekmeden anında yansır.

</details>

<details>
<summary><strong>Değiştirilemez (Immutable) Deneme ve İdempotent Puanlama</strong></summary>

Yayınlanan her deneme kilitli bir sürüm kopyası oluşturur; aktif oturumlar sonraki taslak düzenlemelerinden etkilenmez. TP puanlama, günlük seri/dondurma ve cevap kayıtları mükerrer işlem üretmeyecek biçimde tekillik (idempotency) kuralları ve gece yarısı arka plan işçileriyle yürütülür. Sorular, biriken benzersiz ilk öğrenci cevaplarına göre 5 kademeli zorluk sisteminde günlük otomatik değerlendirilir.

</details>

<details>
<summary><strong>Ortak İçerik ve Native Çizim Mimarisi</strong></summary>

Soru, şık, çözüm ve LaTeX formül kuralları mobil ekran ile web panelindeki canlı mobil önizleme arasında ortaktır. Kalem çizimleri doğrudan iOS PencilKit ve Android Ink API yüzeyinde işlenir; içerik sürümü ve referans ekran ölçüsüyle cihazda saklanarak soru metni güncellemelerinde kayma veya çakışma önlenir.

</details>

## 🔐 Güvenlik, ödeme ve veri sınırları

<details>
<summary><strong>Oturum ve API Güvenliği</strong></summary>

Kriptografik opak oturum token'larının veritabanında yalnızca **SHA-256** özeti tutulur. Web panelinde `HttpOnly / SameSite=Strict` çerez ve Origin doğrulaması, mobilde güvenli cihaz deposu (`Secure Store`) kullanılır; kimlik bilgisi yalnızca sunucu oturumundan okunur. Giriş, şifre sıfırlama, erişim kodu, mağaza doğrulama ve deneme akışlarında uç bazlı hız sınırlama (**Rate Limiting**) uygulanır.

</details>

<details>
<summary><strong>Sunucu Otoritesi ve Mağaza Webhook Doğrulaması</strong></summary>

Cevap doğruluğu, puanlama, günlük ücretsiz soru/çözüm kotası, ödüllü reklam hakkı ve içerik erişimi yalnızca sunucuda belirlenir. Apple App Store ve Google Play satın almaları ile abonelik bildirimleri (**webhook**) sağlayıcı imzasıyla sunucuda doğrulanır ve tekrarlanan bildirimler ikinci kez işlenmez.

</details>

<details>
<summary><strong>Gizlilik Odaklı Teşhis ve Yerel Çizimler</strong></summary>

Uygulama içi hata izleme ile giriş/reklam akışı başarı oranı takibi; ad, e-posta, IP veya cihaz kimliği gibi kişisel veriler toplamadan sabit hata kodlarıyla çalışır. Kalem notları hiçbir zaman sunucuya gönderilmez, yalnızca cihazda saklanır.

</details>

## ⚡ Performans, önbellek ve yayın disiplini

<details>
<summary><strong>Sürüm Kontrollü SQLite Önbelleği ve Sorgu Optimizasyonu</strong></summary>

Tek sürüm kontrolüyle değişmeyen katalog, harita, takvim ve soru içerikleri iOS ve Android'de yerel SQLite önbelleğinden okunur; böylece ağ trafiği önemli ölçüde azalır. Yüksek hacimli soru havuzu, liderlik sıralaması ve özet istatistik sorgularında dar indeksli SQL projeksiyonları, sayfalama ve kısa ömürlü önbellek kullanılır.

</details>

<details>
<summary><strong>Kesintisiz Güncelleme ve Yayın Kontrolü</strong></summary>

Uyumlu JS/arayüz güncellemeleri `Expo Updates (OTA)` ile kullanıcının aktif çalışmasını bölmeden uygulanır; native güncelleme gerektiren yeni mağaza sürümleri ise uygulama içi sürüm kontrolüyle isteğe bağlı veya zorunlu pencere olarak duyurulur. Değişiklikler otomatik doğrulama kontrollerinden ve kontrollü yayın adımlarından geçirilerek canlıya alınır.

</details>

> [!NOTE]
> Bu depo ürün tanıtımıdır; tüm iç geliştirme süreçlerinin dökümü veya kaynak kod dağıtımı değildir.
