# Four rows, three orders

A reseller expects four orders. The import returns four rows. One sale is still missing.

Here’s an example of the problem behind my work on eBay order imports in [MountYield](https://www.mountyield.com/). The data and code below are illustrative.

## What came back

- **Page 1** returned orders `A` and `B`.
- **Page 2** returned orders `B` and `D`.

Counting both copies of `B` can inflate a sales report. Dropping the duplicate quietly leaves only three orders. Either way, the seller needs to know that the import is incomplete.

## What I’d test

1. **A complete import.** Give the second page `C` and `D`. Expect four distinct orders.
2. **An overlap.** Repeat `B` on the second page. Flag the duplicate even though the row count matches.
3. **An interrupted request.** Make page two fail after page one succeeds. Return an error before the first page can be mistaken for the full history.
4. **A moving target.** Change the reported total between pages. Flag the inconsistency.

<details>
<summary>Run a small count check in Node.js</summary>

Save this as `orders.mjs` and run `node orders.mjs`. It compares the IDs in received pages against the expected count, `n`. Network errors and changes to the reported total would be tested separately.

```js
import assert
  from 'node:assert/strict'

function check(pages, n) {
  const ids = pages.flat()
  const set = new Set(ids)
  const rows = ids.length
  if (set.size < rows) {
    return 'duplicate'
  }
  if (rows !== n) {
    return 'count mismatch'
  }
  return 'consistent'
}

const first = ['A', 'B']
const next = ['C', 'D']
const dup = ['B', 'D']

assert.equal(
  check([first, next], 4),
  'consistent'
)
assert.equal(
  check([first, dup], 4),
  'duplicate'
)
assert.equal(
  check([first], 4),
  'count mismatch'
)

console.log('3 passed')
```

</details>

## What the checks can’t prove

Even four distinct IDs can be wrong if the order list changes between requests. A stronger check would compare the result with a stable snapshot, if the API provides one. That’s why the example reports `consistent` instead of declaring an import complete.

[Back to Nick D.](../README.md)
