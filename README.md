# IRONMIND — Android başlangıç projesi

Bu depo, IRONMIND uygulamasının ilk Android Studio prototipidir.

## Şu anki kapsam
- Koyu/siyah-beyaz Android arayüzü
- Profil bilgileri (erkek, 27 yaş, 187 cm, 84 kg, haftada 5 gün)
- Mifflin-St Jeor bazal metabolizma tahmini
- Başlangıç enerji ve makro hedefleri (yaklaşık)
- Su tüketimini 250 ml adımlarla ekleyen prototip kontrol
- Özet, Beslenme, Analiz ve Profil sekmeleri

## Henüz tamamlanmayanlar
- Kalıcı yerel veri tabanı ve yedekleme
- Bildirim/hatırlatma altyapısı
- Besin veri tabanı ve porsiyon dönüşümleri
- Yapay zekâ ile serbest metin/tarif analizi
- Haftalık grafikler ve çevresel ölçülerle yağ oranı tahmini
- Dönen spor fotoğrafı arka planları

## APK derleme
Android Studio (JDK 17 ve Android SDK 35) ile projeyi açıp `Build > Build APK(s)` seçin. Bu çalışma ortamında Android SDK/Gradle kurulu olmadığı için APK burada derlenmedi; kaynak proje hazırlandı.

## İlk hesaplama notu
Mifflin-St Jeor erkek formülüyle BMR yaklaşık 1.864 kcal/gün. Aktivite katsayısı 1.55 varsayımıyla koruma kalorisi yaklaşık 2.889 kcal/gün. Kas kazanımı için prototip hedefi yaklaşık 3.139 kcal/gün olarak gösterilir. Bu yalnızca başlangıç tahminidir; 2–3 haftalık sabah kilo ortalamalarına göre ayarlanmalıdır.
