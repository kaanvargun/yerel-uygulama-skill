---
name: yerel-uygulama
description: Yerel (native) telefon/tablet uygulaması yaparken ÖNCE oku: Kotlin + Jetpack Compose (Android), Compose Multiplatform ile iPhone/iPad'e taşıma, SwiftUI/Swift + Codemagic. "Compose", "Kotlin uygulaması", "yerel Android", "iOS'a taşı", "Compose Multiplatform", "SwiftUI", "Codemagic", "iPad düzeni", "WindowClass", "ExoPlayer/AVPlayer karşılığı" denince kullan. Web'i Capacitor ile sarmalamak için mobil-paketle'ye bak.
---

# Yerel uygulama (Compose, Compose Multiplatform, SwiftUI)

Kapsam: Capacitor DEĞİL, gerçek yerel kod. Capacitor/web kabuğu: `mobil-paketle`. Arayüz kararları (tasarım dili, DESIGN.md): `tasarim` skill'i. Cihazda/emülatörde test: `cihaz-test` skill'ini yükle. iOS imza/TestFlight/Ad Hoc ortak kısmı: `mobil-paketle/references/ios-imza-dagitim.md`.

Referanslar (gerektiğinde oku):
- `references/compose-kaliplari.md`: WindowClass/WindowInfo, `centered()`, autoSize, ButtonPair, EvenOdd dolgu ikon, UndoBar (kısa kod, kaynak örnek proje).
- `references/android-ios-karsiliklari.md`: Android → iOS karşılık tablosu (ExoPlayer/AVPlayer, WebView/WKWebView, yön kilidi, TTS, pano, dosya seçici...) + iOS'a özel kontrol listesi.
- `references/swiftui-codemagic.md`: SwiftUI + XcodeGen + Codemagic hattı, altın test, yerel imza yedeği, simülatörle Mac'siz görsel kontrol.

## 1. Compose → iOS'a taşınacak varsay
- Capacitor değil, Kotlin + Jetpack Compose ise: iPad/iPhone için Compose Multiplatform'a taşınacak varsay. Genişlik kararı yalnız `BoxWithConstraints` (veya `currentWindowAdaptiveInfo`) ile; `LocalConfiguration`, Activity, WindowManager düzen kodunda YOK. Android'e özel olanlar (yön kilidi, ExoPlayer, WebView, TTS, Toast, pano, dosya seçici) ayrı dosyada; projede "Android → iOS karşılığı" tablosu tut (AVPlayer, WKWebView, AVSpeechSynthesizer, UIPasteboard, PHPicker, `supportedInterfaceOrientations`): şablon `references/android-ios-karsiliklari.md`.
- iOS'ta geri tuşu yok: her alt ekranda görünür geri/kapat düğmesi olmalı (yalnız `BackHandler`'a güvenme). Toast iOS'ta yok: bildirim/geri al için ortak Compose çubuğu (`UndoBar`).
- Git Bash heredoc'una ters tırnaklı (`kod`) metin yazacaksan `<<'EOF'` (tırnaklı) kullan; yoksa ters tırnaklar komut olarak çalışır ve metin eksik yazılır.

## 2. Uyarlanır düzen (tablet / iPad / katlanabilir)
- Kırılma noktaları tek yerde (Compact <600, Medium 600–840, Expanded ≥840) ve pencere yüksekliği şartı (≥480dp): yatay telefon tablet sayılmaz. Ölçüt cihaz değil pencere (Split View'da tablet de dar pencere).
- Yön kilidi yalnız kısa kenar <600dp'de; Android 16 (targetSdk 36) sw≥600'de yön kilidini zaten yok sayar. iPad'de tüm yönler açık (Split View için `UIRequiresFullScreen` = NO).
- Video oynatıcı: dikey ekranda (telefon, iPad) altyazı ekranın dibinde değil videonun hemen altında; büyük ekranda altyazı yazısı video yüksekliğiyle büyür (telefonda değişmez); tablette yan panel (sözlük/ayar) açıkken altyazı panelin solunda kalır.
- Genel ölçü listesi (iPhone/iPad dp, Split View genişlikleri) ve her ekranda 360/768/1024/1366 görüntü kuralı: `mobil-paketle` §1 "Tablet / iPad" (Capacitor ile ortak).

## 2b. OpenGL ES (GLSurfaceView) tuzakları
- Emülatörde ilk açılışta GL görüntünün alt kısmı ara sıra (~8 açılışta 1) saf siyah kalır: boyut değişmemiş, yalnız 2 kare çizilmiş, siyah alan temizleme rengi bile değil → büyük doku yüklemesinden hemen sonraki kare yarım sunuluyor ve WHEN_DIRTY modda başka çizim istenmediği için öyle kalıyor (panel boyutu sanılır; `onSizeChanged`'de `requestRender` düzeltmez). Çözüm: doku yüklenen karenin sonunda `postDelayed({ requestRender() }, 250)` ile bir kez daha çiz (12/12 temiz). Ölçüm: ekran görüntüsünde max(RGB)<4 olan satırları say, 10+ tekrarla.
- MediaPipe tasks-vision: 1.x sürümleri `litertlm-android` çeker; yalnız görüntü işi için 0.10.x yeter (x86_64 + arm64 var, 16 KB hizalı). `abiFilters` ile 32 biti at, `.task` modeli `noCompress`.

## 3. Test (özet; ayrıntı `cihaz-test`)
- Telefonda tam tur (her sekme, alt ekranlar, oynatıcı yatay+dikey, her sheet, kaydet→liste→sil→geri al akışı, tarayıcı) + emülatörde iPhone/iPad matrisi; ikisi birlikte "bitti" sayılır. Yöntem, veri kopyalama, emülatör tuzakları, temizlik: `cihaz-test` skill'ini yükle.

## 4. Swift/iOS derleme
- Windows'ta Swift > iOS derleme yolu yok; Mac gerekir (Codemagic). Ayrıntı `references/swiftui-codemagic.md`. Compose Multiplatform iOS derlemesi de Mac'te.

## Skill'i geliştir (her işte geçerli)
Bu skill'le çalışırken aşağıdakilerden biri olursa işi bitirmeden önce:
- **Yeni kritik bilgi:** uğraşarak bulunan bir çözüm, tuzak ya da yöntem (birkaç deneme gerektirdiyse, bir dahaki sefere zaman kazandıracaksa).
- **Çelişki ya da eskime:** skill'deki bir kural gerçekte yanlış çıktı, araç/sürüm değişti, iki skill birbirini tutmuyor, kullanıcı tersini istedi.
Yap:
1. Kullanıcıya tek cümleyle bildir: ne bulundu, skill'in neresi değişecek.
2. Bu SKILL.md'ye (uzunsa `references/` altına) kısa madde olarak yaz: doğru bölüme, tekrar etmeden; çelişkide eski maddeyi düzelt, yanına iki madde bırakma. Başka bir skill'in konusuysa onu güncelle.
3. Projeye özel ayrıntı (dosya adı, tek seferlik durum) skill'e girmez; genel ders girer.
