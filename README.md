# Flaw of Averages (Ortalama Tuzağı) — Canlı Lojistik & Varyans Simülasyonu

İki tedarikçinin teslimat süresi ortalaması birebir aynı (`5,00 gün`) olsa bile, **varyansı (belirsizliği)** yüksek olan tedarikçinin bir depoyu nasıl ya stoksuzluğa (yoksatma) ya da yüksek emniyet stoğu (bağlı sermaye) maliyetine sürüklediğini canlı gösteren, sıfır bağımlılıklı etkileşimli görsel anlatım aracı.

🔗 **Canlı Demo:** [Simülasyonu Tarayıcıda Aç](https://ahmet-can-demir.github.io/flaw-of-averages/)

---

## Ne Gösteriyor?

Stok sistemleri doğrusal değildir: bir kamyonun 3 gün erken gelmesi depoda yalnızca ekstra yer ve sermaye işgal eder; ancak 3 gün geç gelmesi rafı kurutup kalıcı satış kaybına (**Lost Sales**) yol açar.

Bu simülasyonda **Ortak Rastgele Sayılar (CRN)** kullanılarak iki paralel şerit, 120 gün boyunca **birebir aynı günlük müşteri talebine** karşı yarışır:

| Özellik | Üst Şerit — İstikrarlı Tedarikçi | Alt Şerit — Düzensiz Tedarikçi |
| :--- | :---: | :---: |
| **Teorik Ortalama Teslim Süresi ($E[L]$)** | **5,00 gün** | **5,00 gün** |
| **Standart Sapma ($\sigma_L$)** | `0,50 gün` (`4–6 gün`) | `2,59 gün` (`2–10 gün`) |
| **Naif Planlama Sipariş Noktası ($s$)** | `60` kutu | `60` kutu |
| **Stokastik Emniyet Stoğu Açıkken ($s$)** | `60` kutu | **`94` kutu** (`SS = 44`) |

---

## Öne Çıkan Özellikler

* **60 FPS HTML5 Canvas Sahnesi:** Teslimat süresine ters orantılı hızla ilerleyen kamyonlar, gecikme uyarı haloları, fiziksel dolup boşalan depo rafları ve anlık kayıp satış parçacıkları.
* **Canlı Teslimat Süresi Histogramı:** Her teslimatta güncellenen sütunlar ve teorik PMF çizgisi; ikisinin de `5,00 gün` etrafında dönmesine rağmen dağılım şekillerinin ne kadar farklı olduğunu canlı gösterir.
* **Tek Tıkla Stokastik Emniyet Stoğu Karşılaştırması:** Aynı `Seed` üzerinde `s: 60 → 94` geçişi yapılarak belirsizliği bastırmanın gerçek bağlı sermaye bedeli doğrudan test edilir.
* **Yumuşak Web Audio Ses Katmanı:** Varsayılan olarak sessiz açılan, harici ses dosyası gerektirmeyen yumuşak sentez sesleri (üst çubuktan açılıp kapatılabilir).
* **Sıfır Bağımlılık & Doğrulama:** Tek bir `index.html` dosyasında çalışır (`file://` uyumlu). Tarayıcı konsolunda `runSelfCheck()` çalıştırılarak dağılım ortalamalarının tam `5,00 gün` olduğu ve kütle dengesinin korunduğu doğrulanabilir.

---

## Matematiksel Model Özeti

* **Günlük Müşteri Talebi (CRN):** $d_t \sim \text{Normal}(\mu_d = 10,\; \sigma_d = 1{,}5)$, tam sayıya yuvarlanmış ve $[5, 15]$ aralığına sınırlandırılmış.
* **Stok Politikası — `(s, Q)`:** Envanter pozisyonu $IP = \text{Elde} + \text{Yolda} \le s$ olduğunda $Q = 60$ kutuluk tek sipariş açılır (panik siparişi korumalı).
* **Birleşik Varyans Emniyet Stoğu (%95 çevrim servis düzeyi, $z = 1{,}65$):**

$$SS = \left\lceil z \cdot \sqrt{\mu_L \cdot \sigma_d^2 + \mu_d^2 \cdot \sigma_L^2} \right\rceil$$

---

## Yerelde Çalıştırma

Herhangi bir kurulum, derleyici veya sunucu gerekmez. `index.html` dosyasını indirip tarayıcıda açmanız yeterlidir.
