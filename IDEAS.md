# Fikirler

Burası **fikir listesi**. Hiçbiri karara bağlanmadı, hiçbiri yazılmadı. Olgunlaşan bir fikir `proposals/` altında kısa bir öneriye dönüşür (sorun, öneri, alternatifler, ölçüt, bedel). Depo herkese açık: gizli kalması gereken bir şey buraya yazılmaz.

## Ses tarafı

- **FreeSWITCH** (Asterisk'e alternatif). Beklenen kazanç: çok çekirdekli ölçekleme, yerleşik WebRTC ve konferans, olay soketiyle dışarıdan zengin kontrol. Bedel: bugünkü ses hattının (yapılandırma üretimi, AI ses ajanı, faks, kuyruklar) yeniden yazılması. Paket ve kurulum koşulları (kuruluma etkisi) önce doğrulanmalı.

## Taşıma katmanı

- **QUIC (isteğe bağlı taşıma).** Hedef: Wi-Fi ↔ 4G/5G geçişlerinde bağlantının kopmaması (connection migration) ve tek UDP 443 portu. Gerçekçi kapsam:
  - Panel için HTTP/3: ucuz, kenardaki proxy ile; faydası orta.
  - Kendi mobil uygulamalarımız için QUIC: asıl kazanç burada. Standart SIP telefonları ve operatör hatları QUIC konuşmaz, onlar TLS/UDP'de kalır.
  - Her zaman **geri dönüş** (TCP/TLS 443, WSS): bazı kurumsal ağlar UDP 443'ü engeller.
  - Ne Asterisk ne FreeSWITCH QUIC'i yerleşik konuşmaz; araya ağ geçidi gerekir (AiPBX-QUIC deneyi). Yani QUIC, FreeSWITCH seçmek için bir neden değil.
  - WebRTC medyası QUIC üzerinden gitmez (DTLS-SRTP/UDP). "Media over QUIC" henüz oturmuş bir standart değil, izlenir.
  - Taşıma katmanı soyut tasarlanır; QUIC bir seçenek, varsayılan değil.

## Ürün modeli

- **Multi-tenant.** Tek kurulumda çok müşteri. `tenant` kavramı çekirdeğin en alt katmanında olmalı; sonradan eklemek neredeyse baştan yazmak demek. Başta tek müşteriyle çalışsa bile "tenant'a duyarlı" tasarlanır.
- **SaaS.** İki yol: müşteri başına izole kurulum (kolay, düşük risk) veya gerçek multi-tenant (zor). Önce izole kurulum, gerçek multi-tenant ölçekle birlikte karar.
- **Her şey modül.** Sadece çekirdek var; SIP, kuyruk, kullanıcılar, panel, menü ve chat ekranı modül. Ayarlar ekranına kadar her şey eklenti.

## Yapay zekâ

- **MCP istemcisi.** Santralde harici MCP sunucuları tanımlanabilsin; AI ajanı bu sunucuların araçlarını (RAG gibi) kullanıp daha ayrıntılı bilgiye ulaşsın. Yetki ve zaman aşımı kararları gerekir.

- **Ajan belleği (konuşma belleği).** Sesli AI ajanı, aynı arayanla daha önceki görüşmelerden önemli bilgileri hatırlasın: görüşmeyi özetle, kullanışlı gerçekleri çıkar, sonraki görüşmede yalnızca ilgili bağlamı modele ver (her seferinde bütün geçmişi göndermeden). Bellek yerel saklanır. Yerel STT ve LLM etkinse bu akış yerelde kalabilir. Bulut STT veya LLM etkinse, sağlayıcıya giden ses, metin ve bağlam dağıtıma göre ayrıca belgelenmeli. Caller ID yalnızca arama ipucu olarak kullanılmalı. Geçmiş görüşme bağlamını geri almak için doğrulanmış müşteri kimliği ve yetki gerekir. Dikkat: kişisel veri (numara, isim, konuşma içeriği), saklama süresi ve silme hakkı, kuruluma ait bellek, arayanın bilgilendirilmesi/izni. MCP aracı ve bilgi tabanıyla aynı yoldan sunulabilir.

## Arayüz ve teknoloji

- **Modern ön yüz (React gibi).** Canlı ekranlar (çağrı panosu, temsilci ekranı) için anlamlı. Arka yüzden bağımsız bir karar; arka yüz için Node, Go ya da başka bir şey olabilir.
- **İstemciye ne kadar iş verilir?** Sunum, durum ve ekran mantığı istemcide olabilir (sunucu maliyeti düşer, arayüz akıcı olur). Yetki, doğrulama, veri bütünlüğü ve yönlendirme kuralları **her zaman sunucuda** kalır; istemciye güvenilmez. Zayıf cihazlar ve büyük JavaScript paketleri ilk yükleme süresini yavaşlatabilir.
- **Veritabanı.** MariaDB mi PostgreSQL mi: somut bir ihtiyaç doğarsa (canlı olay akışı gibi) karar.

## Karar kuralı

Her büyük seçim kısa ve süre sınırlı bir denemeyle, başarı ölçütleri önceden yazılarak (çağrı kapasitesi, gecikme, kurulum süresi) verilir. Yığın modaya göre seçilmez.
