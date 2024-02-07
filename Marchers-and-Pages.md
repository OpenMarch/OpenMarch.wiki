All data types and schema for OpenMarch can be found in `frontend/src/Interfaces.tsx` and `backend/db/schema.rb`. Marchers, pages, and marcherPages are mirrored in spec from the backend to frontend.



## `id` vs `id_for_html`
Each `marcher`, `page`, and `marcher_page` has both an `id` and an `id_for_html`.

The `id` is the identifier the backend uses for the database. This is just an integer. (e.g. "7", "23", "957")

The `id_for_html` is just the `id` prepended with the type (e.g. "marcher_7", "page_23", "marcherPage_957"). This is used to combat duplicate integer ids when referencing objects in the DOM.

## Marcher
A marcher, as defined in the database is the entity that contains all of the identifying details of a person in the ensemble. Each marcher is displayed as a dot on the field canvas.
- `name` (optional)
- `drill_prefix`
- `drill_order`
- `drill_number`
- `instrument`
- `id`
- `id_for_html`


#### Drill Prefix
The `drill_prefix` is the letter(s) that comes first to denote section. The prefix is 1-3 capitalized letters. There are default prefixes for each instrument, though the designer is able to change the prefix to whatever letters they would like.

#### Drill Order
The `drill_order` is the number that comes after the `drill_prefix`.
When creating marchers, OpenMarch will automatically increment the drill order based on preexisting drill numbers.

#### Drill Number
  A `drill_number` is a unique identifier for a marcher based on section plus a number.
  - T1 -> Trumpet 1
  - F4 -> Flute 4
  - G9 -> Color Guard 9

  When creating a marcher, the drill number is built in the backend from a `drill_prefix` and a `drill_order`.
  You cannot manually set the drill number directly. All drill numbers (combination of prefix and order) **must** be unique.

  Note: A drill number is not the same as their "id" which is the database identifier (which is never shown to the user).

#### Instrument
The word **instrument** and **section** are used interchangeably depending on context.
The UI will often display this data as the marcher's "section" but in the database it is stored as the marcher's `instrument` (even though that instrument could be "Color Guard" or "Drum Major".
This is just due to legacy table naming and should likely be changed later.

## Page
A page (or "set") is the collection of counts, measure numbers, and tempo that is the underlying count structure of a marching show.
The term page and set can be used interchangeably, but in the code it is almost always `page`.
- `name`
- `order`
- `counts`
- `tempo` (not implemented)
- `notes` (not implemented)
- `id`
- `id_for_html`

#### Name
A page `name` (or number as it's often called) is its unique identifier made up of a number, plus 0 or 1 letter if the page is a subset.
The term "name" and "number" can be used interchangeably, though in the database it is `name`.

A subset is a tool often used by drill designers to define a non-standard pathway in between pages that is not enough of a difference for it to be its own page.
The subset can go all the way to the letter 'Z' (Pg. 5A, 5B, 5C...) though it almost never goes past a few letters.
- Pg. 1
- Pg. 5
- Pg. 16A (subset between Pg. 16 and 17)

#### Order
An integer that defines the order that the page is in. This is separate from the name.

- Pg. 1 (order - 1)
- Pg. 1A (order - 2)
- Pg. 2 (order - 3)

#### Counts
The amount of counts (in the music) it takes for the marchers to get to that page.

- If Pg 4 is 8 counts, then the marchers needed to take 8 steps to get there.



## Marcher Page
A `marcher_page` holds the _x_ and _y_ coordinates and uses many-to-many relationship with marchers and pages.
Each `marcher`/`page` combination has its own `marcher_page`. If there are 12 marchers and 10 pages, then there are 120 marcherPages.

- `marcher_id`
- `page_id`
- `x`
- `y`
- `id`
- `id_for_html`

#### Marcher/Page Id
The database id for the given marcher and page. Not the same as drill number or page name.

#### X / Y
The coordinates the marcher is on the canvas for the given page. See Field Canvas Documentation for more information.

## Accessing and Modifying
OpenMarch is set up so that the frontend (what you see) and the backend (where the data is stored) is constantly in sync.
This means that there are particular ways a developer must interact with the data to make sure it is displayed and stored correctly.

### Accessing
While it may require planning to sync the frontend with the backend, it also requires attention to sync the frontend with itself.
All marchers, pages, and marcherPages are accessed throughout OpenMarch using global state from [Zustand](https://github.com/pmndrs/zustand).
If you're unfamiliar with how state in react works, it's not too complicated, ask ChatGPT to explain it.

> The TLDR is data that determines the behavior of a component and how it renders.
Each component in React can have its own state, which is managed internally by the component.
When the state of a component changes, React automatically re-renders the component to reflect the updated state.

All you need to understand about [Zustand](https://github.com/pmndrs/zustand) is that the "state" of marchers, pages, and marcherPages
is shared across the entire app. This is all defined in `frontend/src/stores/store.tsx`.

Here is an example - say that you're building a component that displays all of the marchers in the flute section.
```
// Import the store
import { useMarcherStore } from "../../stores/Store";

export default function FluteComponent() {
    const { marchers, marchersAreLoading } = useMarcherStore!();
    // marchers: Marcher[] - an array of all of the marcher objects
    // marchersAreLoading: boolean - whether the marchers are loading from the database
    //    (loading usually never takes more than a tenth of a second)

    return(
        <ol>
            {/* Filter out the marchers by "Flute" */}
            {marchers.filter(marcher => marcher.instrument === "Flute")
                .map((marcher: Marcher) => {
                    return <li key={marcher.id}>{marcher.name}</li>
                })
            }
        </ol>
    )
}
```

You do pretty much the same thing for pages with `usePageStore` and marcherPages with `useMarcherPageStore`.

It's important to note - **ALL ITEMS FROM THE STORE ARE READ ONLY** (marchers, pages, and marcherPages that is). You cannot do something like

```
import { usePageStore } from "../../stores/Store";

export default function BadComponent() {
    const { pages } = useMarcherStore!();

    // This will not actually modify the page's counts in the backend
    pages[7].counts = 16;
    .....
}
```

This brings up the next topic perfectly.

### Modifying
As all data of marchers, pages, and marcherPages is stored and synchronized in the backend at all times, all modifications of that data **must** be done through the database via API defined in `frontend/src/api/api.tsx` and `backend/config/routes.rb`.

```
import { updateMarcherPage } from "../../api/api";
import { useMarcherPageStore } from "../../stores/Store";

...

const { fetchMarcherPages } = useMarcherPageStore()!;
const marcher_id = 123;
const page_id = 32;

const updateMarcherPageFunction = (event: React.FormEvent<HTMLFormElement>) =>
{
    event.preventDefault();
    const form = event.currentTarget;
    const x = form['x-input-id'].value;
    const y = form['y-input-id'].value;

    // Refresh pages in the PageStore after making changes
    updateMarcherPage(marcher_id, page_id, x, y).then(() => fetchMarcherPages());
 };
```

Notice the call to `...then(() => fetchMarcherPages())`. This basically says to wait until the marcherPage has finished updating and then fetch the marcherPages.
This is how the frontend stays in sync with the backend.

Whenever a marcher, page, or marcherPage is modified, the changes **must** go through the API and `fetch_{marchers/pages/marcherPages}` **must** be called in a `.then({})` block or after `await`. Failing to do so will result in the application be de-synchronized with the backend. 

(Note, fetchMarcherPages will be changing soon to be more specific.ather than just fetching all of them (which can get very slow). Likely, OpenMarch will have a 3-page cache were the the current, previous, and next page are fetched and loaded on each call to fetch. 
