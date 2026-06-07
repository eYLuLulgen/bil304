# bil304
# Contiki-NG IoT Ağlarında Güvenli OTA Güncelleme Projesi

Bu proje, BIL304 İşletim Sistemleri dersi kapsamında, Contiki-NG işletim sistemi üzerinde RPL (Routing Protocol for Low-Power and Lossy Networks) protokolü kullanılarak kablosuz yazılım güncelleme (OTA) süreçlerinin simülasyonunu ve güvenlik analizini içermektedir.

## 📺 Proje Sunum Videosu
Aşağıdaki link üzerinden Cooja simülasyonunun çalışmasını, ağ paket akışını ve kodların teorik altyapısını içeren Meet toplantısı kaydımızı izleyebilirsiniz:

👉 **[YOUTUBE VİDEO LİNKİNİZİ BURAYA YAPIŞTIRIN]**

---

## 🛠️ Sistemin Çalışma Mantığı ve Ağ Topolojisi

Simülasyonumuz Cooja ortamında, yerel emüle edilmiş (`cooja-native`) düğümler kullanılarak 16 düğümlü bir topoloji üzerinde koşturulmuştur.

* **Node 1 (RPL DAG Root / Server):** Ağın kök cihazıdır. `NETSTACK_ROUTING.root_start()` komutu ile DODAG ağacını kurar ve gelen OTA isteklerini dinleyerek Echo (Yankı) yanıtları üretir.
* **Node 2 (UDP Client):** Projenin ana veri üreticisidir. Kod içerisine eklenen mantıksal kısıtlama (`if(node_id == 2)`) uyarınca, her 10 saniyede bir sunucuya UDP paketi gönderir.
* **Diğer Düğümler (Routers):** Multi-hop (çok sıçramalı) LLN ağ yapısını simüle etmek amacıyla paket iletimine ve komşuluk ilişkilerine yardımcı olurlar.

---

## 🛡️ Alınan Güvenlik Önlemleri ve Bütünlük (Hash) Doğrulaması

Kablosuz ortamda taşınan firmware paketlerinin yolda siber saldırganlar tarafından değiştirilmesini (tamper) veya paket düşmesinden kaynaklı veri bozulmalarını engellemek amacıyla sistemde **CRC32 (Cyclic Redundancy Check) matematiksel özet (hash) algoritması** kullanılmıştır.

### Kritik Kod Parçası ve Akışı:
İstemci (Node 2), sunucudan (Node 1) bir UDP Echo yanıtı aldığı an `udp_rx_callback` fonksiyonu tetiklenir:

```c
// Gelen verinin uzunluğu ve içeriği kullanılarak dinamik CRC32 hash değeri hesaplanır
fake_image_crc = ota_crc32_buffer(data, datalen);

// Hesaplanan özet veri metadata üzerinden doğrulanırsa Slot B aktif edilmek üzere hazırlanır
if(ota_metadata_mark_verified(&boot_metadata, OTA_SLOT_B, fake_version, datalen, fake_image_crc) &&
   ota_metadata_stage_verified_image(&boot_metadata, OTA_SLOT_B)) {
    LOG_INFO("OTA metadata updated: slot B staged for activation\n");
}
