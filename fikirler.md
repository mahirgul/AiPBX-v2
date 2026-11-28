# Fikirler

Burası **fikir listesi**. Hiçbiri karara bağlanmadı, hiçbiri yazılmadı. Olgunlaşan bir fikir `proposals/` altında kısa bir öneriye dönüşür (sorun, öneri, alternatifler, ölçüt, bedel). Depo herkese açık: gizli kalması gereken bir şey buraya yazılmaz.

## Ses tarafı

- **FreeSWITCH** (Asterisk'e alternatif). Beklenen kazanç: çok çekirdekli ölçekleme, yerleşik WebRTC ve konferans, olay soketiyle dışarıdan zengin kontrol. Bedel: bugünkü ses hattının (yapılandırma üretimi, AI ses ajanı, faks, kuyruklar) yeniden yazılması. Paket ve kurulum koşulları (kuruluma etkisi) önce doğrulanmalı.

## Ürün modeli

- **Multi-tenant.** Tek kurulumda çok müşteri. `tenant` kavramı çekirdeğin en alt katmanında olmalı; sonradan eklemek neredeyse baştan yazmak demek. Başta tek müşteriyle çalışsa bile "tenant'a duyarlı" tasarlanır.
- **SaaS.** İki yol: müşteri başına izole kurulum (kolay, düşük risk) veya gerçek multi-tenant (zor). Önce izole kurulum, gerçek multi-tenant ölçekle birlikte karar.
- **Her şey modül.** Sadece çekirdek var; SIP, kuyruk, kullanıcılar, panel, menü ve chat ekranı modül. Ayarlar ekranına kadar her şey eklenti.

## Yapay zekâ

- **MCP.** Santralde MCP sunucuları tanımlanabilsin; AI ajanı bu sunucuların araçlarını (RAG gibi) kullanıp daha ayrıntılı bilgiye ulaşsın. Yetki ve zaman aşımı kararları gerekir.

## Arayüz ve teknoloji

- **Modern ön yüz (React gibi).** Canlı ekranlar (çağrı panosu, temsilci ekranı) için anlamlı. Arka yüzden bağımsız bir karar; arka yüz için Node, Go ya da başka bir şey olabilir.
- **İstemciye ne kadar iş verilir?** Sunum, durum ve ekran mantığı istemcide olabilir (sunucu maliyeti düşer, arayüz akıcı olur). Yetki, doğrulama, veri bütünlüğü ve yönlendirme kuralları **her zaman sunucuda** kalır; istemciye güvenilmez. Zayıf cihazlar ve büyük JavaScript paketleri ilk yükleme süresini yavaşlatabilir.
- **Veritabanı.** MariaDB mi PostgreSQL mi: somut bir ihtiyaç doğarsa (canlı olay akışı gibi) karar.

## Karar kuralı

Her büyük seçim kısa ve süre sınırlı bir denemeyle, başarı ölçütleri önceden yazılarak (çağrı kapasitesi, gecikme, kurulum süresi) verilir. Yığın modaya göre seçilmez.
