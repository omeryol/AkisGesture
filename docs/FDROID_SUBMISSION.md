# F-Droid'e gönderim rehberi

Bu belge, Akış Gesture'ı F-Droid kataloğuna dahil ettirmek için izlenecek adımları
ve bu projenin kendi reposunda **yapılamayan**, `fdroiddata` reposunda yapılması
gereken kısmı açıklar. F-Droid kabul kriterleri karşısındaki genel değerlendirme
için bkz. sohbet geçmişi; bu belge yalnızca pratik gönderim adımlarını içerir.

## 1. Bu repoda tamamlanan hazırlık

- `fastlane/metadata/android/{en-US,tr-TR}/title.txt`, `short_description.txt`,
  `full_description.txt`, `images/icon.png` — zaten mevcuttu.
- `fastlane/metadata/android/{en-US,tr-TR}/images/phoneScreenshots/` — v1.9.3
  üzerinden, gerçek cihazda (temiz durum çubuğuyla) alınmış 4'er ekran görüntüsü:
  Ana Sayfa, Hareketler, Ayarlar › Hareket, Ayarlar › Görünüm.
- `fastlane/metadata/android/{en-US,tr-TR}/changelogs/{65,66,67,68}.txt` —
  versionCode başına kısa değişiklik notu. **Her yeni sürümde bu dosyalardan
  birini eklemeyi unutmayın** (`<versionCode>.txt`), F-Droid istemcisi bunu
  otomatik gösterir.

Bunların hepsi bu repoya commit edilir (fastlane metadata'sı F-Droid/IzzyOnDroid
gibi istemcilerin okuduğu standart, herkese açık mağaza içeriğidir).

## 2. fdroiddata'ya gönderim (bu repo dışında, ayrı bir adım)

F-Droid, uygulamaları kendi `fdroiddata` reposundaki bir "build metadata" (`.yml`)
tarifiyle **kendi sunucusunda kaynak koddan derler**. Geliştiricinin imzaladığı
APK'yı doğrudan almaz.

1. **Fork edin:** https://gitlab.com/fdroid/fdroiddata adresini GitLab hesabınızla
   fork edin.
2. **Metadata dosyasını oluşturun:** `metadata/io.github.omeryol.akisgesture.yml`
   adıyla, aşağıdaki taslağı temel alarak:

   ```yaml
   Categories:
     - System
     - Navigation
   License: MIT
   AuthorName: omeryol
   SourceCode: https://github.com/omeryol/AkisGesture
   IssueTracker: https://github.com/omeryol/AkisGesture/issues
   Changelog: https://github.com/omeryol/AkisGesture/blob/main/CHANGELOG.md

   AutoName: Akış Gesture
   Description: |-
       Akış Gesture, Android ve özellikle HyperOS cihazlarda sol, sağ ve alt kenar
       hareketlerini özelleştiren açık kaynaklı bir erişilebilirlik uygulamasıdır.

       Root gerektirmez; root/Shizuku yalnızca isteğe bağlı gelişmiş eylemler için
       kullanılır. Proje MIT lisanslı OpenSwipe tabanından başlamıştır.

   RepoType: git
   Repo: https://github.com/omeryol/AkisGesture.git

   Builds:
     - versionName: 1.9.3
       versionCode: 68
       commit: v1.9.3
       subdir: app
       gradle:
         - yes

   AutoUpdateMode: Version
   UpdateCheckMode: Tags
   CurrentVersion: 1.9.3
   CurrentVersionCode: 68
   ```

   Her yeni GitHub release/tag sonrası `Builds:` listesine yeni bir girdi eklenir
   (versionName/versionCode/commit = yeni tag). `AutoUpdateMode: Version` ve
   `UpdateCheckMode: Tags` ayarlandığında F-Droid'in botu yeni `vX.Y.Z` etiketlerini
   kendiliğinden algılayıp PR açabilir — ama ilk gönderimde elle eklemeniz gerekir.

3. **Yerel olarak test edin (şiddetle tavsiye edilir):**
   ```bash
   pip install --user fdroidserver
   fdroid build --latest io.github.omeryol.akisgesture -v -l
   ```
   Bu, F-Droid'in kendi build ortamına yakın bir Docker/sunucu ortamında derlemeyi
   dener ve olası toolchain uyumsuzluklarını (AGP/Kotlin sürümü, SDK sürümü) PR
   açmadan önce yakalamanızı sağlar.

4. **Merge request açın:** fork'unuzdaki `metadata/io.github.omeryol.akisgesture.yml`
   dosyasını `fdroiddata`'nın `master` dalına karşı bir MR olarak gönderin.
   F-Droid'in CI'ı (`fdroid readmeta`, `fdroid rewritemeta`, `fdroid build`)
   otomatik çalışır; hatalar MR'da görünür.

5. **İnceleme sürecini bekleyin:** F-Droid gönüllüleri lisans, bağımlılık ve
   derleme sorunlarını inceler. Yorum gelirse yanıtlayın/düzeltin. Kabul sonrası
   uygulama F-Droid'in build sunucusunda derlenip **F-Droid'in kendi anahtarıyla**
   imzalanır ve `f-droid.org/packages/io.github.omeryol.akisgesture` altında
   yayınlanır — genellikle ilk build birkaç gün içinde tamamlanır.

## 3. Sürüm güncellemelerinde yapılacaklar (her yeni sürümde)

1. Bu repoda: `fastlane/metadata/android/{en-US,tr-TR}/changelogs/<yeni versionCode>.txt` ekleyin.
2. `fdroiddata` fork'unuzda: `Builds:` listesine yeni versionCode/commit girdisini
   ekleyen bir MR açın (ya da `AutoUpdateMode` zaten botu tetiklediyse, botun
   açtığı PR'ı gözden geçirip onaylayın).
