# samig-skills

Claude Code üçün plugin bazarı: 20 skill. Hər biri real iş zamanı yazılıb: Azərbaycandakı bizneslər üçün saytlar, admin panellər, onlayn mağazalar, qısa videolar və telefon avtomatlaşdırması, üstəlik öz Claude Code quraşdırmanı aktual saxlamaq üçün bir skill.

[English](README.md)

## Quraşdırma

Claude Code-da:

```
/plugin marketplace add samigiman/samig-skills
```

Sonra lazım olan plugini quraşdırın:

```
/plugin install anti-slop-skills@samig-skills
/plugin install ui-craft-skills@samig-skills
/plugin install shorts-video-skills@samig-skills
/plugin install design-workflow-skills@samig-skills
/plugin install phone-use-skills@samig-skills
/plugin install claude-setup-skills@samig-skills
```

Hər pluginin mənbə kodu öz reposundadır. Konkret skill barədə issue və PR-ları həmin repoya göndərin. Kataloqun özü ilə bağlı məsələlər (yeni skill ideyası, quraşdırma xətası) bura aiddir.

## Pluginlər

| Plugin | Nə edir |
|---|---|
| [anti-slop-skills](https://github.com/samigiman/anti-slop-skills) | "AI ilə yığılmış" görünüşün (bənövşəyi gradient, emoji ikon, şablon hero, uydurma rəqəm) qarşısını alır və mövcud kodda tapıb təmizləyir. Mətn üçün AZ/EN/RU dəstəyi var. |
| [ui-craft-skills](https://github.com/samigiman/ui-craft-skills) | 6 dar UX/UI skill: orijinal vizual istiqamət, nümunəyə sadiq dizayn, mağaza axınları, admin panellər, responsive yoxlama, brendi qoruyaraq təmizləmə. |
| [shorts-video-skills](https://github.com/samigiman/shorts-video-skills) | TikTok, Reels və Shorts üçün animasiyalı 1080×1920 videolar: səhnə pipeline-ı, ElevenLabs səsləndirmə, faktları yoxlanmış ssenari. |
| [design-workflow-skills](https://github.com/samigiman/design-workflow-skills) | 6 qısa dizayn skilli: vizual əsaslar, 7 meyarlı tənqid, formalar və vəziyyətlər, UX mətn, developerə təhvil, QA və WCAG 2.2 yoxlaması. [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) əsasında hazırlanıb. |
| [phone-use-skills](https://github.com/samigiman/phone-use-skills) | Agentə telefonu idarə etdirir: Android-i ADB ilə (element siyahısı, toxunma, yazma, Azərbaycan hərfləri), iPhone-u Mac-dakı iPhone Mirroring ilə, və ya Claude ilə işləyən, iPhone-un içində xatırlatma, təqvim, zəngli saat, zəng və mesaj qaralaması edən Shortcuts agenti. |
| [claude-setup-skills](https://github.com/samigiman/claude-setup-skills) | Öz Claude Code quraşdırmanı yeni bələdçiyə görə yoxlayır: CLAUDE.md-ni sadələşdirir, sirr faylları və geri qaytarılmayan əmrlər üçün qadağa qaydaları, artıq icazələrin təmizlənməsi və dəyişən repolar üçün global yoxlama hook-u. Dəyişiklikdən əvvəl planı göstərir və təsdiq gözləyir. |

Hər skillin ətraflı izahı [README.md](README.md) faylındadır.

## Töhfə vermək

Hər ölçüdə töhfə qəbul olunur: skilldə səhvi düzəltmək, yeni nümunə əlavə etmək, tərcümə etmək, yeni skill təklif etmək. Ətraflı: [CONTRIBUTING.md](CONTRIBUTING.md).

Öz layihə təcrübənizdən yeni skill hazırlamaq üçün [bu bələdçiyə](docs/skill-from-project.md) baxın (ingiliscə).

## Lisenziya

MIT.
