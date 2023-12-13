All data types and schema for OpenMarch can be found in `frontend/src/Interfaces.tsx` and `backend/db/schema.rb`. Marchers, pages, and marcherPages are mirrored in spec from the backend to frontend. 

## Identifiers
Each `marcher`, `page`, and `marcher_page` has both an `id` and an `id_for_html`.

The `id` is the identifier the backend uses for the database. This is just an integer. (e.g. 7, 23, 957)

The `id_for_html` is just the `id` prepended with the type (e.g. "marcher_7", "page_23", "marcherPage_957"). This is used to combat duplicate integer ids when referencing objects in the DOM. 

## Marcher
A marcher, as defined in the database is the entity that contains all of the identifying details of a person in the ensemble. Each marcher is displayed as a dot on the field canvas.  
- `name` (optional)
- `drill_prefix`
- `drill_order`
- `drill_number`
- `id`
- `id_for_html`

### Instrument
The word **instrument** and **section** are used interchangeably depending on context. The UI will often display this data as the marcher's "section" but in the database it is stored as the marcher's `instrument` (even though that instrument could be "Color Guard" or "Drum Major". This is just due to legacy table naming and should likely be changed later.

### Drill Number
A marcher's `drill_number` is their unique individual identifier based on their section plus a number. 
(T1 -> Trumpet 1; F4 -> Flute 4; G9 -> Color Guard 9) When creating a marcher, the drill number is built in the backend from a **Drill Prefix** and a **Drill Order**. You cannot manually set the drill number directly. All drill numbers (combination of prefix and order) **must** be unique.

Note: this is not the same as their "id" which is the database identifier, never shown to the user. 

#### Drill Prefix
The `drill_prefix` is the letter(s) that comes first to denote section. The prefix is 1-3 capitalized letters. There are default prefixes for each instrument, though the designer is able to change the prefix to whatever letters they would like.

#### Drill Order
The `drill_order` is the number that comes after the `drill_prefix`. When creating marchers, OpenMarch will automatically increment the drill order based on preexisting drill numbers. 

## Page
A page 

## MarcherPage
OpenMarch uses a many-to-many relationship with marchers and pages. Each marcher has its own attributes (