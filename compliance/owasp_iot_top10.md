# OWASP IoT Top 10 | Mimari Eşleştirme

Bu belge, **IoT-Shield-Arch** temel sütunlarının **OWASP IoT Top 10** zafiyetleriyle olan eşleşmesini sağlar.

| Zafiyet (OWASP)                              | Mimari Azaltma (IoT-Shield-Arch)                | Öncelik   |
| -------------------------------------------- | ----------------------------------------------- | --------- |
| **I1: Zayıf, Tahmin Edilebilir veya Gömülü Şifreler** | Parolalar yerine **X.509 Cihaz Sertifikaları** kullanımı. | Kritik    |
| **I2: Güvensiz Ağ Servisleri**                | Kritik olmayan portların (JTAG/UART/SSH) varsayılan olarak kapatılması. | Yüksek    |
| **I3: Güvensiz Ekosistem Arayüzleri**        | TÜM Broker/Bulut iletişimi için TLS 1.3 zorunluluğu. | Yüksek    |
| **I4: Güvenli Güncelleme Mekanizması Eksikliği** | PKI tabanlı imza doğrulamasına sahip **Güvenli OTA**. | Kritik    |
| **I5: Güncel Olmayan Bileşenlerin Kullanımı** | Bootloader'da gömülü **Anti-Rollback Koruması**. | Orta      |
| **I6: Yetersiz Gizlilik Koruması**           | Veri "En Az Yetki" ilkesini sağlayan granüler MQTT ACL'leri. | Orta      |
| **I7: Güvensiz Veri Transferi ve Depolama**  | Yerel depolama için **XTS-AES-256** (Flash Şifreleme). | Yüksek    |
| **I8: Cihaz Yönetimi Eksikliği**             | Donanım UID üzerinden benzersiz cihaz kimliği.  | Orta      |
| **I9: Güvensiz Varsayılan Ayarlar**           | "Varsayılan Olarak Güvenli" başlangıç konfigürasyonları. | Yüksek    |
| **I10: Fiziksel Sertleştirme Eksikliği**     | Üretim aşamasında fiziksel debug portlarının devre dışı bırakılması. | Yüksek    |

---

## 🔒 Odak: Güvenli OTA (I4)
**Güvenli OTA** sütunu, IoT saldırılarında en yaygın vektörlerden birini ele alır. Herhangi bir firmware güncellemesi uygulanmadan önce geçerli bir kriptografik imza zorunlu kılınarak, cihazın kötü niyetli güncellemeler yoluyla bir botnet'e dahil edilmesi engellenir.

## 📡 Odak: MQTT Taşıma (I3)
IoT-Shield-Arch'ta taşıma katmanları gizlilik ve bütünlüğe öncelik verir. Anonim girişleri ve şifresiz MQTT'yi (TCP 1883) kesinlikle yasaklıyoruz; bunun yerine zorunlu mutual TLS (mTLS) ile **MQTTS (TCP 8883)** kullanılmaktadır.
