# SLA-PROOF NTN

**Hibrit 5G ağlarında hizmet kalitesini izleyen ve gecikme arızasının hangi donanımdan kaynaklandığını bulmaya yardım eden sistem.**

[English](README.en.md) · [Mimari şemalar (PDF, İngilizce)](docs/SLA-PROOF-NTN-Architecture.pdf)

SLA-PROOF NTN, karasal (TN) ve uydu (NTN) bağlantılarının birlikte çalıştığı ağlar için geliştirilmiş, tarayıcıda çalışan bir araştırma prototipidir. Hedef kullanıcıları ağ operasyon, performans ve hizmet güvence ekipleridir.

> **Durum:** Çalışan web prototipi (V14). Bütün sonuçlar sentetik simülasyondan gelir; saha doğrulaması henüz yapılmadı. Bu depo tanıtım amaçlıdır, kaynak kod içermez.

## Çözdüğü sorun

Bir kullanıcının gecikmesi arttığında neden; radyo bağlantısı, uydu, yer istasyonu (geçit), çekirdek ağ ya da sunucu olabilir. Alçak yörünge uyduları sürekli hareket ettiği için gecikme, arıza yokken de değişir. Ağın her noktasını sürekli ölçmek ise hat kapasitesi harcar.

SLA-PROOF NTN bu üç güçlüğü birlikte ele alır:

- **Uydu hareketinin etkisini ayırır.** Doğal gecikme değişimini hesaplayıp ölçümden çıkarır.
- **Az ölçümle çalışır.** Ölçüm trafiği, varsayılan ayarda kullanıcı trafiğinin en fazla %1'idir.
- **Donanımı gösterir.** Aynı donanımı kullanan terminallerin ölçümlerini birleştirir (ağ tomografisi).

## Nasıl çalışır?

![Arızanın yerinin dört adımda bulunması](assets/sema-teshis-tr.png)

## Uygulamadan görüntüler

### Arızalı donanımın bulunması

Bu örnekte LEO uydu senaryosunda Ankara geçidine kontrollü olarak 20 ms gidiş-dönüş gecikmesi eklendi. Sistem gecikmeyi 20,16 ms olarak hesapladı ve geçidi kullanan 13 terminalin 13'ünde alarm verdi. Şüpheli olarak Ankara sahasındaki uydu-yer bağlantısını (feeder) ve geçidi gösterdi; aynı sahadaki bu ikisi eldeki ölçümlerle birbirinden ayrılamıyor.

![Ağ tomografisi panelinde şüpheli donanım](assets/ekran-supheli-donanim.png)

Aynı arızanın bir terminalin yolu üzerindeki görünümü:

![Terminal yolunda şüpheli bölümler](assets/ekran-terminal-yolu.png)

### Güncel durum

Hibrit Türkiye senaryosu: 25 terminal, 120. saniye.

![Güncel durum ekranı](assets/ekran-genel.png)

### Harita

Yeşil: terminal, turuncu: geçit, mor: baz istasyonu, mavi: uydu. Bütün konumlar ve donanımlar sentetiktir.

![Ağ haritası](assets/ekran-harita.png)

## Ölçülen sonuçlar

Sonuçlar 21 Aralık 2026'da son sürümle ölçüldü. Teşhis yöntemi, arızanın nereye konduğunu bilmeden çalıştı. F1, yakalanan arızaları ve yanlış alarmları birlikte değerlendiren bir başarı ölçüsüdür; 100 en iyi değerdir.

**Kontrollü deney:** 4 senaryo, her senaryo ve ayar için 100 deney. Yolun arızalı bölümü doğru bulundu mu?

| Ölçüm yöntemi | F1, %1 bütçe | F1, %0,5 bütçe | En yüksek yanlış alarm (%1 / %0,5 bütçe) |
|---|---|---|---|
| **Uyarlanır (varsayılan)** | **91,7** (90,5–92,9) | **85,7** (83,5–87,7) | %0,11 / %0,15 |
| Sabit sırayla | 92,4 (91,3–93,6) | 86,8 (84,8–88,9) | %0,05 / %0,05 |
| Yalnızca uç nokta | 94,9 (93,9–95,9) | 90,8 (89,3–92,5) | %0 / %0,10 |

Parantez içindeki değerler %95 güven aralığıdır. Yanlış alarm, sağlıklı terminallerde ve en kötü senaryoda ölçüldü.

Yalnızca uç noktayı ölçmek arızayı daha sık yakalar. Uyarlanır ve sabit sıralı yöntemler ara noktaları da ölçtüğü için arızanın yerini daha dar bir bölüme indirebilir. Bu iki yöntem birbirine yakındır; uyarlanır yöntemin sabit sıraya üstünlüğü gösterilmedi.

**Canlı teşhis:** Aynı 4 senaryoda 400 oturum; üç senaryoda 25, kırsal senaryoda 5 terminal. Arızadan etkilenen terminal alarm verdi mi?

| Yöntem (aynı oturumlar) | F1, %1 bütçe | F1, %0,5 bütçe |
|---|---|---|
| **SLA-PROOF NTN** | **97,2** | **93,1** |
| Klasik uçtan uca gecikme eşiği | 81,1 | 69,2 |
| Klasik eşik + bizim uydu hareketi düzeltmemiz | 91,3 | 85,5 |

Terminalleri etkileyen 561 arızada, arızalı donanım %1 bütçeyle vakaların **%84,1'inde**, %0,5 bütçeyle %75,9'unda şüpheli olarak gösterildi. Klasik eşik donanımı göstermez.

Tabloda her iki yöntem de uyarlanır ölçümü kullanır. Ölçümlerin tamamı uç noktaya gönderilirse klasik eşik %1 ve %0,5 bütçede 87,0 ve 81,6, SLA-PROOF NTN 98,6 ve 96,0 değerine ulaşır.

İki tablo farklı şeyleri ölçer; değerleri birbiriyle karşılaştırılmamalıdır.

**Yazılım testleri:** 159 çekirdek ve regresyon, 75 yörünge ve geometri, 10 API testi; tamamı başarılı.

## Bilinen sınırlar

- Sonuçlar gerçek bir operatör ağında doğrulanmadı. Simülatör, doğrulanmış bir 3GPP uygulaması değildir.
- En zayıf sonuç kırsal uydu senaryosunda: %0,5 bütçede F1 74,7.
- Ölçüm paketleri, dolu bir uydu hüzmesinde kullanıcı verisiyle aynı kuyrukta beklerse yanlış alarm oranı %1 hedefinin belirgin biçimde üzerine çıkıyor. Bu sorun henüz çözülmedi.
- Oturumun ilk 35 saniyesinde başlayan arızalar kaçabilir; sistem ağın sağlıklı hâlini bu sürede öğrenir.
- Donanım kayıtları hatalıysa yanlış şüpheli gösterilme oranı artar.

## Sistem yapısı

![Sistem görünümü](assets/sema-sistem-tr.png)

Simülasyon motoru TypeScript, arayüz React ile yazıldı. Python ve FastAPI tabanlı sunucu aynı motoru arayüzden bağımsız deneyler için çalıştırır. Sistem eğitilmiş bir yapay zekâ modeli kullanmaz; matematiksel ve istatistiksel yöntemlere dayanır. Teşhis sonucu bir çıkarımdır, son karar kullanıcınındır.

## Bu depoda neler var?

Yalnızca tanıtım belgeleri, ekran görüntüleri ve özet sonuçlar. Kaynak kod, çalıştırılabilir paket, model parametreleri, karar eşikleri ve ham deney verisi paylaşılmaz. Gerçek abone ya da operatör verisi kullanılmamıştır. Bu depo açık kaynak lisansı vermez.
