# Professional Video Editor pro Codex

AI skill pro technologické a historické dokumenty, vysvětlující videa a přípravu výstupů pro YouTube. Propojuje práci se scénářem, skutečným dabingem, archivními záběry, grafikou a zvukem v jednom produkčním postupu. Hlavním střižním prostředím je DaVinci Resolve s Fusion.

## Jak funguje

1. Codex načte pravidla ze souboru `SKILL.md`, index postupů a centrální registr dvanácti rolí. Podle zadání vybere potřebné role, například střih, technickou rešerši nebo kontrolu kvality.
2. Projde komentář a podklady. Nabídne časování scén a vybere doložené fotografie, videa, články a data. Podle projektu připraví střih, titulky, grafy, technické animace a zvuk.
3. U nového delšího videa Codex nejprve vyrenderuje prvních pět minut ke schválení. Po potvrzení pokračuje celým střihem, pokud zadání neurčí jiný postup.
4. U technického dokumentu propojí reálný záběr se schématem a drží stabilní kameru. Články přibližuje jedním plynulým pohybem. Zvýrazňovač začíná s prvním slovem příslušné pasáže v dabingu.
5. Podle zadání předá editovatelný projekt, export, SRT, název, popis, kapitoly i varianty náhledovek. Výstup se ověřuje v hotovém renderu a u použitých materiálů se eviduje původ a licence.

`agents/registry.json` uvnitř skillu směruje práci. Nativní profily Codexu jsou samostatné soubory TOML. Použij je, pokud jsou součástí balíčku a tvoje instalace Codexu podporuje vlastní role. [Dokumentace subagentů Codexu](https://learn.chatgpt.com/docs/agent-configuration/subagents)

## Skilly a rozhraní

| Součást | Úloha | Instalace a přístup |
|---|---|---|
| Professional Video Research Scriptwriter | Rešerše, ověřování tvrzení, scénář, čistý dabovací text, storyboard a licence | Samostatný skill pro předprodukci. Pracuje s dostupnými zdroji a nástroji Codexu. |
| DaVinci Resolve a Fusion | Editovatelná osa, kompozice, barevné korekce, Fairlight a render | Místní aplikace a její Scripting API. Žádný cloudový klíč. Přístup ověř podle instalované verze a nastavení. |
| Python, FFmpeg a FFprobe | Sestavení podkladů, kontrola obrazu a zvuku, měření a export | Lokální programy. Pro některé kontroly pohybu je potřeba Pillow a NumPy. |
| Cinematic Film | Volitelný render jednotlivých scén s fotografiemi, mapami a dokumenty | Lokální Python, Skia a FFmpeg. Případné další balíčky jsou v jeho `requirements.txt`. [Cinematic Film](https://github.com/Moh4696/cinematic-skill/tree/bf435561c6203f90f971300efe952b68b5ec3417/skills/cinematic-film) |
| Earshot, Real Sound a Real SFX / Clipwing | Syntéza, výběr a vrstvení ruchů | Earshot běží lokálně přes CLI, volitelně přes místní MCP. Rozšířená analýza může potřebovat místní modely CLAP a AST. Real SFX pracuje s dostupnými zvuky a jejich licencemi. [Earshot](https://github.com/Leonxlnx/earshot) · [Real SFX](https://github.com/Clipwing/skills/tree/main/skills/real-sfx) |
| HyperFrames to After Effects | Volitelný přenos vrstev a animací do After Effects | Úplný editovatelný výstup vyžaduje místní After Effects. Pro Resolve se vrstvy sestavují ve Fusion. [HyperFrames to After Effects](https://github.com/Clipwing/skills/tree/main/skills/hyperframes-to-after-effects) |
| Openverse | Vyhledávání fotografií a zvuku s dohledatelným původem | Pro přihlášený režim nastav místně `OPENVERSE_CLIENT_ID` a `OPENVERSE_CLIENT_SECRET`. Oprávnění použít materiál ověř u původního zdroje. [Openverse API](https://api.openverse.org/v1/) |
| Dodaný dabing nebo Voice Studio | Dodaná hlasová stopa řídí osu. Lokální TTS je volitelné podle dostupné instalace. | Pro dodané WAV či MP3 stačí soubor. U hlasové aplikace ověř její skutečné lokální rozhraní, dostupné modely a oprávnění k použití hlasu. |
| YouTube Studio | Název, popis, kapitoly, SRT, náhledovky a případné nahrání | Příprava metadat funguje lokálně. Pro nahrání v prohlížeči stačí přihlášený účet s přístupem ke kanálu. Samostatná automatizace přes YouTube Data API vyžaduje OAuth 2.0. [Autorizace YouTube Data API](https://developers.google.com/youtube/data/guides/authentication) |

Místní střih, kontrola a příprava metadat nepotřebují klíč k OpenAI API ani k placené službě. Zprovoznění konkrétního volitelného nástroje se řídí tím, co je na počítači skutečně dostupné. Údaje pro Openverse nebo jiné přihlášení patří do místního prostředí, mimo repozitář.

## První instalace

Otevři repozitář nebo rozbalený balíček v Codexu a zkopíruj do nové úlohy obsah souboru [INSTALACNI-PROMPT.md](INSTALACNI-PROMPT.md). Pro instalaci na úrovni účtu používá tento balíček adresář `~/.codex` nebo vlastní `CODEX_HOME`. Každý skill má svoji složku se souborem `SKILL.md`. [Dokumentace skillů](https://learn.chatgpt.com/docs/build-skills)

Po instalaci zahaj novou relaci Codexu a vyzkoušej krátkou úlohu se skutečným projektovým souborem. Třeba analýzu dabingu, návrh dvou záběrů a srovnání potřebných nástrojů podle jejich dostupnosti.

## Stažení

- **[Stáhnout opravený instalační ZIP](https://github.com/Tomatoucz/Professional-Video-Editor/releases/download/v1.24.0/professional-video-editor-1.24.0-skilly-opraveno.zip)**. Obsahuje hlavní skill, související skilly, 12 profilů a referenční ukázku Prusa Research. Pro novou instalaci použij tento soubor.
- **[Úplný produkční archiv](https://github.com/Tomatoucz/Professional-Video-Editor/releases/tag/v1.24.0)** obsahuje i volitelný zdrojový archiv Velký reprint. Stáhni obě části `.zip.part01` a `.zip.part02` i soubor `SHA256SUMS.txt`. Obsah je určený pro soukromou práci a zdrojová média si ponechávají svoje licence.

Na Windows spusť v adresáři se staženými částmi z terminálu `cmd.exe`:

```bat
copy /b professional-video-editor-1.24.0.zip.part01+professional-video-editor-1.24.0.zip.part02 professional-video-editor-1.24.0.zip
```

Na macOS a Linuxu spoj části příkazem:

```sh
cat professional-video-editor-1.24.0.zip.part01 professional-video-editor-1.24.0.zip.part02 > professional-video-editor-1.24.0.zip
```

Porovnej SHA-256 složeného ZIPu s kontrolním součtem v souboru `SHA256SUMS.txt`. Na Windows použij `Get-FileHash professional-video-editor-1.24.0.zip` v PowerShellu.
