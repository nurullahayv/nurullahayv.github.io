# nurullahayv.github.io

Kişisel site — tek sayfa: kısa biyografi, Hakkımda, CV bağlantısı ve kısa notlar. Türkçe (ana dil) ve İngilizce.
Jekyll ile yazılmış, GitHub Pages tarafından otomatik derleniyor.

**<https://nurullahayv.github.io>**

## Yeni içerik eklemek

👉 **[content/README.md](content/README.md)** — adım adım rehber
(yazı, ders notu, PDF yükleme, yayın).

Claude Code ile çalışıyorsan repo kökündeki [`CLAUDE.md`](CLAUDE.md) dosyası
tüm şemaları ve kuralları içerir; `/add-content` komutu da kullanılabilir.

## Yapı

```
index.md, en/index.md Ana sayfa (layout: home)        → /  ve  /en/
_data/profile.yml     Biyografi, kurum, özgeçmiş
_data/short_notes.yml Ana sayfadaki kısa notlar
_notes/               Ders notları (liste yok) → /notes/<slug>/
_thoughts/            Düşünceler (liste yok)   → /thoughts/<slug>/
_data/papers.yml      Yayınlar (şu an gösterilmiyor)
_data/i18n.yml        Arayüz metinleri (TR/EN)
en/index.md           İngilizce ana sayfa      → /en/
assets/notes/         PDF ve taranmış notlar
assets/css/main.css   Tema (renkler en üstteki :root bloğunda)
content/templates/    Kopyala-yapıştır içerik şablonları
```

## Yerel önizleme

```bash
bundle install
bundle exec jekyll serve   # http://127.0.0.1:4000
```

Şart değil — push edip canlı siteden de kontrol edebilirsin.
