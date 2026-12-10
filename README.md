# ✈ Aviation Toolkit — IATA Hava Kargo & Operasyon Asistanı

Sivil Havacılık Ulaştırma İşletmeciliği eğitimi ve hava kargo/operasyon pratikleri için geliştirilen, tarayıcı tabanlı ve kurulum gerektirmeyen (offline çalışabilen) açık kaynaklı havacılık araç seti.

🔗 **Canlı Uygulama:** [https://beepolar35.github.io/aviation-toolkit/](https://beepolar35.github.io/aviation-toolkit/)

---

## Mevcut Modüller (v2.0)

### 1. 📦 IATA Hava Kargo Ücret Hesaplayıcı (TACT)
* **Hacimsel Ağırlık & Yuvarlama:** Çoklu parça girişi, `6.000 cm³/kg` IATA hacim böleni ve yukarıya doğru `0,5 kg` Chargeable Weight yuvarlaması.
* **Tarife Türleri:**
  * **GCR / VAL:** Minimum (`M`), Normal (`N`), Miktar indirimleri (`Q`), otomatik **Breakpoint (Üst Dilim Avantajı)** tespiti ve gerçek brüt ağırlık üzerinden `≥ 1.000 USD/kg` otomatik **VAL** kontrolü.
  * **CCR (Sınıf Tarifeleri):** Canlı Hayvan (`AVI %150`), Cenaze (`HUM %150–200`), Gazete/Bagaj (`%50`) ve özel yüzde desteği.
  * **SCR (Özel Mal Tarifeleri):** 4 haneli mal kodu, minimum ağırlık ve GCR ile otomatik Breakpoint kıyaslaması.
* **Valuation Charge (VC):** `17 SDR (20,84 USD/kg)` veya özelleştirilebilir sorumluluk limiti üzerinden `%0,75` değer ücreti ve EUR/USD çevrimi.
* **Other Charges (AWB Box 23):** `AWC`, `FSC`, `SSC`, `DGC`, `AWA` vb. kalemlerin Sabit / CW / GW bazında **Due Agent (A)** ve **Due Carrier (C)** ayrımıyla hesaplanması.
* **Adım Adım Çözüm:** Her hesabın formüllü ders/sınav çözümünü tek tıkla kopyalama.

### 2. 🧾 İnteraktif AWB (Air Waybill) Simülatörü & PDF
* Hesaplanan tüm verileri **IATA Resolution 600a** düzenine uygun Air Waybill kutucuklarına otomatik yerleştirir.
* `PP / CC / CP / PC` ödeme kodlarına göre **WT/VAL** ve **Other Charges** alanlarını Prepaid ve Collect sütunlarına otomatik dağıtır.
* **Mod-7 Doğrulayıcı & Üretici:** 8 haneli AWB seri numarasının IATA Mod-7 kontrol hanesini anlık doğrular ve geçerli numara üretir.
* **A4 PDF Çıktısı:** Tek tıkla sadece beyaz zeminli temiz konşimento belgesini PDF olarak kaydeder.

### 3. ⚠️ IMP / DGR / ULD Hızlı Operasyon Rehberi
* **30 Temel IMP Kodu:** Kategori filtreli ve anlık aramalı özel kargo kod rehberi (`VAL`, `AVI`, `PER`, `PIL`, `ICE`, `ELI`, `RLI`, `CAO`, `HEA`, `AOG` vb.).
* **9 DGR Tehlikeli Madde Sınıfı:** Sınıf bazlı renk etiketleri, ilgili IMP kodları ve kritik hava taşımacılığı kuralları.
* **ULD Konteyner & Palet Kartları:** `AKE (LD3)`, `AKH`, `PMC`, `PAG`, `PLA`, `AMJ` ölçü/dara/MGW limitleri ve **Hızlı ULD Yük (Payload) Kontrol Aracı**.

### 4. 📐 Havacılık Birim Çevirici
* Çift yönlü anlık çeviriler: `kg ↔ lbs ↔ ton`, `CBM ↔ ft³ ↔ IATA VW`, `cm ↔ inch`, `ft ↔ m ↔ NM`, `kt ↔ km/h ↔ m/s`, `Jet A-1 Yakıt (L ↔ USG ↔ kg ↔ lbs)`, `°C ↔ °F` ve `hPa ↔ inHg` + ISA atmosfer referansı.

---

## Yol Haritası (Planlanan Modüller)

- [ ] **Harekat Performans Modülü:** Weight & Balance (%MAC), yakıt planlama ve rüzgar bileşenleri (Headwind / Crosswind)
- [ ] **Yer Hizmetleri & Ramp Modülü:** IATA Gecikme Kodları (Delay Codes) arama ve Turnaround zaman çizelgesi
- [ ] **Emniyet Yönetim Sistemi (SMS):** İnteraktif 5×5 Risk Değerlendirme Matrisi
- [ ] **PWA Desteği:** Telefon ve tablet ana ekranına uygulama simgesiyle kurulum ve tam çevrimdışı önbellekleme

---

## Uyarı
Bu araç eğitim, sınav pratiği ve operasyonel simülasyon amaçlıdır. Gerçek ticari uçuş ve kargo operasyonlarında güncel IATA TACT / DGR / LAR yayınları ve havayolu talimatları esas alınmalıdır.
