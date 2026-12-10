# yerel-uygulama — Claude Code yerel uygulama skill'i (Compose, iOS, SwiftUI)

Kotlin + Jetpack Compose Android uygulamasını her ekran boyutuna uyarlarken ve sonra Compose Multiplatform ile iPhone/iPad'e taşırken; ya da SwiftUI + Codemagic ile Mac'siz iOS uygulaması yaparken Claude Code'un baştan doğru kurması gerekenler.

## Ne yapar
- Taşınabilir uyarlanır düzen: tek yerde kırılma noktaları (`BoxWithConstraints`), rail / iki bölme, Split View genişlikleri; Android'e özel kodu ayırma.
- Android → iOS karşılıkları tablosu: ExoPlayer/AVPlayer, WebView/WKWebView, yön kilidi, sesli okuma, pano, dosya seçici, geri hareketi.
- Hazır Compose kalıpları: ekran sınıfı, ortalı sütun, yazı küçültme, ölçerek yan yana/alt alta düğme çifti, iç çizgisi korunan dolu ikon, "Geri al" çubuğu.
- SwiftUI + XcodeGen + Codemagic hattı, simülatörle Mac'siz görsel kontrol.

## Kurulum
```bash
git clone https://github.com/kaanvargun/yerel-uygulama-skill ~/.claude/skills/yerel-uygulama
```
Windows (PowerShell):
```powershell
git clone https://github.com/kaanvargun/yerel-uygulama-skill "$env:USERPROFILE\.claude\skills\yerel-uygulama"
```

## Kardeş skill'ler
- [cihaz-test-skill](https://github.com/kaanvargun/cihaz-test-skill) — telefonda/emülatörde test.
- [mobil-paketle-skill](https://github.com/kaanvargun/mobil-paketle-skill) — iOS imza/dağıtım (Mac'siz) ve web kabuğu.
- [tasarim-skill](https://github.com/kaanvargun/tasarim-skill) — arayüz tasarımı.
