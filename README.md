# Trendyol Kar-Zarar Paneli – Güncellemeler

Bu depo, Trendyol Kar-Zarar Paneli masaüstü uygulamasının otomatik güncelleme yayınlarını barındırır.

- Kurulum dosyaları ve `latest.yml` sürüm manifesti GitHub Releases bölümünde yayımlanır.
- Ana uygulama kaynak kodu ayrı ve özel depoda tutulur.
- Güncellemeler uygulama içindeki güncelleme kontrolü üzerinden alınır.

İndirme ve sürüm geçmişi için [Releases](https://github.com/lentlem005/Trendyol-Kar-Zarar-Guncellemeler/releases) sayfasını kullanın.

## Özel uygulama kaynağından Windows güncellemesi yayımlama

Windows derlemesi, uygulama kaynak kodunu herkese açık güncelleme deposuna kopyalamadan bu deponun GitHub Actions Windows runner'ında yapılır.

1. Bu deponun **Settings → Secrets and variables → Actions** bölümüne `APP_REPO_READ_TOKEN` adlı bir repository secret ekleyin.
2. Token, yalnızca `lentlem005/-Trendyol-Kar-Zarar-Paneli` özel deposuna erişebilen fine-grained bir token olmalı ve **Contents: Read-only** izni taşımalıdır. Token değerini workflow dosyasına veya README'ye yazmayın.
3. **Actions → Build private ERP and publish automatic update → Run workflow** yolunu açın.
4. Uygulama dalı olarak varsayılan `audit/erp-core-corrections` değerini seçin ve çalıştırın.

Workflow özel kaynağı geçici Windows runner'ına alır, JavaScript kontrollerini ve `npm test` testlerini çalıştırır, Electron smoke kontrolünü yapar, Windows NSIS kurulum paketini üretir ve `latest.yml` ile blockmap dosyalarını doğrular. Başarılı olursa kurulum dosyası, blockmap ve `latest.yml` bu deponun GitHub Releases bölümünde uygulamanın sürüm etiketi altında yayımlanır. Böylece kurulu uygulamanın electron-updater mekanizması bu yayını güncelleme olarak görebilir.

Özel uygulama kaynağı bu depoya commit edilmez. Yayın, tüm testler ve dosya doğrulamaları başarılı olmadıkça oluşturulmaz.

