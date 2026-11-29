# LMaker — Premium Kotlin Edition 1.7

Bu taslama Android üçin doly Kotlin + Jetpack Compose bilen ýazylan Logo Maker programmasydyr.

## GitHub Actions arkaly APK almak (kompýutersiz)

1. GitHub-da täze repository dörediň.
2. Şu ZIP-i telefonda açyň we içindäki ähli faýllary repository-ä ýükläň. `build.gradle.kts`, `settings.gradle.kts`, `AndroidManifest.xml`, `src/` we `.github/` kök bukjada bolmaly.
3. GitHub repository-de **Actions** bölümine giriň.
4. **Build APK** workflow-y saýlaň we **Run workflow** basyň. Täze commit push edilse hem awtomatik build bolýar.
5. Build tamamlanandan soň şol workflow run-y açyň.
6. Aşakdaky **Artifacts** bölüminden `LogoMaker-universal` faýlyny ýükläň.
7. APK-ny Android telefona gurnap bilersiňiz. Android sazlamalarynda brauzer/Files üçin “Install unknown apps” rugsady gerek bolup biler.

## Täze mümkinçilikler 1.5

- Galereýadan PNG, JPEG we WEBP suratlaryny saýlap goşmak
- Import edilen suraty programma maglumatlarynyň içinde saklamak
- Surat ölçeginiň proporsiýasyny saklamak
- PNG eksportynda suratlary görkezmek; SVG eksportynda Base64 arkaly içine ýerleşdirmek

## Tehniki maglumatlar

- Kotlin + Jetpack Compose + Material 3
- Java 17, Gradle 8.11.1, Android Gradle Plugin 8.9.1
- `minSdk 29`, `targetSdk 36`
- ABI çäklendirmesi aýryldy: ARM64, x86_64 we beýleki goldanylýan arhitekturalar üçin build mümkinçiligi
- ARM64 (`arm64-v8a`) üçin release APK
- Offline işleýär; giriş sahypasy hasap açmagy talap etmeýän welcome/start ekran görnüşinde
- Taslamalar boş ýagdaýynda-da telefonda awtomatik saklanýar
- Undo/Redo: gatlaklar we fon sazlamalary üçin 50 ädimlik taryh
- Tekst gatlagyny soňundan redaktirlemek
- PNG eksport: 1024 px, 2048 px HD we 4096 px 4K
- HEX reňk kody arkaly takyk reňk saýlamak (#RRGGBB we #AARRGGBB)
- Tekst we esasy geometrik şekiller üçin kontur (stroke) reňki hem-de galyňlygy
- Kontur sazlamalary taslama bilen bilelikde saklanýar we SVG eksportyna geçirilýär
- Galereýadan PNG/JPG/WEBP surat import etmek
- Import edilen suratlar taslamanyň içinde saklanýar we soňundan hem açylýar
- Suratlaryň proporsiýasy (aspekt gatnaşygy) saklanýar, eksportda hem üýtgemeýär
- Import edilen suratlar PNG eksportyna we SVG içine ýerleşdirilen Base64 maglumat hökmünde goşulýar
- PNG/SVG eksportynda faýl ýazmakdaky şowsuzlyklar has ygtybarly dolandyrylýar

## Üns beriň

Bu taslama debug signing bilen release APK döredýär. Play Store-a çykarmak üçin özüňiziň gizlin upload keystore-yňyz bilen aýratyn release signing sazlamaly.


## 1.5
- Added corner-connected background removal for imported images (best for plain, similar-color backgrounds).
- Added transparent PNG export at 2048 px.


## 1.5 UI täzelenmesi
- Baş sahypada diňe esasy uly tanyşdyryş kartasy galdyryldy; goşmaça maglumat kartalary we şablon bölümleri aýryldy.
- Täze dizaýn düwmesi diňe tegelek, doýgun `+` nyşany görnüşinde galdy.
- Redaktor gurallary başlangyçda ýapyk; aşaky nawigasiýa bölümi saýlananda açylýar.
- Redaktor meýdanyna basylanda gurallar paneli ýapylýar.
- `IŞ MEÝDANY` we awtomatik saklama habary aýryldy.

## 1.6 — Tekst redaktorynyň giňeldilmegi
- Tekstiň ölçegini süýşüriji arkaly sazlamak.
- Harplaryň aralygyny sazlamak.
- Bold we Italic görnüşleri.
- UPPERCASE görnüşine geçirmek.
- Köp setirli tekst girizmek.
- Teksti aşagyndan çyzyk bilen bellemek we dikligine ýerleşdirmek.
- Täze tekst sazlamalary taslamada saklanýar we SVG eksportynda hem ulanylýar.


## 1.7 — Professional Text Editor
- 18 sany Android şrift maşgalasy we Türkmen harplaryny görkezýän ulgam şriftleri.
- Taýýar Neon, Altyn, Arassa, Otly we Gök tekst presetleri.
- Iki reňkli gradient, HEX reňk saýlamak we outline reňki/galyňlygy.
- Tekst kölegesi we 3D çuňluk effekti.
- Çep, orta we sag teksti deňlemek.
- Teksti -180° bilen +180° aralygynda öwürmek.
- Tekstiň durulygyny sazlamak.
- Täze sazlamalar taslama JSON maglumatlarynda saklanýar; öňki taslamalar üçin başlangyç bahalar ulanylýar.
- SVG eksportynda teksti deňlemek we kölege effekti hem goldanýar.


## 1.9 täzelikleri
- Redaktor ýokarsynda ýazgysyz tegelek Yza/Gaýt düwmeleri we ýumşak kölegeli EKSPORT düwmesi.
- Surat ölçeg saýlaýjysy: Instagram Story/Reels, post, profil, YouTube thumbnail/banner, wallpaper, HD, A4, Pinterest we başgalar.
- Öz ölçegiňi piksel bilen girizmek; saýlanan ölçeg redaktor sahypasyna ulanylýar we taslama bilen awto-saklanýar.
- PNG eksporty saýlanan ini/boýy saklaýar; 2× we 4× eksport wariantlary goşuldy. SVG hem saýlanan ölçeg bilen eksport edilýär.
