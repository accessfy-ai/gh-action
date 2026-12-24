# Sürüm notları — Accessfy Accessibility Gate

## v1.0.0
- İlk herkese açık sürüm: POST /api/audit/ci üzerinden WCAG 2.2 denetimi, eşik skoru, kritik bulguda başarısızlık, SARIF çıktısı.
- Idempotency-Key ile tekrar koşuda çift kayıt yok; RateLimit-* ve Retry-After başlıklarına uyum.
- Depo yalnız derlenmiş dağıtımı (`dist/index.mjs`) içerir; bütünlük için `SHA256SUMS.txt`. Kaynak kod yayımlanmaz.

## v1.1.4 (25.12.2026)
- Yavaş sayfalar artık sonuç verir: eylem bir sayfa için beş dakikaya kadar bekler.

## v1.1.3 (23.12.2026)
- Yalnız paketleme: `dist/index.mjs` küçültülmüş derlenir; girdiler, çıktılar ve sonuçlar aynıdır.

## v1.1.2 (23.12.2026)
- `lang: tr` / `nl` seçilince SARIF rapor dosyasındaki (`report: sarif`) kural başlıkları o dilde yazılır; bulgu iletileri İngilizce kalır.
- Raporlar "hata bulunmadı" cümlesini yalnız temiz sonuçta yazar; kilitli, incelenecek, eksik kapsamlı ya da skorsuz sonuçta gerçek durumu gösterir.
- Türkçe metinlerde sonuç için her yerde "skor" yazılır; sayılar değişmez.
- PDF ve Excel raporunda sunucu yoğunsa istek bir dakikaya kadar bekleyip yinelenir.

## v1.1.1 (18.12.2026)
- Tek politika: CI denetimi (`urls` / `sitemap`, `audit:ci` kapsamı) Pro ve üstü; `scenario` kipi Free dahil `mcp` kapsamlı anahtarla çalışır. Plan metinleri kataloğa bağlı üretilir.
- Koşu başına sayfa sınırı plana göre (`run_page_limit`): kalan sayfalar taranmaz, günlük/ek açıklama/özet EN-TR-NL söyler.
- Paket lisans alanı `SEE LICENSE IN LICENSE`.

## v1.1.0
- `scenario` girdisi (giriş arkasındaki sayfalar, tıklama sonrası değişenler), `fix-pr` ve önizleme (Vercel/Netlify) örnekleri; `dist/index.mjs` yeniden derlendi.
