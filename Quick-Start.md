> _Generated from the [thetowersdk repository](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main). Edits made here are overwritten on the next push — change the source file instead._

# Quick Start


### Use The Game Data

```ts
import { LAB_CATALOG } from '@beardedunicorn/thetowersdk/data'

const costToMax = (lab) => lab.levels.reduce((sum, level) => sum + level.cost, 0)

const priciest = LAB_CATALOG
  .map((lab) => ({ name: lab.name, total: costToMax(lab) }))
  .sort((a, b) => b.total - a.total)[0]
```

Every `cost` is a plain number of coins. There is no scaling factor to apply and no currency field
to read first — a lab that costs 1.1 quadrillion is `1.1e15`, so you can add two labs together
without checking where either came from.

### Read a Save File

```ts
import { readFile } from 'node:fs/promises'
import { decodePlayerInfoSaveBytesAsync } from '@beardedunicorn/thetowersdk/node'
import { readLabsFromSaveRoot } from '@beardedunicorn/thetowersdk/save'
const { parsedRoot } = await decodePlayerInfoSaveBytesAsync(await readFile('tool_export.json'))

const labs = readLabsFromSaveRoot(parsedRoot)
if (!labs) throw new Error('This save has no lab research data.')
console.log(`${labs.researchedCount} researched, ${labs.maxedCount} maxed`)
```

Decode once, then extract whatever you need. Only official JSON exports are supported; private save files are rejected.
Private save files and legacy binary files are unsupported.

---
