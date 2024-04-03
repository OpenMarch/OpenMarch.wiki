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

## Commonalities between all of these objects

### Global State and Stores

OpenMarch is set up so that the frontend (what you see) and the backend (where the data is stored) is constantly in sync.
This means that there are particular ways a developer must interact with the data to make sure it is displayed correctly, stored correctly, and never out of sync.

All Marchers, Pages, and MarcherPages are accessed throughout OpenMarch using global state from [Zustand](https://github.com/pmndrs/zustand) stores.
If you're unfamiliar with how state in react works, it's not too complicated, ask ChatGPT to explain it.

> The TLDR is that "state" is data that determines the behavior of a component and how it renders.
Each component in React can have its own state, which is managed internally by the component.
When the state of a component changes, React automatically re-renders the component to reflect the updated state.

The only thing you need to understand about Zustand is that the state of Marchers, Pages, and MarcherPages are shared across the entire app via Zustand stores (so they're easy to access and we don't need to pass them down as prop arguments).

### Accessing

We can access (or read) the current marchers in two different ways.

- Accessing straight from the database
  - `Marcher.getMarchers()`, `Page.getPages()`, and `MarcherPage.getMarcherPages()`
  - Returns a static array `Marcher[]`, `Page[]`, or `MarcherPage[]`
  - _Not recommended_ for pretty much all uses (outside of updating the global store)
  - While this will be up-to-date at the time of accessing,the second any objects are added or modified, this array will have expired
  - We already have all of these objects in stores, so there's not many reasons to ping the database more
- Using the global Zustand stores
  - Ensures that the data is always stateful and up to date
  - When an object is modified or added in one component, all other components using this store will receive these updates. This ensures whole-app synchronization
  - _Must be accessed from a React component_. More on this later

We're going to stick with the global stores for the rest of this tutorial, as it is what you will be using most of the time.

If you look in `/src/global/stores/`, you will see a list of folders (`marchers/`, `pages/`, etc). These are all of the stores that we have access to. You can go into each folder and look at the `{name}/{name}StoreCreator.ts` to see what functions are available. Let's look at the marcher store.

```typescript
// Code may be different at time of reading. Idea still stays the same

/**** src/global/stores/marcher/marcherStoreCreator.ts ****/
import { type StateCreator } from "zustand";
import { Marcher } from "@/global/classes/Marcher";

export interface MarcherStoreInterface {
    marchers: Marcher[]
    fetchMarchers: () => Promise<void>;
}

export const marcherStoreCreator: StateCreator<MarcherStoreInterface> = (set) => ({
    marchers: [],

    /**
     * Fetch the marchers from the database and updates the store.
     * This is the only way to update retrieve the marchers from the database that ensures the UI is updated.
     * To access the marchers, use the `marchers` property of the store.
     */
    fetchMarchers: async () => {
        const receivedMarchers = await Marcher.getMarchers();
        const sortedMarchers = receivedMarchers.sort((a, b) => Marcher.compare(a, b));
        set({ marchers: sortedMarchers });
    },
});

/**** src/global/stores/marcher/useMarcherStore.ts ****/
export const useMarcherStore = create<MarcherStoreInterface>(marcherStoreCreator);
```

What's going on here? This is a Zustand store with two properties - `marchers` and `fetchMarchers()`. `marchers` is simply an array of marchers (`Marcher[]`) which is what we will use if we want to access the stateful Marchers. `fetchMarchers()` is a function (`Promise<void>`) that gets the marchers from the database, sorts them, and then updates the state. `fetchMarchers()` is only used to update the state and does not return the list of marchers it gets.

#### Accessing Example

Maybe you're following along, maybe you aren't. Let's try an example! Say we want to get all of the marchers that are in the tuba section. First, let's create a component that lists all the marchers.

```tsx
import { useMarcherStore } from "@/stores/marcher/useMarcherStore";

export default function TubaComponent() {
    const { marchers } = useMarcherStore(); // connects to the store that holds global state

    return (
        <ul>
            {marchers.map((marcher) => {
                return (
                    <li key={marcher.id_for_html}>
                        {marcher.drill_number}, {marcher.name}, {marcher.section}
                    </li>
                );
            })}
        </ul>
    );
}
```

This would look something like this:

![Marcher List](./images/marcher_list.png)

Next, we just need to filter by only displaying marchers in the tuba section

```tsx
...
  return (
      <ul>
          {marchers.filter((marcher) => marcher.section === "Tuba")
              .map((marcher) => {
                  return (
                      <li key={marcher.id_for_html}>
                          {marcher.drill_number}, {marcher.name}, {marcher.section}
                      </li>
                  );
              })}
      </ul>
  );
```

This would remove the first two flutes, giving us this:

![Tuba list](./images/tuba_list.png)

Try and throw this into a component. Take out the `<Canvas />` from `App.tsx` if you want to.
A foundational understanding of React and Typescript will be very helpful to know what's happening.
Don't be too intimidated though!
We've all looked at React code after taking a Java/Python class and said "what the heck is even happening?"
Mess around, break things, and learn.

### Modifying

Modify Marchers, Pages, and MarcherPages is actually quite easy.
There's a handful of functions that need to be called in order to send the updated objects to the database and ensure the rest of the app gets those updates. But, I've packaged all of that to be inside the `Marcher.ts`, `Page.ts`, and `MarcherPage.ts` classes. (you're welcome)

Each class has a function like `updatePages(modifiedPages: ModifiedPagesArgs[])` that takes a list of arguments to update the database with.
This function will automatically call `fetchPages()` that will ensure that the stores containing the global state get updated.

#### Modifying Example

Let's continue with the `<TubaComponent />`.
We're going to make two buttons, one that capitalizes the all of the letters in the name, and one that makes them all lower case.
Very useful, I know.

First let's create the functions that will turn the names uppercase.

```tsx
/**** TubaComponent.tsx ****/
...

  const namesToUpper = useCallback(() => {
      // Create an empty array to store the modified marchers
      const modifiedMarchers: ModifiedMarcherArgs[] = [];

      // Loop through each marcher and add their id and uppercase name to the modifiedMarchers array
      marchers.forEach((marcher) => {
          modifiedMarchers.push({
              id: marcher.id, // the id of the marcher to modify
              name: marcher.name.toUpperCase(), // the new name to give the marcher
          });
      });

      // Update the marchers with the modified marchers
      Marcher.updateMarchers(modifiedMarchers);
  }, [marchers]);

...
```

Lots going on here. First, `ModifiedMarcherArgs` is just a type that defines the editable fields of a marcher.
For instance, you can edit a marcher's name and section, but you can't edit their ID.
All editable classes have an interface like this I've defined, so you can always look at what you're able to edit.
This interface also requires that you _provide_ the marcher's ID so that the database knows which marcher it is changing

Then, we're looping through each marcher (remember that we got from `useMarcherStore()`) and making the name upper case in this new array.

Lastly, we just call `Marcher.updateMarchers()` with the new array and boom! We're done!

> If you're looking at this `useCallback()` thing and are confused, don't worry, it's all part of React.
> Put simply, `useCallback()` is just a way to ensure that functions themselves remain up-to-date.
> Since `marchers` can change at any point, we need to tell React that this function should refresh when `marchers` changes (which we define with that dependency array `[marchers]`).
> This means, whenever we call `namesToUpper()`, we can be confident that it will have access to the most current and stateful marchers.

Enough talk, let's throw this in a button and see what happens!

```tsx
import { Marcher, ModifiedMarcherArgs } from "@/global/classes/Marcher";
import { useMarcherStore } from "@/stores/marcher/useMarcherStore";
import { useCallback } from "react";
import { Button } from "react-bootstrap";

export default function MarcherList() {
    const { marchers } = useMarcherStore();

    const namesToUpper = useCallback(() => {
        // Create an empty array to store the modified marchers
        const modifiedMarchers: ModifiedMarcherArgs[] = [];

        // Loop through each marcher and add their id and name to the modifiedMarchers array
        marchers.forEach((marcher) => {
            modifiedMarchers.push({
                id: marcher.id,
                name: marcher.name.toUpperCase(),
            });
        });

        // Update the marchers with the modified marchers
        Marcher.updateMarchers(modifiedMarchers);
    }, [marchers]);

    return (
        <>
            <ul>
                {marchers.filter((marcher) => marcher.section === "Tuba")
                    .map((marcher) => {
                        return (
                            <li key={marcher.id_for_html}>
                                {marcher.drill_number}, {marcher.name}, {marcher.section}
                            </li>
                        );
                    })}
            </ul>
            <Button variant="primary" onClick={namesToUpper}>Uppercase</Button>
        </>
    );
}
```

![Uppercase before](./images/uppercase_before.png) -->
![Uppercase after](./images/uppercase_after.png)

Wow! How useful! Let's do the opposite.

```tsx
...
    const namesToLower = useCallback(() => {
        const modifiedMarchers: ModifiedMarcherArgs[] = [];

        marchers.forEach((marcher) => {
            modifiedMarchers.push({
                id: marcher.id,
                name: marcher.name.toLowerCase(),
            });
        });

        Marcher.updateMarchers(modifiedMarchers);
    }, [marchers]);

    return (
        <>
            <ul>
                {marchers.filter((marcher) => marcher.section === "Tuba")
                    .map((marcher) => {
                        return (
                            <li key={marcher.id_for_html}>
                                {marcher.drill_number}, {marcher.name}, {marcher.section}
                            </li>
                        );
                    })}
            </ul>
            <Button variant="primary" onClick={namesToUpper}>Uppercase</Button>
            <Button variant="primary" onClick={namesToLower}>Lowercase</Button>
        </>
    );
...
```

Despite how perfect this incredible code may look, we can do better.
Notice how `namesToLower` uses pretty much the same code as `namesToUpper` aside from one line.

```tsx
import { Marcher, ModifiedMarcherArgs } from "@/global/classes/Marcher";
import { useMarcherStore } from "@/stores/marcher/useMarcherStore";
import { useCallback } from "react";
import { Button } from "react-bootstrap";

export default function MarcherList() {
    const { marchers } = useMarcherStore();

    const namesToCase = useCallback((caseType: "upper" | "lower") => {
        const modifiedMarchers: ModifiedMarcherArgs[] = [];

        marchers.forEach((marcher) => {
            modifiedMarchers.push({
                id: marcher.id,
                name: caseType === "upper" ? marcher.name.toUpperCase() : marcher.name.toLowerCase(),
            });
        });

        Marcher.updateMarchers(modifiedMarchers);
    }, [marchers]);

    return (
        <>
            <ul>
                {marchers.filter((marcher) => marcher.section === "Tuba")
                    .map((marcher) => {
                        return (
                            <li key={marcher.id_for_html}>
                                {marcher.drill_number}, {marcher.name}, {marcher.section}
                            </li>
                        );
                    })}
            </ul>
            <Button variant="primary" onClick={() => namesToCase('upper')}>Uppercase</Button>
            <Button variant="primary" onClick={() => namesToCase('lower')}>Lowercase</Button>
        </>
    );
}
```

![lowercase](./images/lowercase.png)

Earth shattering.

### Conclusion

I know this tutorial was super simple, but this is really the roots of doing anything in OpenMarch!
I hope to have more details on the Canvas and CanvasMarchers (which is how we edit marcher coordinates using the field GUI).
When I'm building these things, I try and make it as easy as possible to understand for anyone with even a little coding experience and comment as I go best I can.

On my monitor, I have a sticky note that says "We choose to do the other things, not because they are easy, but _because they are hard_.
Web dev isn't easy when you start. It's confusing, it's messy, and it's not like your Java coding assignments from freshman year.
You dive into it, you get annoyed at it, and eventually pick it up.
Don't give up!

As always, let me know if you have any questions!
