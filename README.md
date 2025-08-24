# Instagram Klonu (Basit Sürüm)
## Proje Hakkında
Bu proje, React kullanarak oluşturulmuş, temel özelliklere sahip basit bir Instagram klonu uygulamasıdır. Amacı, modern bir web uygulamasının bileşen tabanlı (component-based) mimarisini, state yönetimini ve veri akışını pratik bir şekilde göstermektir.

Proje, kullanıcıların gönderileri görebileceği, arama yapabileceği ve gönderileri beğenebileceği interaktif bir deneyim sunar.
Başlıca Özellikler:
* Dinamik Gönderi Listesi: Sunucu tarafından gelen verileri (state) kullanarak gönderileri dinamik olarak listeler.
* Beğeni Mekanizması: Kullanıcılar bir gönderiyi beğenebilir ve beğeni sayısı artar. Beğenilen gönderideki kalp ikonu kırmızı renge dönüşür.
* Arama Çubuğu: Kullanıcıların gönderileri kullanıcı adına göre filtrelemesini sağlar.
* Bileşen Tabanlı Tasarım: Her bir UI elemanı (gönderi, yorum, arama çubuğu vb.) ayrı bir React bileşeni olarak tasarlanmıştır. Bu, kodun yeniden kullanılabilirliğini ve bakımını kolaylaştırır.
## Proje Yapısı
Proje, her bir bölümün sorumluluğunu net bir şekilde ayıran modüler bir dosya ve klasör yapısına sahiptir.
* src/ Klasörü:
    * App.js: Uygulamanın ana bileşeni ve state yönetimini içeren ana dosya.
    * AramaCubugu/: Arama çubuğu bileşenlerini içerir.
        * AramaCubugu.jsx: Arama çubuğunun yapısı ve işlevselliği.
        * AramaCubugu.css: Arama çubuğu için özel stiller.
    * Gonderiler/: Gönderi listesi, gönderi ve alt bileşenlerini içerir.
        * Gonderiler.jsx: Gönderilerin listelendiği ana kapsayıcı bileşen.
        * Gonderi.jsx: Her bir gönderiyi temsil eden bileşen.
        * GonderiBasligi.jsx: Gönderinin başlık ve profil resmini içeren alt bileşen.
        * BegenBolumu.jsx: Beğeni butonunu ve beğeni sayısını gösteren alt bileşen. 
        * Gonderiler.css: Gönderiler ve alt bileşenleri için stiller.
    * Yorumlar/: Yorumlarla ilgili bileşenleri içerir.
        * Yorumlar.jsx: Yorumların listelendiği ana kapsayıcı bileşen. 
        * Yorum.jsx: Her bir yorumu temsil eden bileşen. 
        * Yorumlar.css: Yorumlar için özel stiller.
## Nasıl Çalıştırılır?
Bu projeyi yerel ortamınızda çalıştırmak için Node.js ve npm'in kurulu olması gerekir.
1. Gerekli Paketleri Yükleyin: Proje klasörünüzün terminalinde aşağıdaki komutu çalıştırarak gerekli bağımlılıkları yükleyin:
```
Bash
npm install
```
2. Uygulamayı Başlatın: Bağımlılıklar yüklendikten sonra, uygulamayı geliştirme modunda başlatmak için aşağıdaki komutu kullanın:
```
Bash
npm run dev
```
3. Tarayıcıda Görüntüleyin: Komut çalıştıktan sonra, projeniz genellikle http://localhost:3000 (veya benzer bir port) adresinde otomatik olarak açılır. Açılmazsa, bu adresi tarayıcınızın adres çubuğuna elle yazarak görüntüleyebilirsiniz.
## Kazanımlar
Bu proje, aşağıdaki temel React ve web geliştirme konularında pratik yapmanızı sağlar:
* Bileşen Tabanlı Mimari: Uygulamayı küçük, yönetilebilir ve yeniden kullanılabilir parçalara ayırma.
* Prop Kullanımı: Verileri üst bileşenlerden alt bileşenlere nasıl aktarılacağını öğrenme.
* State Yönetimi (useState): Beğenme durumu gibi dinamik verileri yönetme ve arayüzü bu verilere göre güncelleme.
* Olay Yönetimi (onClick, onChange): Kullanıcı etkileşimlerine (tıklama, yazma) tepki veren fonksiyonlar yazma.
* Dinamik Liste Oluşturma (.map()): Bir dizideki her öğe için DOM'da dinamik olarak bileşenler oluşturma.
* CSS Modülaritesi: Her bileşen için ayrı CSS dosyaları oluşturarak stil çatışmalarını önleme.