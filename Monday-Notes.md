## Week 1 — 9 February

## Week 2 — 16 February

### User history / service / search / profile / community başlıkları
- User history
- Service (offer/need)
- Search limitations
- Semantic search
- Profile based need match
- Offer çeşitliliği
- More than one location (multi-location)
- Extraordinary offers = net credit count (hours)
- Commenting, değerlendirme (rating)
- Profili çeşitlendirme / derinleştirme
- Servis oluştururken fikir sunma
- Oluşturulan servisin görülmemesi (BUNU İSTEMİYORUZ DİYE ANLADIM)
- Profil doldurmaya teşvik (badges etc.)

---

### Bir servis için “öne çıkarma” (ranking) algoritması nasıl olmalı?

### Kullanılacak sinyaller (senin listene göre)
- **En son ne zaman servis verdi** (aktiflik / freshness)
- **Ne zaman kayıt oldu** (yeni yetenek teşviki / new user boost)
- **Rating**
- **Distance**
- **Showcase by editors/moderators** (Editors’ Pick)

### (AI Suggestion) Basit bir scoring iskeleti
> **Not:** Aşağıdaki formül *toplantı notundan değil*, benim önerdiğim **AI taslak** yaklaşımıdır (placeholder).  
> Amaç: sinyalleri tek bir “ranking score” altında birleştirmek için başlangıç noktası vermek.

- `FinalScore = w1*Relevance + w2*Rating + w3*Distance + w4*Freshness + w5*NewUserBoost + w6*EditorBoost`

> **(AI Suggestion) Relevance açıklaması:** “Relevance” burada *semantic match + profile/interest alanı uyumu (tag geçmişi)* olarak düşünülebilir.

---

### Search engine için rating nasıl olmalı? (tasarım notları)
- İçerik/ilan kalitesi (açıklama doluluğu, tag uygunluğu)
- Kullanıcı reputasyonu (tamamlanma/iptal oranı, rapor/şikayet sinyalleri)
- Kişiselleştirme (ilgi alanları + geçmiş tag’lere göre reco)
- Diversity / exploration: daha önce hiç önerilmemiş servis türlerini zaman zaman öne çıkar

---

### Admin Panel

### Graph of community (Social Network Analysis)
- “Kim kimden ne kadar aldı/verdi” grafiği (directed weighted graph)
- Metrikler:
  - Betweenness centrality
  - Eigenvector / degree centrality
- PageRank algorithm (etki / güven / network importance sinyali)

### Moderation / operasyon metrikleri
- Admin panelde **hangi post ne kadar bekledi?** (pending time)
- Editors pick yönetimi
- Uzun süre gelmeyene offer et (re-engagement)
- Etkinlik gereklilikleri (policy/rule enforcement)

### Net–brüt saat mantığı
- Net vs brüt saat (fındık toplama örneği gibi)
- Extraordinary offer → net credit count ile ilişkilendirme

---

![IMG_5854](https://github.com/user-attachments/assets/3ae724ac-4e93-4432-925c-5e0df9e3bbd9)

## Week 3 — 23 February

### Milestone yönetimi
- Milestone = **date + deliverable**
- Milestone’larınızın çok olması lazım
- Müşteriye sunacağımız ML sayısı:
  - Müşteriye gösterilecek milestone’lar
  - Kendi internal milestone’larımız (biz ekleyeceğiz)

---

### Presentation (iletişim & demo stratejisi)

### Ne sunarsam iyi communicate kurarım?
- 2–3 fikir oluştur → mock ile sun → müşteri ilgilenmezse bile feedback toplarsın
- “Unknown → known” ilerle: belirsiz feature’ları açıkça işaretle
- “Sessizlik istemiyoruz”: altyapı var ama feature göstermezsen proje “nothing” görünür

### Sunum planı
- Senaryo: neyi uçtan uca göstereceğiz?
- Kim sunacak?
- Not-taker kim?
- Müşteriyi “kartal gibi” izleyen kim? (reaksiyon/soru yakalama)
- Data hazırlığı: demo dataset nasıl hazırlanacak?
- Mobile deployment: ilk presentation’da beklenti (en azından plan + mock + pipeline)

---

### Engineering process notları
- Pull requestlerde ciddi olun
- Main branch’i protect edin
- Her şey PR’dan geçsin
- PR convention’larınız belli olsun
- Recommendation algoritması: fikri çıkar → planla (implementation sonra)

## Week 4 — 2 March

### Genel konuşma (presentation delivery)
- “Few features” istemiyorum: az ama **anlamlı ve uçtan uca** değer gösteren bir akış.
- Senaryonun **consistent** olması (uçtan uca aynı hikâye, kopmayan flow).
- **Username’ler realistic** olmalı (demo data gerçekçi).
- Sunan kişi **situasyona hakim** olmalı (akışı ezbere değil, gerçekten biliyor gibi).
- Audience ile **engaged**

### Gruba konuşma (demo setup & flow)
- “Hareket halinde” (mobile) yaptığım aktiviteler ile “big ekran” (desktop/presentation) aktiviteleri farklı → **rolleri ayır**.
- Sistem hedefi: **offer management** → bunu “smooth” göstereceğiz.
- **Login yasak**

### Development progress & PR disiplini
- “Development progress nasıl gidiyor?” sorusuna net cevap verecek görünürlük:  
  - issue → branch → PR → review 
- PR için kriterler olmalı:
  - Review (en az 1 reviewer)
  - PR yapan kişi “occupied” etmemeli (tek PR ile herkesi kilitleme / küçük PR)
  - Unit test beklentisi (en azından kritik akışlar)
- “PR becerilerim olması gerekiyor” → PR açıklaması, scope yönetimi, küçük commit’ler.
- **UNIT TESTs** is must!

## Week 5 — 9 March

### Presentation
---

## Week 6 — 16 March

### Bizim gruba konuşması

#### AI ile çalışma ve ekip içi kontrol
- AI ile çalışırken işler bir noktadan sonra kontrolümüzden çıkabilir.
- Evet, herkesin kendine özgü bir rolü var; ancak bir süre sonra takım üyeleri birbirinin ne yaptığını tam olarak bilmiyor olabilir.

#### PR mantığı ???
- PR'ı nasıl açıyoruz?

#### Milestone
- “Bir dahaki milestone ne zaman?”
- “Milestone’larımız neler?”
- Milestone’ların net bir mantığı olmalı.
- Her milestone:
  - belirli bir tarihe sahip olmalı,
  - belirli deliverable'lar içermeli.

#### Recommendation algorithm planning
- Recommendation algorithm için yapılması gereken çok fazla şey var.
- İçinde birden fazla milestone barındırıyor.
- Bu yüzden belirli bir tarihe kadar çalışır bir hale gelmesi gerekiyor.
- Bunun için:
  - MVP tanımı yapılmalı,
  - net bir senaryo belirlenmeli,
  - data cleaning yapılmalı,
  - mock data yeterince zengin hale getirilmeli.

#### Issue ve milestone ilişkisi
- Milestone açıp bazı issue’ları o milestone’a bağlamalıyım.
- Eğer işler yetişmezse şunları açıkça gösterebilmeliyim:
  - neden tamamlanmadı,
  - ne kadarı tamamlandı,
  - kalan kısmı nasıl kurtaracağız.
- Buradaki temel konu **planlama**.

#### Deadline discipline
- Kendimize koyduğumuz deadline’ları aşmamamız gerekiyor.
- Eğer risk varsa bunu önceden milestone ve plan üzerinden görünür hale getirmeliyiz.

#### Roadmap feedback
- Roadmap beğenilmedi.
- Daha mantıklı, tarih bazlı, deliverable odaklı ve gerçekçi bir roadmap hazırlanması gerekiyor.

## Week 7 — 23 March

### User experience ve son hafta değerlendirmesi
- Hocanın sorusu üzerine, son hafta boyunca **user experience’i geliştirmek için neler yapıldığını** konuştuk.
- Yapılan geliştirmeler ve ekip içindeki katkılar üzerinden geçildi.

### PR ve kod inceleme
- Herkesin açtığı PR’lar ve yazdığı kodlar rastgele incelendi.
- Amaç, herkes yazdığı kodun ne olduğunu biliyor mu?

### Recommendation system beklentisi
- Hoca, **önümüzdeki hafta recommendation sisteminin çalıştığını görmek istediğini** açıkça söyledi.
- Yani artık bu konunun sadece fikir veya plan seviyesinde değil, **gösterilebilir bir çıktı** seviyesinde olması bekleniyor.

### Milestone ve risk yönetimi
- Oluşturduğumuz milestone’ların deadline’ına yetişemezsek ne yapacağımızı da düşünmemiz gerektiği konuşuldu.
- Bu noktada hocanın özellikle vurguladığı konu:
  - her zaman bir **backup plan / plan B** olması gerektiği,
  - riskli işlerin tek bir senaryoya bağlı bırakılmaması gerektiği oldu.

## Week 8 — 30 March

### Planlama ve tracking odağı
- Bu derste öğrenmemiz gereken temel konulardan birinin yalnızca kod yazmak değil, aynı zamanda **planlama** ve **tracking** süreçlerini doğru yürütmek olduğu vurgulandı.
- Proje sürecinde yapılan işlerin nasıl takip edildiği ve bu ilerlemenin nasıl görünür hale getirildiği üzerinde duruldu.

### PR review yaklaşımı
- PR review yapılırken yalnızca kodun çalışıp çalışmadığına bakmanın yeterli olmadığı konuşuldu.
- İnceleme sırasında özellikle şu noktaların kontrol edilmesi gerektiği vurgulandı:
  - yapılan değişikliğin **PR description ile uyumlu olup olmadığı**,
  - kodun gerçekten anlatılan işi yapıp yapmadığı,
  - katkıyı yapan kişinin yazdığı kodu anlayıp anlamadığı.
- Sadece Copilot veya başka AI araçlarına sormanın yeterli olmadığı, yazılan kodun mutlaka anlaşılması ve doğrulanması gerektiği belirtildi.

### PR’larda unit test beklentisi
- Açılan PR’ların yalnızca implementasyonu değil, mümkün olan durumlarda **unit testleri** de içermesi gerektiği konuşuldu.
- Bunun hem kod kalitesi hem de review sürecinin sağlıklı ilerlemesi açısından önemli olduğu vurgulandı.

### Milestone ve issue tracking
- Milestone’lar ve issue’lar üzerinden tracking yapılıyor olsa da bunun tek başına yeterli olmadığı belirtildi.
- Özellikle issue atanan kişilerin gerçekten ilerleme kaydedip kaydetmediğinin nasıl takip edileceği sorusu öne çıktı.
- Yani tracking sadece planlanan işleri listelemek değil, bu işlerin aktif olarak ilerleyip ilerlemediğini de görünür kılmak anlamına geliyor.

## Week 9 — 6 April

### Mobil tarafın güçlendirilmesi
- Projenin **mobil feature’larla daha güçlü şekilde desteklenmesi** gerektiği konuşuldu.
- Mobil tarafın ikincil bir alan gibi kalmaması, ürün deneyiminin görünür bir parçası haline gelmesi gerektiği vurgulandı.

### Feedback mekanizmasının önemi
- Sistemdeki **feedback** kısmının daha güçlü olması gerektiği belirtildi.
- Kullanıcı deneyimini ve etkileşimi daha iyi yansıtan bir yapı kurulmasının önemli olduğu konuşuldu.

### Ortam ve deneyimin yansıtılması
- Platformun sunduğu ortamın ve kullanıcıya verdiği deneyimin daha iyi yansıtılması gerektiği ifade edildi.
- Yani sistemin sadece teknik olarak çalışması değil, aynı zamanda kullanıcı açısından güçlü ve anlaşılır bir deneyim sunması bekleniyor.

### Mobil cihazlar için medya desteği
- Resim ve video gibi içeriklerin özellikle **mobil cihazlar açısından oldukça olası ve önemli kullanım alanları** olduğu konuşuldu.
- Bu nedenle medya destekli etkileşimlerin mobil kullanım senaryoları içinde düşünülmesi gerektiği belirtildi.

### Tarih bilgisi ve tracking özellikleri
- Sisteme **tarih bilgisi** ve **tracking özellikleri** eklenmesinin faydalı olacağı konuşuldu.
- Takip edilmesi değerli olabilecek bazı noktalar şunlar olarak düşünüldü:
  - hangi tür aktivitelerin ne zaman gerçekleştiği,
  - hangi içerik veya aksiyonların daha çok ilgi gördüğü,
  - hangi alanların neredeyse hiç rağbet görmediği.
- Bu tür bilgilerin daha anlaşılır hale gelmesi için:
  - grafikler,
  - timeline yapıları,
  - ve benzeri görsel tracking mekanizmaları kullanılabileceği belirtildi.