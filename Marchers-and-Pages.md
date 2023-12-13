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
