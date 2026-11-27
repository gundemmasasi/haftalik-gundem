# 🎙️ Gündem Masası #01 · 29 Kasım 2026 haftası

[⬅️ Tüm bölümler](../README.md)

> Haberler 24–27 Kasım 2026 arasında resmi ve güvenilir kaynaklardan kontrol edildi. Kanıt ile değerlendirme ayrı yazıldı.

## 🎬 Videoda anlattıklarımız

### 1. 🔒 🤖 Yapay zekâ destekli siber saldırılar

**Check Point yönetim sunucuları hedefte.** Tehdit istihbaratı şirketi GreyNoise, "GT13" adını verdiği bir saldırganın Check Point Security Management sunucularını hedef alan kampanyasını raporladı. Rapora göre en az 22 kuruluş hedefteydi ve faaliyet 99 IP adresinden yürütüldü. Saldırgan daha önce ele geçirilmiş 24 sunucudan veri topladı. Bu sunuculara gönderdiği toplu sertifika görevi ise başarısız oldu. Faaliyet 17 Ekim ile 2 Kasım arasında doğrulandı.

**ARTEX ve FBI uyarısı (ayrı olay).** FBI, 13 Kasım'da ARTEX adlı, yapay zekâ ajanlarıyla çalışan bir sızma testi aracının saldırganlarca kullanıldığı konusunda uyardı. Araç keşif, açık bulma, yetki yükseltme ve veri çalma adımlarını büyük ölçüde otomatik yapıyor. FBI'a göre bazı saldırılarda ilk hedeflemeden yetkili erişime üç saatten kısa sürede geçildi.

> ⚠️ **Kanıt değil, değerlendirme:** GreyNoise, Check Point kampanyasında yapay zekâ ajanlarının kullanıldığını zaman çizelgesindeki tuhaflıklardan **çıkarıyor**. Raporda elle yapılan işlemler de var. Saldırganın sunuculara ne zaman ve nasıl eriştiği belirlenemedi. Check Point kampanyası ile ARTEX **ayrı olaylardır**. Kaynaklar bu kampanyanın ARTEX ile yapıldığını söylemiyor.

**Neden önemli?** Ortada yeni bir saldırı türünden çok **hız ve ölçek** artışı var. Bilinen açıklar daha az teknik bilgiyle ve aynı anda birçok hedefe karşı kullanılabiliyor.

🔗 Kaynaklar: [SecurityWeek (24 Kasım 2026)](https://www.securityweek.com/check-point-security-management-servers-hacked-in-ai-assisted-campaign/) · [BleepingComputer: FBI uyarısı (15 Kasım 2026)](https://www.bleepingcomputer.com/news/security/fbi-warns-artex-ai-hacking-tool-is-powering-global-cyberattacks/)

### 💬 Haftanın tartışması *(yorum, haber değil)*

**Yapay zekânın yazdığı kodu satır satır okumadan canlıya alır mısın?**

Videoda biri "hayır" dedi, diğeri "çoğumuz en az bir kere aldı" diye itiraf etti. Kazanan yok. Siz hangi taraftasınız? Instagram'daki videonun altına **EVET** ya da **HAYIR** yazın.

### 📌 İpucu: Canlıya almadan önce 3 kontrol *(bizim önerimiz)*

Bu liste bir haber kaynağından gelmiyor, bizim önerimiz. Kod yapay zekâdan da gelse, insandan da gelse işe yarar.

1. **Gizli anahtarlar:** Kodda veya commit geçmişinde API anahtarı, parola ya da token kalmadığından emin olun. Bunları ortam değişkenlerinde veya bir gizli bilgi yöneticisinde tutun.
2. **Yetkiler:** Kod, veritabanı kullanıcısı ve servis hesapları yalnızca gereken kadar yetkiye sahip olsun. Yönetim panelleri internete açık olmasın.
3. **Bağımlılıklar:** Eklenen her paketin gerçekten var olduğunu, güvenilir olduğunu ve bilinen bir açığı olmadığını kontrol edin (ör. `npm audit`, `pip-audit`). Yapay zekâ bazen var olmayan paket adları önerebilir.

---

## ➕ Bu hafta diğer gelişmeler

| Etiket | Haber | Kaynak |
|---|---|---|
| 🛠️ 🤖 | **Anthropic'ten Claude Ship (beta):** Claude, GitHub'daki pull request'leri inceleyebiliyor, düzeltebiliyor ve ekibin yazdığı kurala izin veriyorsa rutin değişiklikleri onaylayabiliyor. İki yeni beta ajan var: CI hatalarını ve çakışmaları gideren **PR Steward** ile ekibin onay kuralını uygulayan **Claude Approvals**. PR Steward'ın PR onaylamayacak veya birleştirmeyecek şekilde tasarlandığı belirtiliyor. Team ve Enterprise planlarında kullanılabiliyor. | [claude.com (23 Kasım 2026)](https://claude.com/resources/articles/introducing-claude-ship) |
| 🤖 | **SenseTime, SenseNova U1.6'yı açık kaynak yaptı:** Görsel üreten model önce ilk taslağı çiziyor, sonra görseldeki yazı hatalarını kendisi bulup düzeltiyor. Bu özellik serinin 8B açık modeline ilk kez geldi. SenseTime'a göre API sürümü U1.6 Lite, yoğun infografik testi UltraTextBench'te bu özellikle 86,04'ten 92,28'e çıktı (yaklaşık %7). | [sensetime.com (24 Kasım 2026)](https://www.sensetime.com/cn/news/sensenova-u1-6-open-source-20261124-1152) |
| 💻 🤖 | **Anthropic, ana API'sini Claude ajanlarıyla Python'dan Rust'a taşıdı:** Claude, çekirdek istek yolunun ilk sürümünü yazdı. Yeni Rust sürümü, canlı trafikte eski Python sürümüyle karşılaştırılarak doğrulandı ve düzeltmeler mühendislerin incelemesinden geçti. Anthropic'e göre yeni sürüm istek başına yaklaşık %70 daha az işlemci gücü kullanıyor, ilk yanıt süresi (medyan) yaklaşık %20 kısaldı. Ekibin vardığı sonuç: "Darboğaz artık kod üretmek değil, doğrulamak." | [anthropic.com (25 Kasım 2026)](https://www.anthropic.com/research/migrating-api-to-rust) |
| 🔒 | **SAP'nin GitHub geliştirme ortamında güvenlik olayı:** SAP, GitHub geliştirme ortamında şüpheli faaliyet tespit ettiğini ve gerekli önlemleri aldığını açıkladı. Şirkete göre şu ana kadarki incelemede müşteri iş verilerine yetkisiz erişim kanıtı bulunmadı. Basında geçen çalınmış erişim anahtarları ve kaynak kod iddialarını SAP doğrulamadı. ⚠️ Gelişme sürüyor. | SAP açıklaması: [CyberInsider (27 Kasım 2026)](https://cyberinsider.com/sap-github-security-incident/) · İlk haber: [DER SPIEGEL (26 Kasım 2026)](https://www.spiegel.de/netzwelt/sap-wird-opfer-von-hackerangriff-a-6648b5ce-5d74-48dc-86ea-9469705bb91d) |

---

> 💬 Sizce bu haftanın en önemli gelişmesi hangisiydi? Instagram'daki videonun altına yazın!
>
> Bu sayfadaki hiçbir içerik yatırım veya güvenlik danışmanlığı değildir. Detaylar zamanla değişebilir, her haberin kaynağına göz atmanızı öneririz.
