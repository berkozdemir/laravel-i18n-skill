# Laravel i18n Skill — AI Coding Assistant

AI destekli kodlama asistanları (Claude, Crush, Cursor vb.) için Laravel çoklu dil yönetimi skill dosyası.

## Kurulum

### Crush / Claude için
```bash
cp i18n.skill.md ~/.claude/skills/i18n.skill.md
```

### Kullanım
Skill otomatik tetiklenir:
- "çeviri ekle", "translation", "i18n", "multi-language" kelimelerinden herhangi biri geçtiğinde
- Yeni UI metni eklendiğinde
- Blade view'da hardcoded metin bulunduğunda

## Özellikler

- ✅ TR/EN/ZH/RU 4 dil desteği
- ✅ URL prefix tabanlı dil yönlendirme (`/en/`, `/zh/`, `/ru/`)
- ✅ Laravel `__()` helper kullanımı
- ✅ Spatie Translatable DB içerik çevirisi
- ✅ Hardcoded metin tespiti (grep pattern)
- ✅ Sektör/regülatuar terim ayrımı (`regulatory.php`)
- ✅ Test doğrulama komutları

## Lisans

MIT — dilediğiniz gibi kullanın, katkıda bulunun.
