# IoT-Shield-Arch | Kurumsal IoT Güvenlik Referans Mimarisi

![IoT Güvenlik Banner'ı](assets/banner.png)

## 🛡️ Yönetici Özeti

**IoT-Shield-Arch**, donanımdan buluta kadar Nesnelerin İnterneti (IoT) ekosistemlerini güvence altına almak için tasarlanmış yüksek performanslı bir referans mimarisidir. Bu depo; **Güvenli OTA (Over-the-Air) Güncellemeleri**, **MQTT Protokolü Sertleştirme** ve **Donanım Tabanlı Güven Kökü (Hardware Root of Trust)** mekanizmalarını uygulamak için stratejik bir plan sunarak **OWASP IoT Top 10**'da belirtilen riskleri azaltmayı hedefler.

---

## 🛠️ Temel Mimari Sütunlar

### 1. Güvenli Yazılım Güncellemeleri (OTA)
Kriptografik olarak güvenli bir güncelleme mekanizması, kalıcı tehditlere karşı ilk savunma hattıdır.
- **A/B Partition Mimarisi**: Firmware güncellenirken cihazın aktif kalmasını sağlayan çift slotlu yapı. Güncelleme hatası durumunda otomatik olarak "Altın İmaj"a (Golden Image) geri döner.
- **PKI Tabanlı Kod İmzalama**: RSA-4096 veya ECDSA (Curve P-256) kullanarak firmware bütünlüğünün doğrulanması. Sadece OEM tarafından imzalanmış paketler kabul edilir.
- **Anti-Rollback Koruması**: Güvenli bootloader içinde tutulan versiyon sayaçları (Monotonic Counters) sayesinde saldırganların bilinen zafiyetli eski sürümleri yüklemesi engellenir.

### 2. Protokol Sertleştirme (MQTT/TLS)
Taşınan verinin (data-in-transit) güvenliği, dinleme ve ortadaki adam (MitM) saldırılarını önlemek için kritiktir.
- **TLS 1.3 ve Mutual TLS (mTLS)**: Sadece sunucunun değil, cihazın da kendini X.509 sertifikasıyla doğruladığı çift taraflı güvenlik.
- **X.509 Cihaz Kimliği**: Her cihaz için fabrikada üretilen benzersiz sertifikalar. Paylaşılan (shared) anahtar kullanılmaz.
- **Broker ACL Stratejisi**: Cihazların sadece kendi ID'leri ile başlayan Topic'lere (`device/123/#`) erişebildiği, "En Az Yetki" (Least Privilege) modeli.

### 3. Donanım Tabanlı Güvenlik (TEE & SE)
- **Donanım Güven Kökü (Root of Trust)**: Anahtarların yazılımda değil, fiziksel donanım içinde (Secure Element) saklanması.
- **Trusted Execution Environment (TEE)**: Güvenli görevlerin (şifreleme, imza doğrulama) ana işletim sisteminden izole edilmiş güvenli bölgede (örneğin ARM TrustZone) yürütülmesi.
- **JTAG/UART Hardening**: Üretim (production) aşamasında donanım hata ayıklama arayüzlerinin kalıcı olarak (e-Fuse) devre dışı bırakılması.

---

## 📊 Mimari Akış ve Tehdit Modellemesi

### Güvenli OTA Doğrulama Dizisi
```mermaid
sequenceDiagram
    participant Cloud as OEM Güncelleme Sunucusu
    participant Device as IoT Cihazı (Flash)
    participant Boot as Güvenli Bootloader

    Cloud->>Device: İmzalı Firmware Parçasını Gönder
    Device->>Device: İmajı İkincil Slot'ta Biriktir
    Device->>Boot: Güncelleme Bayrağını Tetikle + Reset
    Note over Boot: Donanım Güven Kökü (RoT) Başlatılıyor
    Boot->>Boot: İmzayı Doğrula (ECDSA P-256)
    alt Hash ve Public Key Eşleşiyor
        Boot->>Device: Firmware Değişimi (A/B Swap)
        Boot->>Device: Yeni İşletim Sistemini Başlat
    else İmza Hatası
        Boot->>Device: Güvenli/Altın İmaj'a Geri Dön
        Boot->>Cloud: Bütünlük İhlalini Raporla
    end
```

### STRIDE Bazlı Tehdit Analizi
| Tehdit (STRIDE) | Açıklama | Mimari Çözüm |
| :--- | :--- | :--- |
| **Spoofing** | Cihaz taklidi yapılması | Mutual TLS ve X.509 Cihaz Sertifikaları |
| **Tampering** | Firmware veya veri manipülasyonu | Kod İmzalama ve Secure Boot |
| **Repudiation** | İşlemin inkar edilmesi | Kriptografik Loglama ve Donanım UID |
| **Information Disclosure** | Veri sızıntısı | TLS 1.3 ve Flash Encryption (AES-XTS) |
| **Denial of Service** | Servis dışı bırakma saldırısı | Rate Limiting ve Anti-DoS Broker Kuralları |
| **Elevation of Privilege** | Yetki yükseltilmesi | Granüler ACL ve TEE İzolasyonu |

---

## 📡 Protokol Karşılaştırma Matrisi

| Özellik | MQTT (mTLS 1.3) | HTTP/S | CoAP (DTLS) |
| :--- | :--- | :--- | :--- |
| **Verimlilik** | Yüksek (Binary) | Düşük (Textual) | Çok Yüksek (Binary) |
| **Güvenlik** | mTLS ve ACL ile Tam | TLS ile Tam | DTLS ile Sınırlı |
| **Gerçek Zamanlılık** | Evet (Publish/Subscribe) | Hayır (Request/Response) | Evet (Observe) |
| **Pil Ömrü** | Optimize | Zayıf | Agresif Optimize |
| **Tavsiye Edilen Alan** | Kritik Komuta/Kontrol | API Entegrasyonu | Sensör Verisi (UDP) |

---

## 📜 Uyumluluk ve Yönetişim

- [x] **OWASP IoT Top 10**: En yaygın 10 IoT zafiyetine karşı stratejik kapsama.
- [x] **NIST IR 8259**: IoT cihazları için temel siber güvenlik faaliyetleri ile uyum.
- [ ] **ISO/IEC 27402**: (Çalışma devam ediyor) IoT cihazları için siber güvenlik ve gizlilik standartları.

---

## 👨‍💻 Geliştirici

**Bahattin Yunus Çetin**  
*Sistem Mimarı & Baş Araştırmacı*  
[stardev.io/developers/bahattinyunus](https://stardev.io/developers/bahattinyunus) | [GitHub](https://github.com/arch-yunus)

---

### 🛡️ Lisans
Bu proje **MIT Lisansı** altında dağıtılmaktadır. Daha fazla bilgi için `LICENSE` dosyasına bakınız.

<!-- ARAT-DYNAMICS-BRAND -->
<p align="center">
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-SOFTWARE%20%26%20OPEN%20SOURCE-111827?style=for-the-badge" alt="Software & Open Source" />
  </a>
</p>

<p align="center">
  <strong>BUILDING WHAT COMES NEXT</strong><br/>
  <sub>Designed &amp; engineered by <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> · Bahattin Yunus ÇETİN</sub>
</p>
<!-- /ARAT-DYNAMICS-BRAND -->
