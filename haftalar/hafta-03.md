# 🎙️ Gündem Masası #03 · 13 Aralık 2026 haftası

[⬅️ Tüm bölümler](../README.md)

> Haberler 7–11 Aralık 2026 arasında resmi ve güvenilir kaynaklardan kontrol edildi. Kanıt ile değerlendirme ayrı yazıldı.

## 🎬 Videoda anlattıklarımız

### 1. 🔒 💻 NemesIIS: yaması çıktı, ertesi gün saldırı başladı

**Ne oldu?** Microsoft 8 Aralık'ta, **.NET Framework üzerinde IIS altında çalışan ASP.NET**'teki kritik bir açığı (CVE-2026-142748) yamaladı. Açık, **giriş yapmadan uzaktan kod çalıştırmaya** izin veriyor; "NemesIIS" adını araştırmacılar verdi. Güvenlik firması Huntress, 9 Aralık'ta saldırıların başladığını gördü. ABD siber güvenlik kurumu CISA da açığı aynı gün "aktif olarak istismar edilen açıklar" (KEV) kataloğuna ekledi.

**Ne kadar yaygın?** Huntress'in 10 Aralık güncellemesine göre yaklaşık **3.247 sunucu** (2.945 kurum) etkilendi. Bu sayı yalnızca Huntress'in kendi müşteri ağında gördüğü sunucular; dünyadaki toplam değil.

**Ne yapmalı?** Windows sunucuda .NET Framework üzerinde ASP.NET çalıştırıyorsan 8 Aralık tarihli .NET Framework güvenlik güncellemesini kur ve sunucuyu yeniden başlat. **ASP.NET Core etkilenmiyor.**

> ⚠️ **Dikkat:** Huntress ve CERT-EU, açıkta kalmış sunucularda makine anahtarlarının (machine key) ve web.config'teki gizli değerlerin de yenilenmesini öneriyor; bu öneri Microsoft'un kendi metninde görülmedi. Aynı hafta konuşulan başka bir IIS açığı (CVE-2026-145705) bu haberden ayrıdır.

🔗 Kaynaklar: [Huntress raporu (9 Aralık 2026, güncellemeler 10 Aralık)](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet) · [CISA KEV kataloğu](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Microsoft güvenlik kılavuzu](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748) · [Help Net Security (9 Aralık 2026)](https://www.helpnetsecurity.com/2026/12/09/nemesiis-cve-2026-142748-december-2026-patch-tuesday/)

### 2. 🤖 🇹🇷 TÜBİTAK'ın Türkçe dil modeli BİLGE indirmeye açıldı

**Ne oldu?** TÜBİTAK BİLGEM'in Türkçe dil modeli ailesi BİLGE, 11 Aralık'ta bilge.gov.tr'deki "Açık Modellerimiz" sayfasından kullanıma açıldı; açılışı Sanayi ve Teknoloji Bakanı Mehmet Fatih Kacır duyurdu. Üç model indirilebiliyor: **Bilge-9B-base**, **Bilge-embedding-1B** ve çeviri modeli **Bilge-gemma3-27B-translate**. İndirmek için ad ve e-posta formu doldurulup lisans kabul ediliyor.

**Sohbet uygulaması değil.** BİLGE'nin canlı bir sohbet hizmeti yok: model indirilip kişinin ya da kurumun kendi bilgisayarında veya sunucusunda çalıştırılıyor. Model senin sisteminde çalıştığı için yazdıkların TÜBİTAK'a gitmiyor.

> ⚠️ **Dikkat:** 27 milyar parametreli çeviri modeli Google'ın açık modeli **Gemma 3** üzerine kurulu; bu yüzden ailenin tamamı için "tamamen yerli" demek doğru değil. Basında geçen eğitim verisi (yaklaşık 1 trilyon Türkçe kelime) ve test puanları TÜBİTAK'ın kendi açıklaması, bağımsız olarak doğrulanmadı. Bazı haberlerde geçen 122 ve 37 milyar parametreli modeller resmi sayfada yok. Sayfada "yeni modeller hazırlanıyor" notu var.

🔗 Kaynaklar: [bilge.gov.tr: Açık Modellerimiz (11 Aralık 2026)](https://bilge.gov.tr/acik-modellerimiz/) · [Yeni Ankara (11 Aralık 2026)](https://www.yeniankara.com.tr/guncel/bilge-nedir-nasil-kullanilir-tubitakin-turkce-yapay-zeka-modelinin-ozellikleri-193527)

---

## ➕ Bu hafta diğer gelişmeler

| Etiket | Haber | Kaynak |
|---|---|---|
| 🤖 🛠️ | **Google'ın Gemini ajanında Claude modelleri de seçilebiliyor:** Gemini ajanı Gmail, Docs ve Sheets gibi uygulamalar arasında çok adımlı işleri kullanıcı adına yürütüyor; "minis" adlı özel görev ajanları önizlemede. Sundar Pichai'nin yazısına göre ajan işletmeler için web ve mobilde dünya geneline açılıyor; kurum yöneticileri ajana Anthropic'in Claude Opus 5.5 ve Sonnet 5.5 modellerini de ekleyebiliyor, OpenAI modelleri önizleme olarak sırada. Açılış kademeli; kişisel Google hesapları şimdilik kapsam dışı. | [Google Workspace (10 Aralık 2026)](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace) · [Sundar Pichai, blog.google (9 Aralık 2026)](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion) |
| 🤖 🔒 | **Microsoft'tan şifre kıran yapay zekâya yasal sınır çağrısı:** Microsoft Başkanı Brad Smith, şifrelemeyi kırmak için tasarlanmış yapay zekâ uygulamalarının özel şirketlerce kullanıma sunulmasına net sınırlar konmasını istedi; ABD Kongresi'ne 2027'nin ilk yarısında kapsamlı bir yapay zekâ güvenliği yasası çıkarması çağrısında bulundu. Bu bir şirketin politika önerisi; yasa çıkmış ya da kesinleşmiş değil. | [Microsoft: AI safety can't wait (8 Aralık 2026)](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/) |
| 🤖 🔒 | **Anthropic'in kullanım politikası: Claude ile yaygın şifrelemeyi kırma yöntemi geliştirmek yasak:** 8 Aralık'ta yürürlüğe giren politika, gerçek sistemlerde kullanılan şifrelemeyi kırmak için yeni ya da geliştirilmiş yöntem üretmeyi yasaklıyor; şifrelemeyi öğrenmek, yayımlanmış çalışmaları açıklamak ve yeni şifreleme tasarlamak serbest. Maddenin bu sürümde mi eklendiği doğrulanamadı. | [Anthropic Kullanım Politikası (yürürlük: 8 Aralık 2026)](https://www.anthropic.com/legal/aup) |
| 🔒 🤖 | **Kaspersky: sahte yapay zekâ uygulaması saldırıları üç katına çıktı:** Kaspersky'nin yıl sonu verilerine göre (Kasım 2025 – Ekim 2026) ChatGPT, Claude, Gemini, DeepSeek ve Cursor gibi popüler araçlar gibi görünen zararlı yazılım ve istenmeyen uygulama saldırıları 2025 düzeyinin üç katına çıktı. Ayrıca günde ortalama 522 bin zararlı dosya tespit edildi (bu genel bir sayı, yalnızca sahte yapay zekâ araçlarına ait değil). Öneri: yapay zekâ araçlarını yalnızca resmi sitesinden ya da uygulama mağazasından indirin. | [Kaspersky basın bülteni (8 Aralık 2026)](https://www.kaspersky.com/about/press-releases/kaspersky-numbers-of-the-year-2026-522000-malicious-files-blocked-daily-and-a-threefold-increase-in-attacks-by-fake-ai-tools) |
| 🔒 🏢 | **Nestlé, Woolworths, LG Energy Solution ve WHI'de siber güvenlik olayları:** **Nestlé** olası bir siber güvenlik olayını dış uzmanlarla araştırdığını, faaliyetlerinin etkilenmediğini açıkladı; veri çaldığını ve fidye istediğini söyleyen hacker gruplarının iddiaları doğrulanmadı. **Woolworths** (Avustralya), 4 Aralık'ta yaklaşık 14 milyon müşteri kaydını etkileyen sızıntıyı duyurdu; 8 Aralık'taki ikinci olaydan sonra çevrim içi alışverişi durdurdu, mağazalar açık. **LG Energy Solution**'ın 15 batarya fabrikasında 6 Aralık'taki saldırı sonrası duran üretim, 9 Aralık akşamı tamamen yeniden başladı. **WHI Holdings** (Japonya), yan şirketindeki veri sızıntısının ardından 15 Aralık'taki Tokyo halka arzını geri çekti. Olayların birbiriyle bağlantılı olduğuna dair bir işaret yok. | [BleepingComputer: Nestlé](https://www.bleepingcomputer.com/news/security/nestl-investigates-cyberattack-claimed-by-two-hacking-groups/) · [ABC News: Woolworths (10 Aralık 2026)](https://www.abc.net.au/news/2026-12-10/woolworths-cyber-attack-dec-10/107482302) · [Seoul Economic Daily: LG (9 Aralık 2026)](https://en.sedaily.com/economy/2026/12/09/lg-energy-solution-restarts-all-15-global-plants-87-hours) · [Al Jazeera: WHI (7 Aralık 2026)](https://aljazeera.com/economy/2026/12/7/japans-biggest-ipo-of-2026-suspended-after-cyberattack) |
| 🏢 🤖 | **Nvidia gecikmeli çeyrek raporunu sundu:** Nvidia, iç kontrollerdeki zayıflık nedeniyle ertelediği çeyrek raporunu (10-Q) 9 Aralık'ta ABD Menkul Kıymetler ve Borsa Komisyonu'na (SEC) sundu. Basına göre rapor, Tayvan'da ihracat kısıtlamalı ürünlerin bir müşteriye yapılan bazı teslimatlarının incelendiğini ve olası cezaların "önemli olabileceğini" söylüyor; tutar verilmemiş. *Yatırım tavsiyesi değildir.* | [SEC: Nvidia 10-Q (9 Aralık 2026)](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm) · [implicator.ai (10 Aralık 2026)](https://www.implicator.ai/nvidia-taiwan-deliveries-export-fines/) |

---

> 💬 Sizce bu haftanın en önemli gelişmesi hangisiydi? Instagram'daki videonun altına yazın!
>
> Bu sayfadaki hiçbir içerik yatırım veya güvenlik danışmanlığı değildir. Detaylar zamanla değişebilir, her haberin kaynağına göz atmanızı öneririz.
