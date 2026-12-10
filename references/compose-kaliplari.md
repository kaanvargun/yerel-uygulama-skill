# Compose kalıpları (uyarlanır düzen, taşmayan metin, geri alınabilir silme)

Kaynak: örnek proje `androidApp/src/main/java/com/ornek/app/ui/...` (2026-12-10) ve `DESIGN.md` "Geniş ekran" + "Ayrıntı kuralları". Kod kısaltılmıştır; tam hâli kaynak dosyada. Hepsi yalnız ortak Compose API'si: Compose Multiplatform ile iOS'ta da çalışır.

## 1. Pencere sınıfı (WindowClass / WindowInfo) — `theme/WindowClass.kt`
Ölçüt cihaz değil pencere (Split View'da tablet de dar pencere olur). Kırılma noktaları TEK yerde; ekranlar yalnız `LocalWindowInfo` okur.
```kotlin
enum class WindowClass { Compact, Medium, Expanded }  // <600, 600-840, >=840 dp
// WindowInfo.of(width, height, sizes):
val tall = height >= sz.wideMinHeight                  // >=480dp: yatay telefon tablet sayılmaz
val wide = tall && cls != Compact                      // rail + büyük ölçüler
val expanded = tall && cls == Expanded                 // iki bölme, oynatıcıda yan panel
val handheld = minOf(width, height) < sz.breakpointMedium  // yön kilidi yalnız bunda
val LocalWindowInfo = compositionLocalOf { WindowInfo.of(0.dp, 0.dp, Sizes()) }
```
Kökte (App.kt): `BoxWithConstraints(Modifier.fillMaxSize()) { val win = WindowInfo.of(maxWidth, maxHeight, baseSizes); CompositionLocalProvider(LocalWindowInfo provides win) { ... } }`. `LocalConfiguration`, Activity, WindowManager düzen kodunda YOK.
Karar: wide iken alt çubuk yerine soldan rail (96dp, ikon + etiket); expanded'da detay iki bölme, oynatıcıda 400dp yan panel. Rail açıkken ölçekler büyür (`Sizes.wide()`, `Spacing.wide()`). Izgara `GridCells.Adaptive(min)`: telefonda 100dp, geniş 140dp.

## 2. Liste içeriğini ortalama — `centered()`
```kotlin
@Composable
fun centered(base: PaddingValues, max: Dp = Theme.sizes.contentMaxWidth /*640dp*/): PaddingValues {
    val dir = LocalLayoutDirection.current
    val side = ((LocalWindowInfo.current.contentWidth - max) / 2).coerceAtLeast(0.dp)
    return PaddingValues(
        start = base.calculateStartPadding(dir) + side, top = base.calculateTopPadding(),
        end = base.calculateEndPadding(dir) + side, bottom = base.calculateBottomPadding())
}
```
`LazyColumn(contentPadding = centered(pad))`: içerik en çok 640dp ortalı, kaydırma tüm genişlikte çalışır (Ayarlar, listeler).

## 3. autoSize ile taşmayan metin
Alt sekme etiketi: eşit genişlik, sığmazsa küçülür (en az %70), komşuyla bitişmesin diye yatay boşluk. 360dp + yazı 1.3'te sınanır.
```kotlin
Text(label, style = style, maxLines = 1, softWrap = false,
    autoSize = TextAutoSize.StepBased(minFontSize = style.fontSize * 0.7f, maxFontSize = style.fontSize),
    modifier = Modifier.padding(horizontal = sp.tabIconLabelGap))
```
Kontur düğme / açılır menü yazısı: aynı kalıp, en az %75, sonra "…". Poster başlığı için `WordFitText`: en uzun kelime sığmıyorsa küçülür (en az %70), kelime ortasından bölünmez.
Meta satırı (süre · yıl · kaynak): `FlowRow`, parça bütün olarak alt satıra iner; nokta yalnız aynı satırdaki iki parçanın arasında.

## 4. ButtonPair — yan yana iki düğme, sığmazsa alt alta
Düğme yazısı kesilmez. Her iki düğmenin doğal genişliği yarıma sığıyorsa yan yana; sığmıyorsa alt alta tam genişlik, birincil üstte.
```kotlin
@Composable
fun ButtonPair(start: @Composable () -> Unit, end: @Composable () -> Unit, modifier: Modifier = Modifier) {
    val gap = Theme.spacing.controlGap
    Layout(content = { start(); end() }, modifier = modifier) { ms, c ->
        val g = gap.roundToPx(); val half = (c.maxWidth - g) / 2
        val side = c.hasBoundedWidth && ms.all { it.maxIntrinsicWidth(c.maxHeight) <= half }
        if (side) {
            val ps = ms.map { it.measure(Constraints.fixedWidth(half)) }
            layout(c.maxWidth, ps.maxOf { it.height }) { ps[0].place(0, 0); ps[1].place(half + g, 0) }
        } else {
            val ps = ms.map { it.measure(Constraints.fixedWidth(c.maxWidth)) }
            layout(c.maxWidth, ps[0].height + g + ps[1].height) { ps[1].place(0, 0); ps[0].place(0, ps[1].height + g) }
        }
    }
}
```
(Tam hâlinde sınırsız genişlik dalı da var.) "Tekrar" gibi ekranlarda birincil eylemler altta (başparmak bölgesi).

## 5. Seçili ikon dolu, iç çizgili ikon EvenOdd — `icons/FilledIcon.kt`
Lucide yalnız çizgi verir; seçili sekme dolu istenir. `ImageVector.filled()` aynı yolları dolgu + çizgiyle yeniden kurar (renk `Icon(tint=...)`'ten gelir). Pusula iğnesi, ev kapısı, dişli göbeği gibi iç çizgili ikonlar düz dolunca leke olur: `filled(cutouts = true)` bütün yolları tek yolda birleştirip `EvenOdd` ile doldurur, iç şekiller boşluk kalır.
```kotlin
// MoveTo ile başlamayan yol ya da dönüşümlü grup varsa null -> düz dolguya düş
val nodes = paths.map { p -> when (val h = p.pathData.firstOrNull()) {
    is PathNode.MoveTo -> p.pathData
    is PathNode.RelativeMoveTo -> listOf(PathNode.MoveTo(h.dx, h.dy)) + p.pathData.drop(1)  // baştaki göreli m = mutlak
    else -> return null } }
ImageVector.Builder(name = "$name.cutout", /* boyutlar aynı */).addPath(
    pathData = nodes.flatten(), pathFillType = PathFillType.EvenOdd,
    fill = SolidColor(Color.Black), stroke = SolidColor(Color.Black), strokeLineWidth = first.strokeLineWidth /*cap/join/miter aynı*/).build()
```

## 6. UndoBar — silme geri alınabilir, Toast yok
Silince 4 sn "Kelime silindi · Geri al" çubuğu. Toast iOS'ta yok; çubuk ortak Compose, iki platformda aynı görünür.
```kotlin
@Composable
fun UndoBar(message: String, action: String, onAction: () -> Unit, modifier: Modifier = Modifier) {
    Row(modifier.fillMaxWidth().clip(RoundedCornerShape(r.large)).background(c.bgSecondary)
            .border(sz.border, c.surface, RoundedCornerShape(r.large))
            .semantics { liveRegion = LiveRegionMode.Polite }.padding(start = sp.cardInner),
        verticalAlignment = Alignment.CenterVertically) {
        Text(message, style = t.body, color = c.text, modifier = Modifier.weight(1f))
        Box(Modifier.heightIn(min = sz.touchTarget).clickable(role = Role.Button, onClick = onAction)
            .padding(horizontal = sp.cardInner), contentAlignment = Alignment.Center) { Text(action, style = t.listTitle, color = c.text) }
    }
}
```

## 7. Küçük kurallar (DESIGN.md)
- Yapılacak iş yokken düğme pasif görünür (`OutlineButton(enabled = false)`, soluk çerçeve ve yazı).
- Telefonda liste sonu alt çubuğun söndürme bandının üstünde biter (alt boşluk = çubuk + 40dp + gezinme çubuğu).
- Hero üstünde koyu şerit (`heroTopScrim`): geri/paylaş/sil açık kapakta da okunur.
- Tarayıcı ekranı: ilk adres girilene kadar WebView ekleme (boş WebView siyaha boyar); boş durum göster.
- Oynatıcıda yan panel açıkken altyazı panelin solunda ortalanır; dikeyde altyazı videonun hemen altında; büyük ekranda video boyuyla büyür (en çok 1.6x).
