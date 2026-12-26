# The Kalyani Adventure Guide · How a saved place stays saved

Open the [field guide](https://dnti07.github.io/suru_kalyani/), search for a place and save it. Change the filter until the card disappears. The place still belongs to your favourites because a card and a saved ID are different things.

## What is inside index.html?

The page is self-contained. In a code editor, fold the large `PHOTO_ASSETS` line and search for the named functions. The [sharing banner](assets/share-banner.png) is a separate file used by link previews.

| Source location | What it controls |
| --- | --- |
| [Sources and places](index.html#L109-L146) | References, place records and the helpers that add locations. The ID connects a record to favourites and plans. |
| [read and persist](index.html#L208-L210) | Restore arrays from browser storage and save changes under keys beginning with `kalyani-v1-`. |
| [card and filtered](index.html#L215-L217) | Construct the card and check the selected area, category, quick filter and search words. |
| [renderPlaces and toggleSave](index.html#L218-L220) | Render a limited set of matches and keep saved controls in sync when a favourite changes. |
| [renderDays and recommendations](index.html#L243-L249) | Turn first-week tasks and choices into suggested activities. |
| [renderFood and renderSacred](index.html#L264-L268) | Present specialised views of the destination data. |
| [updateDesk](index.html#L304) | Apply the traveller’s time and cost assumptions to the selected stops. |
| [restoreBackupText](index.html#L315) | Check backup size, version and expected arrays before using recognised IDs and valid indexes. |
| [checks/validate.mjs](checks/validate.mjs) | Parse scripts and check static IDs, sharing metadata and the banner dimensions. |

## Trace the save button

```mermaid
flowchart TD
  A[Place ID from the card] --> B{Known place?}
  B -->|No| C[Ignore]
  B -->|Yes| D{Already saved?}
  D -->|Yes| E[Remove matching ID]
  D -->|No| F[Append ID]
  E --> G[Save choices in this browser]
  F --> G
  G --> H[Refresh saved controls]
```

The central expression in `toggleSave` is shown with extra spacing.

```js
favourites = favourites.includes(id)
  ? favourites.filter(x => x !== id)
  : [...favourites, id]
```

`includes` tests membership. `filter` keeps every other ID. The spread operator copies existing entries before adding one. Calling the function twice for the same place returns the membership to its starting state. Search only changes the visible list.

## Check the split by hand

The calculator shares transport across the group and adds each person’s food, tickets and reserve. With four people, shared transport of 800, food of 150, tickets of 50 and a reserve of 100, the example totals **500 per person**. Only the transport term is divided by four. These numbers illustrate the arithmetic and make no claim about actual prices.

## Check a change

Run `node checks/validate.mjs` in the repository. Then open `index.html` in a fresh browser profile. Save one place, hide it with a filter, clear the filter and reload. Export a fictional backup and restore it on a separate test origin. Confirm that an unknown place ID is ignored. The static checks cannot exercise those clicks.

When adding a destination, preserve existing IDs, attach dated sources and credit photographs in the notebook. Local storage belongs to the current browser origin. Moving to a different host can require a backup. Exported notes may contain personal information.
