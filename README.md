# 3D İnsan Anatomisi İnceleme Platformu (MVP)

Bu proje, **TEKNOFEST** kapsamında geliştirilen, kullanıcıların tarayıcı üzerinden 3 boyutlu insan modelini ve temel vücut sistemlerini inceleyebileceği web tabanlı ilk sürümdür (MVP).

## Projenin Amacı
Anatomi öğrenimini daha erişilebilir ve etkileşimli hale getirmek için kurulum gerektirmeden çalışan, sade ve anlaşılır bir 3D web arayüzü sunmak.

## İlk Sürüm (MVP) Özellikleri
1. **3D İnsan Modeli:** Modeli döndürme, yakınlaştırma ve kamera odağını sıfırlama.
2. **Organ Seçimi ve Bilgi Kartı:** Kalp, akciğer, beyin ve mide noktalarına tıklandığında ilgili organın açıklama kartını açma.
3. **Animasyon Desteği:** Modeldeki hazır hareket/animasyon kliplerini oynatma.
4. **Vücut Sistemleri Filtresi:** Dolaşım, solunum ve sindirim sistemlerine göre görünümü filtreleme.

## Kullanılan Teknolojiler
* **HTML5 & CSS3:** Sayfa düzeni, arayüz kartları ve buton stilleri
* **JavaScript:** Etkileşim mantığı, organ verileri ve sistem filtreleme
* **Google `<model-viewer>`:** Tarayıcı üzerinde 3D `.glb` model gösterimi ve kamera kontrolü

## Yerelde Çalıştırma
Tarayıcı güvenlik kısıtlamaları nedeniyle `index.html` dosyasını doğrudan açmak yerine yerel bir sunucu başlatın:

```bash
python -m http.server 8000
