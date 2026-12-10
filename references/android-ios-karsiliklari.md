# Android (Compose) → iOS (Compose Multiplatform) karşılıkları

Kaynak: örnek proje `context/ios-tasima.md` (2026-12-10). Aşağıdaki dosya adları örnek proje (`androidApp/.../ui/...`); yeni projede aynı rolü taşıyan dosyayı eşle. Karar kalıbı: arayüz Compose Multiplatform'a taşınır, Android'e bağlı parçalar `expect/actual` ile ayrılır.

## Zaten taşınabilir (olduğu gibi commonMain'e)
- `theme/WindowClass.kt` (BoxWithConstraints ile genişlik; kırılma noktaları tek yerde), tema dosyası (font `R.font` → CMP `Res.font`).
- Saf Compose bileşenleri (örnek proje: `Shelf.kt`, `WordFitText.kt`, `FilledIcon.kt`, `Review.kt`).
- `components/Controls.kt` (ButtonPair, UndoBar, OutlineButton...): yalnız `stringResource`/`painterResource` → CMP `Res`.
- Uyarlanır düzen kararları: rail ≥600dp, iki bölme + yan panel ≥840dp ve yükseklik ≥480dp, `centered()` en çok 640dp, ızgara `GridCells.Adaptive`.

## Android'e bağlı → iOS karşılığı (expect/actual)
| Dosya | Android | iOS |
|---|---|---|
| `player/PlayerScreen.kt`, `PlayerSheets.kt` | ExoPlayer + `PlayerView` (AndroidView), `VideoSize`, ses parçası seçimi (`TrackSelectionOverride`) | AVPlayer + `AVPlayerLayer` (`UIKitView`), `presentationSize`, `AVMediaSelectionGroup` (audible) |
| `player/PlayerScreen.kt` | `requestedOrientation` (oynatıcı yatay), sistem çubuklarını gizleme, ekran açık tutma | `UIViewController.supportedInterfaceOrientations` + `setNeedsUpdateOfSupportedInterfaceOrientations` (iOS 16+), `prefersHomeIndicatorAutoHidden`, `prefersStatusBarHidden`, `UIApplication.isIdleTimerDisabled` |
| `platform/AndroidWindow.kt` | `HandheldPortraitLock` (kısa kenar <600dp → dikey) | iPhone: Info.plist yalnız dikey + oynatıcıda yatay; iPad: tüm yönler (Split View için zorunlu, `UIRequiresFullScreen` = NO) |
| `browser/BrowserScreen.kt`, `StreamProbe.kt` | WebView, `shouldInterceptRequest` ile akış yakalama, CookieManager | WKWebView (`UIKitView`); istek yakalama yok → `WKURLSchemeHandler` olmaz, `WKScriptMessageHandler` + JS ile `<video>`/fetch/XHR adreslerini yakala; çerez `WKHTTPCookieStore` |
| `words/ClipPlayer.kt` | ExoPlayer klip + `TextToSpeech` | AVPlayer (`seek` + sınır) + `AVSpeechSynthesizer` |
| `library/LibraryScreens.kt` | `ClipboardManager`, `ActivityResultContracts` (video seç) | `LocalClipboardManager` (CMP ortak) ya da `UIPasteboard`; `PHPickerViewController` / `UIDocumentPickerViewController` |
| `components/Thumb.kt` | `BitmapFactory` + `LruCache` | `UIImage`/`Skia Image.makeFromEncoded` + ortak LRU |
| `browser/BrowserScreen.kt` | `Toast` (eklendi bildirimi) | `UndoBar` benzeri ortak çubuk (Toast iOS'ta yok) |
| her ekran | `BackHandler` (geri tuşu) | iOS'ta geri tuşu yok: her alt ekranda görünür geri/kapat düğmesi VAR (detay, arama, tekrar, tarayıcı, oynatıcı, sheet dışına dokunma). Kenardan kaydırarak geri: CMP navigation `PredictiveBack`/`BackHandler` (CMP 1.8+ iOS'ta kenar kaydırmayı destekler) |
| Kök uygulama dosyası | `WindowInsets.navigationBars/statusBars/displayCutout` | CMP iOS'ta aynı API güvenli alanları verir (çentik, Dynamic Island, ana ekran çizgisi) |

## iOS'a özel kontrol listesi (taşıyınca simülatörde ekran görüntüsüyle)
- iPhone SE 375×667, 15 393×852, Pro Max 430×932 (dikey); oynatıcı yatay 852×393.
- iPad mini 744×1133, Air 820×1180 / 1180×820, Pro 13" 1032×1376 / 1376×1032.
- Split View / Slide Over: 320, 375, 507, 678 genişlik. (örnek proje Android emülatöründe hepsi 2026-12-10'da temiz; yöntem: `cihaz-test` skill'i.)
- Dynamic Type: CMP `LocalDensity.fontScale` iOS içerik boyutunu izler; 1.3'te alt çubuk, başlıklar, düğmeler Android'de `font_scale` ile denenir.
- Harici klavye: oynatıcıda Space/K, ←/→, Esc — CMP `onKeyEvent` iOS'ta da gelir; iPad'de ⌘ kısayolları (`UIKeyCommand`) isteğe bağlı.
- Trackpad/fare: iPad'de imleç üstüne gelince vurgu (`hoverable`) eklenebilir.
- Ses oturumu: oynatma için `AVAudioSession` `.playback` (sessiz düğmesinde de ses çıksın).
- Oynatıcı altyazısı: dikeyde videonun hemen altında, büyük ekranda video boyuna göre büyür (en çok 1.6×) — ortak kod, iOS'ta değişmez.
