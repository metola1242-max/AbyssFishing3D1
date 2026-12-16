ABYSS FISHING 3D – İLK DERİNLİKLER

Bu proje Android telefonda GitHub Actions ile APK derlemek için hazırlanmış başlangıç projesidir.

İçerik:
- Android WebView kabuğu, yatay ekran ve tam ekran
- Three.js tabanlı 3D deniz, iskele, gökyüzü ve çevre
- Olta atma ve rastgele balık yakalama prototipi
- 250 balıklık veri listesi ve 60 olta tanımı
- Basit para, seviye ve çanta göstergeleri

Not:
Bu ilk yeniden yapım sürümüdür. Balık/olta listeleri prototip verisidir; mağaza satın alma, görevler, hikâye, gerçek envanter ekranları, yeni bölgeler ve gelişmiş animasyonlar sonraki geliştirme aşamalarında tamamlanacaktır.
3D sahnenin Three.js kütüphanesini CDN'den yüklemesi nedeniyle ilk açılışta internet bağlantısı gerekir.

Derleme:
GitHub Actions workflow dosyası .github/workflows/android-apk.yml ile Gradle assembleDebug çalıştırılmalıdır.
