# 🌰 Fındık Defteri

**Fındık hasadındaki defter tutma işini telefona taşıyan uygulama.**

Fındık toplarken her çuval tartılır. Üretici de dayıbaşı da işçinin adıyla kendi defterine not alır.
Bahçe bitince bu notlar yan yana konup kilo başı ya da yevmiyeyle hesap çıkarılır.
Fındık Defteri bu işi tek bir ortak kayda çeviriyor: herkes aynı rakamları görüyor,
iki taraf farklı yazdıysa uygulama hemen uyarıyor.

> Bu depo yalnızca tanıtım içindir. Uygulamanın kaynak kodu gizli tutulmaktadır.
> Ekran görüntülerindeki kişi ve bahçe adları uydurmadır.

## Kimin için?

| | |
|---|---|
| 🌳 **Üretici** (bahçe sahibi) | Çuvalları kendi defterine yazar, fiyatı onaylar, ödemeleri takip eder. Bahçesinin masraflarını, verimini ve kâr/zararını görür. |
| 🧢 **Dayıbaşı** | Çalıştığı her üretici için ayrı toplama açar, işçileri ekler, çuvalları kendi defterine yazar, gideceği günleri planlar. |
| 🧺 **İşçi** (toplayıcı, çuvalcı, aşçı) | Hiçbir şeyi değiştiremez. Kaç kilo topladığını, kaç gün çalıştığını, ne kadar alacağını ve ne kadarının ödendiğini görür. |

## Ekranlar

### Tartı: kişiye dokun, kiloyu yaz
Büyük düğmeler ve rakam tuşları. Tarlada, güneşte, eldivenle kullanılacak şekilde tasarlandı.

<p>
  <img src="ekranlar/02-tarti.png" width="260" alt="Tartı ekranı: günün toplamı, kişi kartları">
  <img src="ekranlar/03-tarti-penceresi.png" width="260" alt="Kilo yazma penceresi: büyük rakam tuşları">
  <img src="ekranlar/04-kontrol.png" width="260" alt="Üretici ile dayıbaşının yazdıkları farklı olduğunda gösterilen karşılaştırma">
</p>

Üretici ile dayıbaşı ayrı ayrı yazar. Aynı gün aynı kişi için çuval sayısı ya da kilo farklıysa
uygulama kırmızı bir uyarıyla gösterir; ikisi düzeltip aynı olunca uyarı kalkar.

### Hesap ve ödeme
<p>
  <img src="ekranlar/11-hesap.png" width="260" alt="Kime ne kadar: kişi bazında hakediş ve ödeme durumu">
  <img src="ekranlar/12-odeme.png" width="260" alt="Ödeme yazma penceresi">
  <img src="ekranlar/13-fiyat.png" width="260" alt="Üretici ve dayıbaşının birlikte onayladığı fiyatlar">
</p>

- Toplayıcıya **kilo başı** ya da **yevmiye**; çuvalcı, aşçı ve dayıbaşına günlük ücret.
- **Yol ve yemek** parası: üretici verir ya da işçinin ücretinden düşülür.
- Fiyatları biri yazar, öbürü onaylar. Fiyat değişirse onay yeniden istenir.
- Her kişi için **ödendi / kısmen ödendi / ödenmedi**; avanslar da yazılır.

### İşçinin gördüğü
<p>
  <img src="ekranlar/14-isci-ana.png" width="260" alt="İşçinin ana sayfası: çalıştığı toplamalar ve alacağı">
  <img src="ekranlar/15-isci-hesap.png" width="260" alt="İşçinin kendi hesabı">
</p>

İşçi, dayıbaşının onu eklediği telefon numarasıyla girer ve kendi hesabını hemen görür.
Telefonu olmayan kişiler de (yaşlılar, çocuklar) isimle listeye eklenebilir.

### Bahçe defteri (yalnızca üretici)
<p>
  <img src="ekranlar/07-bahce-defteri.png" width="260" alt="Bahçe sayfası: kâr/zarar ve verim">
  <img src="ekranlar/08-masraflar.png" width="260" alt="Masraf düğmeleri ve masraf listesi">
  <img src="ekranlar/09-patoz.png" width="260" alt="Patoz masrafı: saat × saatlik ücret">
</p>

- Bahçenin **dönümü**; yıl yıl **gübre** (adı, kaç çuval), **ilaç**, **ot biçme**, **ışgın alma**,
  **patoz** (kaç saat × saati kaç TL) ve diğer masraflar.
- **Toplama işçiliği** hesap sayfasından kendiliğinden masraflara eklenir.
- **Satışlar** (kaç kilo, kaça, kime) ve sezon sonunda **kâr / zarar**.
- **Yıllara göre** verim, dönüm başına kilo ve kâr/zarar karşılaştırması.

<p>
  <img src="ekranlar/06-uretici-ana.png" width="260" alt="Üreticinin ana sayfası: bahçeler">
  <img src="ekranlar/10-yillara-gore.png" width="260" alt="Yıllara göre verim ve kâr/zarar tablosu">
</p>

Bu bilgileri dayıbaşı ve işçiler göremez.

### Dayıbaşı planı
<p>
  <img src="ekranlar/01-dayibasi-ana.png" width="260" alt="Dayıbaşının ana sayfası: önümüzdeki günler ve toplamalar">
  <img src="ekranlar/05-plan.png" width="260" alt="Plan sayfası: hangi gün hangi bahçeye">
</p>

Dayıbaşı hangi gün hangi bahçeye gideceğini yazar. Toplamaya bağlı planı o bahçenin
sahibi ve işçileri de görür; böylece işçi yarın nereye gideceğini bilir.

## Teknik

- **React + TypeScript** (Vite), telefona göre tasarlanmış web uygulaması.
- Hesaplamalar (hakediş, iki defterin karşılaştırılması, bahçe kâr/zararı) arayüzden ayrı
  ve birim testleriyle doğrulanıyor.
- Para kuruş cinsinden tam sayı olarak tutuluyor; yuvarlama hatası yok.

## Durum

Deneme sürümü. Sırada:

- [ ] Firebase ile telefonla (SMS) giriş ve ortak veritabanı
- [ ] İnternet çekmeyen bahçede çalışma (kayıtlar telefonda tutulup sonra gönderilir)
- [ ] Android uygulaması
