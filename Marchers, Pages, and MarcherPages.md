# Core Objects in OpenMarch

OpenMarch's editable state revolves around three main objects:

- Marchers
  - Contains all of the identifying details of a performer in the visual ensemble. E.g. name and drill number
- Pages
  - The collection of counts, measure numbers, and tempo that is the underlying count structure of a show.
  - Also called "sets" by some ensembles. Though, they are always Pages in the code.
- MarcherPages
  - The combination of the two. It holds the _x_ and _y_ coordinates for each Marcher/Page pair.
  - Each `Marcher`/`Page` combination has its own `MarcherPage`. If there are 12 marchers and 10 pages, then there are 120 marcherPages.

