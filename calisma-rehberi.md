# Makine Öğrenmesi Sunumu — 4 Konuşmacı Çalışma ve Öğrenme Rehberi

**Tarih:** 15 Aralık Salı  
**Hedef Kitle:** Veri Bilimi ve Analitiği 1. Sınıf  
**Sunum Dosyası:** `sunum.html` *(Çift tıklayıp Chrome / Edge / Firefox ile açın — internet gerektirmez!)*

---

## Sunumu Tahtada Kullanma Kısayolları

- `→` / `←` veya `Space`: Sonraki / önceki slayt
- `F`: Tam ekran modu (tahtada sunuma başlarken basın)
- `N`: **Konuşmacı Notları** panelini aç/kapa *(evde çalışırken açın, sunumda kapalı tutun)*
- `G`: Tüm 29 slaytı 4 konuşmacıya göre gruplanmış ızgara görünümünde açar
- Üstteki **1 / 2 / 3 / 4** renkli sekmelere tıklayarak doğrudan ilgili konuşmacının ilk slaytına atlayabilirsiniz.

---

## Konuşmacı 1 — Tarihçe, Temel Mantık ve Veri (Slayt 1–6 | ~6–7 dk)

**Görevin:** Sınıfı konuya ısındırmak, işin tarihçesini vermek ve Veri Bilimi öğrencilerine verinin neden her şeyin temeli olduğunu oturtmak.

### Slayt Slayt Ne Anlatacaksın?
1. **Slayt 1 (Kapak):** 4 kişilik yol haritasını 30 saniyede tanıt.
2. **Slayt 2 (Alan Turing & Cahit Arf):**
   - **Alan Turing (1950):** *"Makineler düşünebilir mi?"* sorusu ve Turing Testi.
   - **Cahit Arf (1959):** *"Cebimizdeki 10 TL'nin arkasında resmi olan Türk matematikçi!"* diyerek dikkat çek. 1959'da Erzurum Atatürk Üniversitesi'nde *"Makine Düşünebilir mi ve Nasıl Düşünebilir?"* konferansını verdiğini; makinelerin mantık ve hesapta insanı geçebileceğini ama **estetik yargı ve sezginin** insanı ayıran asıl fark olduğunu yıllar önce söylediğini vurgula.
3. **Slayt 3 (1950 → 2026 Kronoloji):** Çok detaya girme, sadece kırılma yıllarını say: 1950'ler fikir → 70-80'ler AI Kışları → 2012 Derin Öğrenme → 2017 Transformer → 2022 LLM → 2026 Ajanlar ve Karar Modelleri.
4. **Slayt 4 (Klasik Programlama vs. ML):** En kritik fark: Klasikte kuralı insan yazar (`if/else`), ML'de veriyi ve sonucu veririz, **kuralı makine kendi çıkarır**. Sağdaki matruşka şemasını (AI ⊃ ML ⊃ DL ⊃ LLM) göster.
5. **Slayt 5 (Veri: İşin Yakıtı):** *"Garbage In, Garbage Out"* (Çöp girerse çöp çıkar). Veri bilimcilerin zamanının %70-80'inin veri temizleme ve doğru özellik (feature) seçmekle geçtiğini söyle.
6. **Slayt 6 (Train / Test Ayrımı):** Neden verinin %20'sini gizleriz? Sınavda çıkacak soruları önceden verirsen öğrenci öğrenmez, ezberler.

> **Konuşmacı 2'ye Pas Cümlesi:** *"Veriyi temizledik ve Eğitim/Test diye ayırdık. Peki makine bu veriden tam olarak **nasıl** öğreniyor? Sözü 2. arkadaşımıza bırakıyorum."*

---

## Konuşmacı 2 — Makine Nasıl Öğrenir? (Slayt 7–12 | ~6–7 dk)

**Görevin:** 3 temel öğrenme türünü günlük hayat örnekleriyle öğretmek ve Bölüm 4'ün temeli olan **Pekiştirmeli Öğrenme (RL)** ile **Ezberleme (Overfitting)** kavramlarını oturtmak.

### Slayt Slayt Ne Anlatacaksın?
7. **Slayt 7 (3 Ana Paradigma):** Etiket var mı yok mu? Denetimli (cevap anahtarlı), Denetimsiz (etiketsiz keşif), Pekiştirmeli (ödül-ceza).
8. **Slayt 8 (Regresyon):** Çıktı bir **sayı** ise regresyondur (ev fiyatı, sıcaklık, satış tahmini). Grafikteki noktaların arasından geçen çizgiyi göster.
9. **Slayt 9 (Sınıflandırma):** Çıktı bir **kategori/etiket** ise sınıflandırmadır (spam/normal, kredi onay/red). Sağdaki Karar Ağacını "20 Soru oyunu gibi" diyerek anlat.
10. **Slayt 10 (Denetimsiz Öğrenme):** Etiket yok. İki örnek ver: Müşterileri gruplama (**Kümeleme**) ve kredi kartında gece 3'te başka ülkeden yapılan şüpheli harcamayı yakalama (**Anomali Tespiti**).
11. **Slayt 11 (Pekiştirmeli Öğrenme — RL):** Ajan → Ortam → Eylem → Ödül/Ceza döngüsü. Satranç/AlphaGo örneğini ver ve *"Bu ödül-ceza fikrini aklınızda tutun, 4. bölümde tekrar karşımıza çıkacak"* diye ipucu at.
12. **Slayt 12 (İnteraktif Overfitting):** Tahtada **3 butona sırayla tıkla!**
    - *Underfitting:* Hiç çalışmamış öğrenci.
    - *İdeal Genelleme:* Mantığını öğrenen öğrenci.
    - *Overfitting:* Sadece geçmiş soruları şıklarıyla ezberleyen öğrenci.
    - Ekstra 1 cümle: *"100 kişiden 99'u sağlıklıysa herkese 'sağlıklı' diyen model bile %99 doğru görünür; yani tek başına doğruluk (accuracy) yanıltıcıdır."*

> **Konuşmacı 3'e Pas Cümlesi:** *"Klasik ML tablolarla harika çalışıyor. Peki fotoğraf, ses ve insan dili gibi çok daha karmaşık verileri nasıl işleyeceğiz? Söz 3. arkadaşımızda."*

---

## Konuşmacı 3 — Yapay Sinir Ağları, Derin Öğrenme ve LLM (Slayt 13–18 | ~6–7 dk)

**Görevin:** Klasik ML'den ChatGPT/Claude/Gemini dünyasına köprü kurmak ve **Slayt 18'deki 4 sınırla** topu doğrudan 4. konuşmacıya bırakmak.

### Slayt Slayt Ne Anlatacaksın?
13. **Slayt 13 (Yapay Sinir Ağları):** Nöron, katmanlar ve ağırlıklar (weights). Müzik mikseri düğmeleri analojisini kullan. Katman sayısı artınca **Derin Öğrenme** olduğunu söyle.
14. **Slayt 14 (Backpropagation Mantığı):** Formül yok! 4 adım: Tahmin et → Hatayı ölç → Geriye dönüp sorumlu ağırlıkları bul → Düzelt. Gözü kapalı basket atan sporcu analojisi.
15. **Slayt 15 (Görüntü İşleme — CNN):** Bilgisayar fotoğrafı piksel sayıları olarak görür; katman katman kenar → doku → nesne çıkarımı yapar.
16. **Slayt 16 (NLP & Transformer 2017):** **Token** (kelime parçası) ve **Embedding** (anlamı taşıyan sayı vektörü — *Bölüm 4'te RAG'ın temeli!*). 2017'de **Attention** mekanizmasının cümledeki kelimeler arası bağı nasıl çözdüğünü kedi-bardak örneğiyle anlat.
17. **Slayt 17 (Üretken AI & LLM):** Tahmin etmekten **üretmeye** geçiş. Ama perde arkasında LLM'in kelime kelime (*otoregresif*) bir sonraki en olası token'ı tahmin ettiğini vurgula.
18. **Slayt 18 (LLM'lerin 4 Büyük Duvarı — Final Pası!):**
    1. Güncel/şirket içi veriyi bilmez.
    2. Bilmediğinde uydurur (**Halüsinasyon**).
    3. Tek başına aksiyon alamaz (sadece metin yazar).
    4. Basit bir karar için bile kelime kelime üretmek yavaş ve pahalıdır.

> **Konuşmacı 4'e Pas Cümlesi:** *"İşte bu 4 duvar yüzünden 2026'da artık sadece 'model' konuşmuyoruz, o modelin etrafına kurulan sistemleri konuşuyoruz. Büyük final için söz 4. arkadaşımızda!"*

---

## Konuşmacı 4 (SEN) — Özel Öğrenme ve Sunum Rehberi (Slayt 19–29 | ~12–15 dk)

Senin bölümün hem sunumun yıldızı hem de **kendi öğrenme hedefin**. Aşağıda her kavramın gerçekten ne olduğunu, nasıl birbirine bağlandığını ve tahtada nasıl anlatacağını özetledim.

### 1. RAG (Retrieval-Augmented Generation) — Slayt 20
- **Gerçekte nedir?** LLM'e dışarıdan bilgi enjekte etme mimarisidir. Önce kendi PDF'lerini/dokümanlarını parçalara (chunk) böler, **Embedding** (sayı vektörü) haline getirip bir **Vektör Veritabanı**'na (örn. Pinecone, Chroma, pgvector) kaydedersin. Kullanıcı soru sorduğunda soru da vektöre çevrilir, anlamca en yakın parçalar bulunur (**Retrieve**) ve LLM'in promptuna eklenip cevap ürettirilir (**Generate**).
- **Tek cümlelik analoji:** *"Modele ezberletmek yerine açık kitap sınavına sokmak."*

### 2. Fine-Tuning (İnce Ayar) vs. RAG — Slayt 21
- **Gerçekte nedir?** Hazır bir temel modelin (base model) ağırlıklarını kendi özel veri setinle biraz daha eğitmektir. Bugün genelde tüm milyarlarca ağırlığı değil, **LoRA** gibi tekniklerle sadece küçük bir ek katmanı güncelleriz (çok daha ucuz).
- **Kritik fark:** Yeni/sık değişen *bilgi* için **RAG**; yeni *üslup, format, alan jargonu veya davranış* için **Fine-Tuning** kullanılır.
- **Tahta ipucu:** Slayt 21'deki 3 senaryo butonuna tıklayarak sınıfa *"Sizce burada hangisini seçeriz?"* diye sorup cevabı aç!

### 3. AI Pipeline (Boru Hattı) — Slayt 22
- **Gerçekte nedir?** Tek bir dev prompt yerine işi deterministik/yarı-deterministik aşamalara bölmektir: `Girdi Temizliği → Sınıflandırma/Yönlendirme → RAG → LLM → Format/Güvenlik Kontrolü → Çıktı`.
- **Neden önemli?** Hata olduğunda hangi adımın bozulduğunu görebilirsin ve her adımda en uygun maliyetli aracı kullanabilirsin.

### 4. AI Agents (Yapay Zeka Ajanları) — Slayt 23
- **Gerçekte nedir?** LLM'e **araç (Tool)** çağırma yeteneği ve bir **döngü (Loop)** verilmiş halidir. Pipeline'da adımlar sabittir; Agent'ta ise hedefi verirsin, hangi aracı kaç kez çağıracağına model kendi karar verir (`Planla → Araç Kullan → Sonucu Gözlemle → Hata varsa Düzelt`).

### 5. Jev & Karar Modelleri (System 1 vs. System 2) — Slayt 24
- **Gerçekte nedir?** Eylül 2026'da **TypeSafe AI** (eski OpenAI araştırmacısı Diogo Almeida) tarafından duyurulan yeni nesil bir **karar modeli**.
- **LLM'den temel farkı:** ChatGPT/Claude gibi kelime kelime (*otoregresif*) metin üretmez, sohbet etmez. Daniel Kahneman'ın hızlı/sezgisel düşünme (**System 1**) kavramı gibi; uygulamanın o anki durumunu (*state*) ve tipli soruları (`Seçenek`, `Skor`, `Evet/Hayır`) alır, **tek bir paralel geçişte** ~70–500 ms içinde yapısal karar ve **kalibre edilmiş güven skoru** döndürür.
- **RLCD nedir?** *Reinforcement Learning for Calibrated Decisions* (Kalibre Edilmiş Kararlar için Pekiştirmeli Öğrenme). Modelin verdiği "%90 eminim" oranının gerçek dünyada gerçekten %90 doğru olmasını hedefler (normal LLM'ler genelde aşırı özgüvenlidir!).
- **Neden süper?** Ajanların içindeki rutin yönlendirme (routing), önceliklendirme ve güvenlik kontrolünü (guardrail) ucuz ve hızlı şekilde **Jev** halleder; pahalı LLM sadece gerçekten yazma/kodlama/akıl yürütme gerektiğinde çağrılır!

### 6. Agent Harness (Ajan İskeleti / Koşum Takımı) — Slayt 25
- **Gerçekte nedir?** Modelin kendisi değil, **modelin etrafını saran tüm yazılım mühendisliği katmanıdır**.
- **Tek cümlelik analoji:** *"LLM arabanın motorudur; Harness ise şasi, direksiyon, fren, emniyet kemeri ve gösterge panelidir."*
- **İçinde neler var?** Bağlam/hafıza yönetimi (uzun konuşmayı sıkıştırma), araçları güvenli ortamda çalıştırma (**Sandbox**), sonsuz döngü/hata kurtarma, kullanıcı onayı isteme ve güvenlik sınırları (**Guardrails**).

### 7. Evals & Benchmarks — Slayt 26
- **Benchmark:** Modellerin genel karne sınavları (matematik, kodlama, muhakeme). Ama **veri kirlenmesi (data contamination)** riski vardır — yani model sınav sorularını internetten eğitim sırasında gördüyse yüksek puan alır ama gerçek işte çuvallayabilir (Bölüm 2'deki *Overfitting*!).
- **Evals:** *Senin* kurduğun RAG/Agent/Pipeline sisteminin kendi kullanıcı senaryolarında doğru çalışıp çalışmadığını ölçen otomatik test paketi. Doğruluk, halüsinasyon oranı, gecikme (ms) ve maliyet ($) ölçülür. Genelde başka bir model (**LLM-as-a-Judge**) veya Jev gibi bir karar modeli çıktıları puanlar.

### 8. Context Engineering — Slayt 27
- **Gerçekte nedir?** "Sihirli prompt cümlesi yazma" devrinin bitip, modelin karar anında göreceği tüm bağlamı (Sistem kuralları + RAG kanıtları + Özet hafıza + Araç çıktıları) temiz ve ekonomik şekilde mühendislik olarak yönetme yaklaşımı.

### 9. Slayt 28 İnteraktif Simülatörü Nasıl Sunacaksın?
- Slayt 28'de *"Sonraki Adım →"* butonuna 6 kez basarak tek bir üniversite öğrencisi sorusunun (4 hafta devamsızlık + danışman mail taslağı) baştan sona `Pipeline → Jev → RAG/Context → Agent+LLM → Harness → Evals` katmanlarından nasıl geçtiğini canlı göster! Bu slayt bütün bölümü sınıfa tek hamlede oturtacak.

---

## Sınıftan veya Hocadan Gelebilecek 5 Muhtemel Soru & Kısa Cevapları

1. **"RAG kullanıyorsak Fine-Tuning'e hiç gerek yok mu?"**
   - *Cevap:* Hayır, görevleri farklı. Bilgi sık değişiyorsa (yönetmelik, haber, ürün stoğu) RAG şart. Ama modelin çok özel bir formatta, belirli bir tıp/hukuk üslubunda veya küçük/ucuz bir modelle yüksek kalitede tek bir işi yapmasını istiyorsak Fine-Tuning gerekir. Büyük sistemlerde ikisi birlikte kullanılır.
2. **"Jev gibi modeller LLM'lerin yerini mi alacak?"**
   - *Cevap:* Hayır, birbirini tamamlıyorlar. Jev metin yazamaz, kod yazamaz, sohbet edemez. Ama bir ajan sisteminde saniyeler içinde yapılan onlarca "hangi aracı çağırayım / bu istek güvenli mi?" kararında LLM'i yormak yerine Jev (System 1) devralıyor; LLM (System 2) asıl yaratıcı ve derin işe odaklanıyor.
3. **"Agent Harness olmadan Agent yapılamaz mı?"**
   - *Cevap:* Demo yaparsın ama gerçek ürüne çıkamazsın. Harness olmazsa ajan sonsuz döngüye girip faturanı şişirebilir, yanlışlıkla dosya silebilir veya hafızası dolunca konudan kopabilir. Ürünü güvenilir yapan şey Harness'tır.
4. **"Veri Bilimi 1. sınıf olarak biz bunların neresindeyiz?"**
   - *Cevap:* Tam kalbindeyiz! RAG için veri temizleme ve bölme, Fine-Tuning için veri seti hazırlama, Evals için istatistiksel ölçüm ve hata analizi tamamen Veri Bilimi ve Analitiği işidir.
5. **"Cahit Arf'ın 1959'daki sorusuna bugün 2026'da cevabımız ne?"**
   - *Cevap:* Makineler mantık, örüntü tanıma, araştırma ve araç kullanmada inanılmaz bir seviyeye geldi; ama Cahit Arf'ın 1959'da işaret ettiği gerçek bilinç, öznel sezgi ve estetik yargı hâlâ insana özgü ve tartışmalı — bugün kurduğumuz sistemler insanın yerini almaktan çok insanın gücünü katlayan araçlar.
