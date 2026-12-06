# 🎙️ Gündem Masası #02 · 6 Aralık 2026 haftası

[⬅️ Tüm bölümler](../README.md)

> Haberler 30 Kasım – 1 Aralık 2026 arasında resmi ve güvenilir kaynaklardan kontrol edildi. Kanıt ile değerlendirme ayrı yazıldı.

## 🎬 Videoda anlattıklarımız

### 1. 🔒 🤖 Claude şifreleri kırdı mı? Kırmadı.

**Ne oldu?** Anthropic 30 Kasım'da, yayımlanmamış Claude modelleriyle bulunan dört makale duyurdu. Makalelerden biri, **kuantum sonrası (post-quantum)** şifreleme standartlarına (ML-KEM ve ML-DSA) karşı **teorik bir yöntem** anlatıyor. Algoritma **kuantum bilgisayarda** çalışıyor ve kazancı yalnızca **çok büyük anahtar boyutlarında** ortaya çıkıyor. Anthropic'e göre bugünkü boyutlarda mevcut yöntemlerden "dramatik biçimde yavaş".

**Pratik tehlike var mı?** Hayır. Anthropic, bağımsız kriptografi grubu CIRG ve haberi yapan CBS/AP ile Al Jazeera, bugün için pratik bir tehlike olmadığını söylüyor. Yani "şifreler kırıldı" doğru değil; bugün işe yaramayan teorik bir yöntem bulundu.

> ⚠️ **Kanıt değil, değerlendirme:** Anthropic, "yapılandırılmış kafeslere" (bu standartların dayandığı matematik) uzun vadeli güveninin azaldığını, bunun "sınırlı bir sinyal" olduğunu söylüyor. Diğer üç makale ise yapılandırılmamış kafeslere güveni artırıyor. CIRG, saldırının yakında iyileştirilmesinin makul bir beklenti olduğunu belirtiyor. PQShield'den Damien Stehlé duyurunun biçimini "kaotik" buldu (Al Jazeera). Dört makalenin kendisini değil, duyuruyu ve bağımsız yorumları aktarıyoruz.

🔗 Kaynaklar: [Anthropic X gönderisi (30 Kasım 2026)](https://x.com/AnthropicAI/status/2127538548119339339) · [CIRG açıklaması (30 Kasım 2026)](https://cirg.org/statements/1/) · [CBS/AP (30 Kasım 2026)](https://www.cbsnews.com/news/anthropic-claude-theoretical-encryption-crack-internet-security/) · [Al Jazeera (1 Aralık 2026)](https://www.aljazeera.com/economy/2026/12/1/anthropic-unveils-algorithm-that-could-theoretically-break-post-quantum-enc)

### 2. 🛠️ 🤖 AWS Project C2: yapay zekâ + matematiksel kanıt

**Ne oldu?** AWS, re:Invent'te **Project C2**'yi (Project Code Confidence) tanıttı. Araç, yapay zekâyı matematiksel kanıt aracı Lean ile birleştirip koddaki hataları arıyor. AWS'nin yazılı duyurusuna göre **22 açık kaynak projede 800'den fazla hata** buldu. Bulunan hatalar eşzamanlılık türünde: yarış durumları (iki işlemin aynı anda aynı veriye erişmesi) ve iş parçacığı güvenliği sorunları. Araç şimdilik sınırlı sayıda müşteriye **erken erişimle** açık.

> ⚠️ **Dikkat:** Sayı AWS'nin kendi açıklaması. eWeek'e göre sunumda "800'e yakın, tekrarlanabilir" hata denildi ve **sayı bağımsız olarak doğrulanmadı**. Başka araçlarla doğruluk karşılaştırması da yok.

**Neden önemli?** Bu kez yapay zekâ kod yazmıyor, yazılmış kodu denetliyor.

🔗 Kaynaklar: [AWS / aboutamazon.com: re:Invent 2026 haberleri (30 Kasım 2026)](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates) · [SiliconANGLE (30 Kasım 2026)](https://siliconangle.com/2026/11/30/at-reinvent-aws-accelerates-agentic-coding-with-mathematical-bug-hunting-tools-and-self-learning-agents/) · [eWeek (30 Kasım 2026)](https://www.eweek.com/news/aws-project-c2-bug-finder/)

---

## ➕ Bu hafta diğer gelişmeler

| Etiket | Haber | Kaynak |
|---|---|---|
| 🏢 🤖 | **Anthropic, yeni modelin ön eğitimini en az 6 hafta erteledi:** Bir sonraki modelin ön eğitiminin (pretraining) başlaması Kasım'dan Ocak'a kaydı. Ertelenen modelin çıkışı değil, eğitimin başlaması. Gerekçe bir olay değil, "daha yüksek bir standart"; Ocak'ta memnun kalınmazsa süre uzatılacak. Güvenlik, uyum ve izleme işlerine 100'den fazla çalışan daha kaydırılıyor. Eleştiri de var: CivAI'dan Yoon adımı "çok hızlı" buluyor, LawAI'dan Bullock ise Anthropic'in lobi faaliyetinin yazıyla çeliştiğini söylüyor (TechCrunch). | [Dario Amodei: We Must Pace the Frontier, Part 2 (Kasım 2026)](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) · [TechCrunch (30 Kasım 2026)](https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/) |
| 🔒 🤖 | **Anthropic ve Google: 18 yıllık sunucu açığını yapay zekâ buldu (şirketlere göre):** Açık, çoğu üreticinin sunucu yazılımı (UEFI) için kullandığı açık kaynak EDK II'nin ağdan önyükleme (PXE) sürücüsünde; kritik seviyede (CVE-2026-97631, CVSS 4.0: 9,5). Açık 22 Ekim'de duyurulmuştu; 30 Kasım'da yeni olan, Anthropic ve Google'ın yapay zekâ ile nasıl bulduklarını anlatması. "18 yıl" şirketlerin hesabı. Düzeltme koda Ekim'de girdi, ama cihazlara ulaşması sürüyor; Anthropic bunun aylar alacağını tahmin ediyor. | [Anthropic (30 Kasım 2026)](https://www.anthropic.com/research/server-firmware-vulnerability) · [TianoCore duyurusu](https://github.com/tianocore/edk2/security/advisories/GHSA-99cj-7hg9-mp4m) · [The Hacker News (1 Aralık 2026)](https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html) |
| 🏢 🤖 | **Anthropic hissesi 30 Kasım'da yaklaşık %16 yükseldi:** Hisse (`ANT`) 30 Kasım'ı 106,45 $ ile kapattı (+%15,86); bu, listelendiğinden beri en yüksek kapanış. Gün içi zirve (115,10 $, 19 Kasım) aşılmadı. Yükselişin nedeni kaynaklarda belirtilmiyor. *Yatırım tavsiyesi değildir.* | [Yahoo Finance (1 Aralık 2026)](https://finance.yahoo.com/markets/stocks/article/anthropic-stock-adds-350b-in-3-days-and-heads-for-a-record-close-193715468.html) · [StockAnalysis: geçmiş fiyatlar](https://stockanalysis.com/stocks/ant/history/) |
| 🛠️ 🤖 | **AWS, ekipler için Kiro Crew'u tanıttı:** AWS, re:Invent'te ekipler için Kiro Crew'u ve yeni Amplify'ı duyurdu. Genel kullanıma açılış durumu kaynakta belirtilmedi; Amplify için SiliconANGLE "yakında" diyor. | [AWS / aboutamazon.com (30 Kasım 2026)](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates) · [SiliconANGLE (30 Kasım 2026)](https://siliconangle.com/2026/11/30/at-reinvent-aws-accelerates-agentic-coding-with-mathematical-bug-hunting-tools-and-self-learning-agents/) |

---

> 💬 Sizce bu haftanın en önemli gelişmesi hangisiydi? Instagram'daki videonun altına yazın!
>
> Bu sayfadaki hiçbir içerik yatırım veya güvenlik danışmanlığı değildir. Detaylar zamanla değişebilir, her haberin kaynağına göz atmanızı öneririz.
