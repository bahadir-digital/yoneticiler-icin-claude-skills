---
name: karar-matrisi
description: Birkaç seçeneği tanımlı kriterler ve ağırlıklarla puanlayıp karşılaştıran ağırlıklı karar matrisi kurar. Tedarikçi, araç, aday, lokasyon gibi çok kriterli kararlar için. Tetikleyiciler: "hangisini seçmeliyim", "seçenekleri karşılaştır", "karar matrisi", "ağırlıklı puanlama", "kriterlere göre değerlendir".
---

# Karar Matrisi (Ağırlıklı Skor)

Çok seçenekli bir kararı tahminden çıkarıp sayıya bağlar. Kriterleri ve ağırlıkları belirler, her seçeneği puanlar, ağırlıklı toplamla sıralar.

## Ne zaman tetiklenir
- "Bu seçenekler arasında hangisini seçmeliyim"
- "Tedarikçileri/araçları/adayları karşılaştır"
- "Ağırlıklı bir karar matrisi kur"
- "Kriterlere göre puanla ve sırala"
- "Objektif bir karar gerekçesi lazım"

## Girdi
- Seçenekler (2 veya daha fazla)
- Kriterler (yoksa öneririm) ve önem ağırlıkları
- Her seçeneğin kriterlerdeki durumu (veri/gözlem)
- Varsa eleme kriteri (olmazsa olmaz)

## Çıktı yapısı
1. **Kriter ve ağırlık tablosu** — ağırlıklar toplamı %100
2. **Puanlama matrisi** — seçenek × kriter, her hücre 1-5 (gerekçeli)
3. **Ağırlıklı skor** — her seçeneğin toplam puanı, sıralama
4. **Kazanan + fark** — birinci ile ikinci arası fark anlamlı mı
5. **Duyarlılık notu** — ağırlık değişirse sonuç değişir mi
6. **Eleme** — olmazsa olmazı geçemeyen seçenek varsa işaretli

## Kurallar
- Ağırlıkları kullanıcıyla netleştir; ağırlık keyfîyse sonucu söyle.
- Puanı gerekçelendir; "4 verdim çünkü…" olmadan sayı anlamsız.
- Skorlar çok yakınsa "matris ayırt etmiyor, başka kriter gerek" de.
- Tek bir hücreyi şişirerek sonucu yönlendirme; tarafsız puanla.
- Türkçe, tablo odaklı.

## Örnek
**Girdi:** 3 CRM aracı; kriterler: maliyet (%30), entegrasyon (%25), kullanım kolaylığı (%20), destek (%15), ölçeklenme (%10).
**Çıktı:** Ağırlıklı matris → A: 3,9 / B: 4,2 / C: 3,4. B birinci ama A ile fark 0,3 (dar). Duyarlılık: maliyet ağırlığı %40'a çıkarsa A öne geçer → karar maliyet toleransına bağlı; ikisini kısa listeye al.
