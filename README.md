# samig-skills

A Claude Code plugin marketplace with 12 skills, each written while doing real client work: websites, admin panels, storefronts and short-form video for businesses in Azerbaijan.

[Azərbaycanca](README.az.md)

## Install

In Claude Code:

```
/plugin marketplace add samigiman/samig-skills
```

Then install the plugins you want:

```
/plugin install anti-slop-skills@samig-skills
/plugin install ui-craft-skills@samig-skills
/plugin install shorts-video-skills@samig-skills
```

Each plugin's source lives in its own repository (linked below). Issues and pull requests about a specific skill go there. Issues about the catalog itself (a new skill idea, a broken install) go here.

## Plugins

### [anti-slop-skills](https://github.com/samigiman/anti-slop-skills)

Stops the default "AI-generated" look before it ships, and removes it from code that already has it.

| Skill | Use it when |
|---|---|
| `anti-slop-design` | You are designing or redesigning a site, app, admin panel or brochure and want to avoid purple gradients, emoji icons, template heroes, invented stats and centered three-card sections. |
| `deslop-ui` | You have existing HTML/CSS/React/Tailwind and want a scan for slop patterns, with a scanner script and fix recipes. |
| `deslop-copy` | Interface or marketing text sounds machine-written ("unlock", "seamless", "next level"). Covers English, Azerbaijani and Russian. |

### [ui-craft-skills](https://github.com/samigiman/ui-craft-skills)

Six narrow UX/UI skills. Each one has a clear trigger, so it does not take over unrelated work.

| Skill | Use it when |
|---|---|
| `product-ui-direction` | A new interface or a large redesign needs an original visual direction built from real users, content and the main task. |
| `reference-led-web-design` | The site must closely follow a given website, screenshot or approved mockup. |
| `commerce-ux-refinement` | A storefront's product discovery, variants, cart, stock, delivery or account flows confuse buyers. |
| `operational-dashboard-ux` | Operators can't filter, read dense data, see real progress or edit safely in an admin panel or dashboard. |
| `responsive-ui-verification` | You need proof that a UI change holds across screen sizes, locales and input methods. |
| `ui-deslop` | An existing product looks generic and you want to remove that while **keeping its brand and working flows**. |

`deslop-ui` or `ui-deslop`? `deslop-ui` is a pattern scanner with fix recipes and suits a codebase full of template output. `ui-deslop` is a lighter pass for a product whose brand and flows are already right.

### [shorts-video-skills](https://github.com/samigiman/shorts-video-skills)

Taken from producing 50+ animated science explainers for an Azerbaijani TikTok channel.

| Skill | Use it when |
|---|---|
| `animated-shorts-pipeline` | You want a script and voiceover turned into a finished 1080×1920 MP4: Canvas 2D scenes rendered with Playwright, captions synced word by word from the audio, ducked music and a cover image. |
| `elevenlabs-voiceover-handoff` | You need ElevenLabs voiceovers without wasting credits: see the price first, record one take, batch scripts and splice single sentences. |
| `fact-checked-shorts-scripting` | You need topic ideas, hooks that are provocative but true, sourced scripts and fact-checks for comments. |

`animated-shorts-pipeline` needs these installed locally:

| Requirement | macOS | Linux |
|---|---|---|
| Python 3 + `numpy`, `Pillow`, `playwright` | `brew install python && pip3 install numpy Pillow playwright && playwright install chromium` | `sudo apt install python3 python3-pip && pip3 install --break-system-packages numpy Pillow playwright && playwright install --with-deps chromium` |
| `ffmpeg` | `brew install ffmpeg` | `sudo apt install ffmpeg` |
| Node.js | `brew install node` | `sudo apt install nodejs` |
| Poppins | `brew install --cask font-poppins` | `mkdir -p ~/.local/share/fonts && for w in Bold Black; do curl -fsSL https://github.com/google/fonts/raw/main/ofl/poppins/Poppins-$w.ttf -o ~/.local/share/fonts/Poppins-$w.ttf; done && fc-cache -f` |
| Inter Display | `brew install --cask font-inter` | `sudo apt install fonts-inter` |

The render scripts launch system Chrome; remove `channel='chrome'` to use the bundled Chromium instead.

## Contributing

Contributions of every size are welcome: fixing a typo in a skill, adding a failing example, translating a skill, or proposing a new one. See [CONTRIBUTING.md](CONTRIBUTING.md).

Issues labeled [`good first issue`](https://github.com/samigiman/samig-skills/labels/good%20first%20issue) are small and well scoped.

## How skills get here

Every skill in this catalog started as a fix for a problem during a real project. The process is in [docs/skill-from-project.md](docs/skill-from-project.md), so you can use it for your own work too.

## License

MIT. Each plugin repository carries its own license file.
