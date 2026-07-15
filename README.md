# Laravel i18n Skill for AI Coding Assistants

A comprehensive internationalization (i18n) skill file for AI-powered coding assistants working with Laravel + Blade projects.

![License](https://img.shields.io/badge/license-MIT-blue)
![Laravel](https://img.shields.io/badge/Laravel-10%2B-red)
![Languages](https://img.shields.io/badge/languages-TR%20EN%20ZH%20RU%20AR%20DE%20FR-success)

---

## What This Does

This skill teaches AI coding assistants how to properly handle multi-language support in Laravel applications. When active, the AI will:

- **Auto-detect** hardcoded text in Blade views and suggest `__()` wrappers
- **Add translations** to all locale files simultaneously (TR, EN, ZH, RU + more)
- **Use Spatie Translatable** correctly for database-backed content
- **Generate locale-aware URLs** with proper middleware
- **Localize emails** by passing locale to queued mailables
- **Write translation tests** (completeness, empty values, locale switching)
- **Set up SEO** with hreflang, canonical, and per-locale sitemaps

---

## Installation

### Claude Code / Crush
```bash
# Copy to your skills directory
cp i18n.skill.md ~/.claude/skills/i18n.skill.md

# Or for project-level skills:
cp i18n.skill.md .claude/skills/i18n.skill.md
```

### Cursor / Windsurf / Other
Copy the contents of `i18n.skill.md` into your project's `.cursorrules` or `AGENTS.md` file, or reference it from your custom instructions.

### Verify Installation
```bash
# The skill triggers when you mention any of:
# "i18n", "translation", "multi-language", "locale", "çeviri", "dil"
```

---

## Supported Languages

| Code | Language | Native |
|---|---|---|
| `tr` | Turkish | Türkçe |
| `en` | English | English |
| `zh` | Chinese | 中文 |
| `ru` | Russian | Русский |
| `ar` | Arabic | العربية |
| `de` | German | Deutsch |
| `fr` | French | Français |
| `es` | Spanish | Español |

> Add or remove languages by editing the `languages` field in the skill file.

---

## Features

### 🔍 Hardcoded Text Detection
The skill includes grep patterns to find untranslated strings in Blade views and controllers.

### 📝 Translation Key Management
- `snake_case` naming convention
- Domain-based grouping (`ui.`, `regulatory.`, `validation.`)
- PHP array format with proper UTF-8 encoding

### 🗄️ Database Translations (Spatie Translatable)
- Model setup with `HasTranslations` trait
- Multi-locale `create()` / `update()` patterns
- Fallback translation reading in Blade

### 🌐 Route Localization
- URL prefix strategy (`/en/`, `/zh/`, `/ru/`)
- Locale detection middleware (URL → user → session → browser → fallback)
- Helper functions: `lroute()`, `lurl()`, `current_url_for_locale()`

### 📧 Email Localization
- Pass locale to Mailable constructors
- Queue emails with specific locale: `Mail::to($user)->locale($user->locale)->queue(...)`

### 📦 JavaScript Export
- Cached API endpoint for frontend translations
- Lightweight `__()` function for JS

### 🧪 Translation Testing
- Key completeness test (all locales have same keys)
- Empty value detection
- Locale switching test via URL prefix

### 🔍 SEO for Multi-Language
- `hreflang` tags
- Per-locale canonical URLs
- `og:locale` meta tags
- Sitemap with language alternates

---

## Why Use a Skill File?

| Without Skill | With Skill |
|---|---|
| AI writes hardcoded text in Blade | AI automatically uses `__()` |
| AI adds key to one locale only | AI adds to all locales |
| AI forgets to localize emails | AI passes locale to queued mailables |
| No translation tests | AI writes completeness tests |
| Manual hreflang setup | AI generates SEO tags per locale |
| Inconsistent key naming | AI follows `snake_case` + group convention |

---

## Comparison with Similar Skills

| Feature | This Skill | superpowers-laravel | AsyrafHussin/agent-skills |
|---|---|---|---|
| Dedicated i18n focus | ✅ | ✅ | ❌ (no i18n skill) |
| TR + ZH + RU support | ✅ | ❌ (EN only) | ❌ |
| Spatie Translatable | ✅ | ✅ | ❌ |
| Translation testing | ✅ | ✅ (Pest) | ❌ |
| JS export pattern | ✅ | ✅ | ❌ |
| SEO/hreflang | ✅ | ❌ | ❌ |
| Email localization | ✅ | ✅ | ❌ |
| Adding new languages | ✅ | ❌ | ❌ |
| PHP array + JSON support | ✅ | ✅ | ❌ |
| Validation message i18n | ✅ | ❌ | ❌ |
| Language | EN + TR | EN | EN |

---

## Contributing

Pull requests welcome! Areas for improvement:

- Additional language packs (Arabic, Portuguese, Japanese)
- Pest PHP test examples (currently PHPUnit)
- Inertia.js / Vue integration patterns
- Laravel Nova / Filament admin translations
- CI pipeline examples (GitHub Actions)

---

## License

MIT — Use it, fork it, share it.

## Credits

Created by [Berk Özdemir](https://github.com/berkozdemir) for the Omega CRO project.
