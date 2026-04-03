# IoT-Shield-Arch | Kurumsal IoT Güvenlik Referansı

![IoT Güvenlik Banner'ı](assets/banner.png)

## 🛡️ Yönetici Özeti

**IoT-Shield-Arch**, donanımdan buluta kadar Nesnelerin İnterneti (IoT) ekosistemlerini güvence altına almak için tasarlanmış yüksek performanslı bir referans mimarisidir. Bu depo; **Güvenli OTA (Over-the-Air) Güncellemeleri**, **MQTT Protokolü Sertleştirme** ve **Donanım Tabanlı Güven Kökü (Hardware Root of Trust)** mekanizmalarını uygulamak için stratejik bir plan sunarak **OWASP IoT Top 10**'da belirtilen riskleri azaltmayı hedefler.

---

## 🛠️ Temel Sütunlar

### 1. Güvenli Yazılım Güncellemeleri (OTA)
Kriptografik olarak güvenli bir güncelleme mekanizması, kalıcı tehditlere karşı ilk savunma hattıdır.
- **Farklılıksal Yamama (Differential Patching)**: Düşük güçlü cihazlar için bant genişliği kullanımını minimize eder.
- **PKI Tabanlı Kod İmzalama**: RSA-4096 veya ECDSA (Curve P-256) kullanarak firmware bütünlüğünün doğrulanması.
- **Anti-Rollback Koruması**: Güvenli bootloader'ın, eski ve zafiyet barındıran firmware sürümlerine geri dönüşü (downgrade) engellemesi.

### 2. Protokol Sertleştirme (MQTT/TLS)
Taşınan verinin (data-in-transit) güvenliği, dinleme ve ortadaki adam (MitM) saldırılarını önlemek için kritiktir.
- **TLS 1.3 Zorunluluğu**: Kusursuz İleri Gizlilik (Perfect Forward Secrecy - PFS) sağlayan modern şifreleme paketleri.
- **X.509 Cihaz Sertifikaları**: Her düğüm için benzersiz kimlik tanımlaması ile paylaşılan sır (shared secret) riskinin ortadan kaldırılması.
- **Granüler ACL'ler**: Broker seviyesinde "En Az Yetki" (Least Privilege) ilkesini uygulayarak Topic erişimlerini sıkı bir şekilde kontrol eder.

### 3. Sistem Sertleştirme & Güvenliği
- **Güvenli Önyükleme (Secure Boot)**: Cihazın sadece donanım seviyesinde imzalanmış kodları çalıştırmasını sağlar.
- **Port Yönetimi**: Üretim aşamasında hata ayıklama arayüzlerinin (JTAG, UART) otomatik olarak devre dışı bırakılması.
- **Bellek Koruması**: Kritik güvenlik görevlerini uygulama mantığından izole etmek için MPU/MMU kullanımı.

---

## 📊 Mimari Akışlar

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
