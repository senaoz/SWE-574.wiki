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

![IMG_5854](https://github.com/user-attachments/assets/085400ac-0244-4593-87f2-73f831f5b9a2)

## Week 3 — 2 March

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