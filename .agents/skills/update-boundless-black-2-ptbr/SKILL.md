---
name: update-boundless-black-2-ptbr
description: Safely upgrades the lucasliet/boundless-black-2-ptbr fork when a new upstream release of magickappy/boundless-black-2 is published. Merges upstream changes, preserves PT-BR fork invariants and GitHub Pages URLs, extracts and translates only new or modified ROM strings (plus site/docs/screenshots), rebuilds and audits the ROM and .xdelta patch, verifies tests, pushes, and publishes a new GitHub Release.
---

# About

Use this skill inside `lucasliet/boundless-black-2-ptbr` whenever a new version of `magickappy/boundless-black-2` is released.

It adapts the safety model of `upgrade-fork` (clean tree, rollback branch + tag, conflict preview, semantic sweep, repository-native validation) to the exact PT-BR localization pipeline of this repository.

## Fork invariants (never violate)

- **Upstream remote:** `upstream` → `https://github.com/magickappy/boundless-black-2.git` (`main`)
- **Origin remote:** `origin` → `https://github.com/lucasliet/boundless-black-2-ptbr.git` (`main`)
- **GitHub Pages URL:** `https://lucasliet.github.io/boundless-black-2-ptbr/`
- **GitHub Pages source:** `branch: "main"`, `path: "/"` (never `/docs`, otherwise relative links return 404)
- **Clean base ROM (gitignored):** `Pokemon - Black Version 2 (USA, Europe) (NDSi Enhanced).nds` (`536.870.912` bytes, `CRC32: d4427fd1`, `SHA-1: e51e6dfb8678a3d19dcd2a10691b96a569ca0abb`)
- **Never commit:** `*.nds`, `work/`, `.env*`, credentials, or secret files
- **Never use external LLM API keys** (`GEMINI_API_KEY`, `OPENAI_API_KEY`, `CLAUDE_API_KEY`, etc.) for translation; translate natively
- **Editorial standard (PT-BR):**
  - Follow the official localization style used in `blackrecomp` / `ai-memory`
  - Translate moves, abilities, and items, using Pokémon GO PT-BR as the reference and localizing in the same style whatever GO does not have
  - Preserve Pokémon species and proper names in English; in place names, translate the generic word and keep the name (`Striaton City` → `Cidade de Striaton`)
  - Keep game titles original except `Black`/`White` → `Preto`/`Branco` (e.g., `POKÉMON VERSÃO PRETA E VERSÃO BRANCA`)
  - Site and docs are translated **in place** (no EN/PT-BR language switcher)
- **Git commits:** Conventional Commits; **never** add AI attribution trailers (`Co-Authored-By:`, etc.)
- **GitHub Release notes:** End-user facing PT-BR only (no internal agent, Gate, or pytest jargon)
- **Emulator checks:** Strictly offscreen/headless + `SDL_AUDIODRIVER=dummy` (never pop windows onto the user's desktop)

---

# Step 0: Preflight & safety net

Confirm repository state, remotes, and clean base ROM:

```bash
git rev-parse --is-inside-work-tree
git status --porcelain
git branch --show-current
git remote -v
ls -lh "Pokemon - Black Version 2 (USA, Europe) (NDSi Enhanced).nds"
```

If the working tree is dirty, show changed paths and stop. Do not auto-stash.

Record the rollback point before any mutating operation:

```bash
HASH=$(git rev-parse --short HEAD)
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
BACKUP_BRANCH="backup/pre-upgrade-$HASH-$TIMESTAMP"
BACKUP_TAG="pre-upgrade-$HASH-$TIMESTAMP"
git branch "$BACKUP_BRANCH" HEAD
git tag "$BACKUP_TAG" HEAD
```

Consult `ai-memory` rules (`default/_global` and project scope, if available) before editing translation batches or docs.

---

# Step 1: Fetch upstream & detect new version

```bash
git fetch upstream --prune
BASE=$(git merge-base HEAD upstream/main)
git log --oneline --decorate "$BASE..upstream/main"
git diff --stat "$BASE..upstream/main"
git diff --name-status "$BASE..upstream/main"
```

Identify:
1. New upstream patch filename: `download/boundless-black-2-v<NEW>.xdelta` (and previous `v<OLD>`).
2. Updated site/doc files: `index.html`, `docs/index.html`, `credits/index.html`, `download/index.html`, `README.md`, `download/rom-patcher-js/**`.
3. New or modified images: `screenshots/*.{png,webp}`, `preview.png`.
4. Any new upstream release notes/changelog.

Preview conflicts without modifying history:

```bash
git merge --no-commit --no-ff upstream/main || true
git diff --name-only --diff-filter=U
git rev-parse -q --verify MERGE_HEAD >/dev/null && git merge --abort || true
```

---

# Step 2: Merge upstream preserving fork invariants

```bash
git merge upstream/main --no-edit
```

Resolve conflicts carefully one file at a time:
- **`README.md`, `index.html`, `download/index.html`, `docs/index.html`, `credits/index.html`:** keep PT-BR translations and `https://lucasliet.github.io/boundless-black-2-ptbr/` in `canonical`, `og:url`, and `og:image`, while porting any new upstream sections, version numbers, or structural updates.
- **`download/rom-patcher-js/RomPatcher.webapp.js`:** keep PT-BR UI strings while porting upstream bug fixes.
- **`download/boundless-black-2-v<OLD>.xdelta`:** remove old upstream patch only if upstream replaced/removed it; keep the active upstream patch needed as baseline.
- **`screenshots/*.{png,webp}` & `preview.png`:** keep localized images when unchanged upstream; if upstream replaced/added a screenshot, re-localize any English text in Step 5.
- **`.gitignore`:** ensure `*.nds`, `work/`, `.env*`, and `.pytest_cache/` stay ignored.

Finish the merge with `git diff --check` and confirm no conflict markers remain.

---

# Step 3: Apply new base patch & extract incremental text diff

Back up the previous merged translations so every unchanged string is preserved:

```bash
mkdir -p work/backups
cp -a work/translations "work/backups/translations-$TIMESTAMP"
cp -a work/extracted "work/backups/extracted-$TIMESTAMP"
```

Apply the new upstream `.xdelta` patch to the clean USA ROM to produce `work/base_bb2.nds` (using Node `download/rom-patcher-js/modules/RomPatcher.format.vcdiff.js` or `xdelta3` if installed).

Then re-extract all text banks from the new base ROM:

```bash
PYTHONDONTWRITEBYTECODE=1 uv run --offline --with ndspy python3 work/tools/extract_and_batch.py \
  --rom work/base_bb2.nds \
  --out work/extracted
```

Compute the exact delta between `work/backups/translations-$TIMESTAMP/{a002,a003,a11x}.json` and the newly extracted `work/extracted/`:
- **Unchanged `(bank, index, en)`:** keep the existing PT-BR `tr`.
- **New `(bank, index)` or changed `en`:** queue for translation in Step 4.
- **Removed `(bank, index)`:** drop from the new merged output (do not carry stale IDs).

Report counts of unchanged / new / modified / removed entries per NARC before translating.

---

# Step 4: Translate only new/modified strings & audit

1. Write incremental overrides into new JSONL batch files sorted last (so they cleanly override earlier batches):
   - `work/batches/a002/zz_v<NEW_SLUG>.jsonl`
   - `work/batches/a003/zz_v<NEW_SLUG>.jsonl`
   - `work/batches/a11x/zz_v<NEW_SLUG>.jsonl`
2. Preserve all Gen 5 control tags (`{F000:...}`) and line/page break conventions (`\n`, `{F000:BE00:}`, `{F000:BE01:}`) verbatim.
3. Verify every character used in new translations exists in all 3 NFTR fonts via `FontSuite.from_rom("work/base_bb2.nds").has_glyph(ch)`.
4. Run a targeted English-residue audit on the newly added/changed entries (checking `en == tr`, short English words, and high-frequency English terms such as `the`, `you`, `your`, `and`, `with`, `that`, `this`, `from`, `have`, `will`, `please`, `select`, `yes`, `no`). Distinguish intentional proper names/abilities/legacy banks (`a002:444`, `a002:445`, `a002:446`).

---

# Step 5: Update site, docs, URLs, and screenshots

1. Translate any new/changed prose in:
   - `index.html` (version badge, features, screenshot alt texts)
   - `docs/index.html` (new Pokémon/trainers/locations/items/tabs)
   - `credits/index.html`
   - `download/index.html` (`patchInfo`, `outputName`, `file`, version label, download link filename)
   - `README.md`
2. Semantic URL sweep — confirm zero stale URLs pointing to the old repo name or upstream GitHub Pages:

```bash
git grep -n -I "lucasliet\.github\.io/boundless-black-2/\|magickappy\.github\.io" -- ':!*.xdelta' ':!*.png' ':!*.webp'
```

Every `canonical`, `og:url`, `og:image`, and `README.md` site link must use:
- `https://lucasliet.github.io/boundless-black-2-ptbr/`
- `https://lucasliet.github.io/boundless-black-2-ptbr/download/`
- `https://lucasliet.github.io/boundless-black-2-ptbr/docs/`
- `https://lucasliet.github.io/boundless-black-2-ptbr/credits/`
- `https://lucasliet.github.io/boundless-black-2-ptbr/preview.png`

3. Inspect `screenshots/*.{png,webp}` and `preview.png`: if any image contains English text (e.g., battle messages or tagline), replace the battle text using the authentic `NFTRFont` bitmaps from `work/base_bb2.nds` (`font 0`) and exact PT-BR strings from `work/translations/*.json`, then visually verify every edited image before committing.

---

# Step 6: Build ROM & `.xdelta` patch and update checksums

```bash
PYTHONDONTWRITEBYTECODE=1 uv run --offline --with ndspy python3 work/tools/build_rom_and_patch.py \
  --base-patch "download/boundless-black-2-v<NEW>.xdelta" \
  --out-patch "download/boundless-black-2-v<NEW>-ptbr.xdelta" \
  --build-rom \
  --build-patch
```

Remove the superseded `download/boundless-black-2-v<OLD>-ptbr.xdelta` from git once the new patch is verified.

Update `download/index.html` with the new:
- `SHA-256` of `work/bb2_ptbr.nds`
- patch filename `boundless-black-2-v<NEW>-ptbr.xdelta`
- patch file size in MB (PT-BR decimal comma format, e.g., `91,9 MB`)
- version string (`v<NEW>`)

---

# Step 7: Validate & audit

Run the full verification suite:

```bash
BB2_GATE1=1 PYTHONDONTWRITEBYTECODE=1 uv run --offline --with ndspy --with pytest --with beautifulsoup4 pytest work/tests/ -v

PYTHONDONTWRITEBYTECODE=1 uv run --offline --with ndspy python3 work/tools/audit_rom.py \
  --clean "Pokemon - Black Version 2 (USA, Europe) (NDSi Enhanced).nds" \
  --base-patch "download/boundless-black-2-v<NEW>.xdelta" \
  --ptbr-patch "download/boundless-black-2-v<NEW>-ptbr.xdelta" \
  --translations-dir work/translations

PYTHONDONTWRITEBYTECODE=1 uv run --offline --with beautifulsoup4 python3 work/tools/audit_site.py --root .
```

Confirm zero errors and zero warnings, clean `git diff --check`, and that `git status` contains no `.nds` files, `work/`, or secrets.

If running a boot check in melonDS (`~/Applications/melonDS-x86_64.AppImage`), run strictly headless/offscreen (e.g., isolated Sway `WLR_BACKENDS=headless` + `SDL_AUDIODRIVER=dummy`) and clean up the temporary directory afterward.

---

# Step 8: Test copy, commit, push, Pages & Release

1. Copy the built ROM for local testing:

```bash
cp work/bb2_ptbr.nds "$HOME/Downloads/Boundless Black 2 v<NEW> PT-BR.nds"
```

2. Commit with Conventional Commits (no AI attribution trailers) and push:

```bash
git status --short
git add <tracked-files>
git commit -m "feat(pt-br): upgrade localization to Boundless Black 2 v<NEW>"
git push origin main
```

3. Verify GitHub Pages stays pointed at `main` / `/`:

```bash
gh api repos/lucasliet/boundless-black-2-ptbr/pages --jq '{status, html_url, source}'
```

If `source.path` is not `/`, reset it:

```bash
gh api -X PUT repos/lucasliet/boundless-black-2-ptbr/pages -f source[branch]=main -f source[path]=/
```

4. Publish the new GitHub Release (with end-user PT-BR notes, no internal jargon):

```bash
gh release create "v<NEW>-ptbr" \
  "download/boundless-black-2-v<NEW>-ptbr.xdelta" \
  --target main \
  --title "Boundless Black 2 v<NEW> (PT-BR)" \
  --notes "<end-user PT-BR release notes>"
```

---

# Step 9: Summary + rollback

Report:
- Previous vs. new upstream version and HEAD
- New / modified / removed string counts across `a002`, `a003`, `a11x`
- Site, docs, URL, and screenshot updates
- Built ROM `SHA-256` and `.xdelta` patch size
- Validation results (`pytest`, `audit_rom.py`, `audit_site.py`)
- GitHub Pages URL & Release URL
- Rollback tag and backup branch (`git reset --hard "$BACKUP_TAG"`)
