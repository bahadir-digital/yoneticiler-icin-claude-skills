# GitHub Yükleme Rehberi

**Repo adı:** `yoneticiler-icin-claude-skills`
**Açıklama:** "Yöneticiler için 10 teknik Claude Skill + Project şablonu. Türkçe. Ücretsiz."
**Görünürlük / lisans:** Public, MIT
**Kullanıcı:** `bahadir-digital`

## Klasör yapısı

```
yoneticiler-icin-claude-skills/
├── README.md
├── PROJECT_INSTRUCTIONS.md
├── kpi_rapor_yorumlayici/SKILL.md
├── butce_sapma_analizi/SKILL.md
├── kapasite_is_yuku_plani/SKILL.md
├── karar_matrisi/SKILL.md
├── is_ilani_mulakat_skorkarti/SKILL.md
├── onboarding_plani/SKILL.md
├── sop_surec_dokumani/SKILL.md
├── swot_stratejik_aksiyon/SKILL.md
├── kok_neden_analizi/SKILL.md
└── roi_analizi/SKILL.md
```

İsimlendirme: klasörler küçük harf + snake_case, dosya adı her zaman `SKILL.md`.
Not: `icerik/` klasörü (blog, linkedin, instagram) yayın içindir; repoya yüklemene gerek yok.

## Yükleme — yol 1 (tarayıcı)

GitHub'da repoyu aç → Add file → Upload files → zip'i aç, 10 skill klasörü + README + PROJECT_INSTRUCTIONS dosyalarını sürükle → commit.

## Yükleme — yol 2 (CLI)

```
git clone https://github.com/bahadir-digital/yoneticiler-icin-claude-skills.git
# zip içeriğini repoya kopyala (icerik/ klasörü hariç)
git add .
git commit -m "Yoneticiler paketi: 10 teknik skill + project"
git push
```
