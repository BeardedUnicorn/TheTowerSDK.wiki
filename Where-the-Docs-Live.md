> _Generated from the [thetowersdk repository](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main). Edits made here are overwritten on the next push — change the source file instead._

# Where the Docs Live


| Surface | What it is | Edit it? |
|---|---|---|
| [thetowersdk website](https://beardedunicorn.github.io/TheTowerSDK/) | Browsable docs, live demos, runnable examples | Generated |
| This repo | The source of truth: this README, [`docs/`](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main/docs), [`examples/`](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main/examples), [`templates/`](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main/templates) | **Yes** |
| [GitHub wiki](https://github.com/BeardedUnicorn/TheTowerSDK/wiki) | The same content, page-per-section, for reading on GitHub | **No — generated** |

Three surfaces, one source. Everything downstream is rendered from the files in this repository by
one command, so there is nothing to remember to update:

```bash
pnpm docs:seed    # regenerate the wiki pages and the shared code snippets
pnpm docs:check   # fail if any of them are stale (runs in `pnpm verify`)
```

The wiki also carries the game itself — a page for every workshop stat, lab, card, module and
ultimate weapon, plus tiers, tournaments, the vault and the patch notes. Those pages are generated
by [`scripts/game-wiki/`](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main/scripts/game-wiki) from this package's own data, so they say exactly what
the SDK says. Every release regenerates and publishes the wiki from the released tag.

The wiki is rendered by [`scripts/build-wiki.mjs`](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main/scripts/build-wiki.mjs). A GitHub wiki is a
separate repository that no pull request reviews, so hand-editing it would create a third docs
surface that silently drifts — every page carries a banner saying so, and an edit made there is
overwritten on the next push.

Code samples shared with the website come out of
[`scripts/build-doc-snippets.mjs`](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main/scripts/build-doc-snippets.mjs), which extracts marked regions
from files that `pnpm examples:run` **executes**. A hand-copied sample is correct on the day it
is pasted and silently wrong afterwards; an extracted one fails in CI before it can reach a page.

```ts
// >>> snippet: bot-in-one-line
const bot = createTowerBot({ commands: calculatorCommands() })
// <<< snippet
```

The link checker is strict on purpose: a relative link that escapes the package root resolves in the
authoring monorepo but 404s in the published repo, and it has found live ones.

---
