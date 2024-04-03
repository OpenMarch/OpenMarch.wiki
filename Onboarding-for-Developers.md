# Onboarding for Developers

This guide will go cover every step needed to get OpenMarch's development environment running on your machine. Currently this guide **only covers MacOS** (though I've been told this works in Windows).

## IDE Setup

1. On MacOS, install [Homebrew](https://brew.sh)

   - `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
   - Helpful for installing packages. Not needed for OpenMarch, but much of this guide will be using it.

1. [VSCode](https://code.visualstudio.com)

   - `brew install --cask visual-studio-code` (or just install with the GUI)
   - Also not needed if you prefer another IDE, just what this guide is based on.

1. Clone OpenMarch and open it in VSCode
1. MacOS: Make sure that Xcode command line tools are installed.

## Initializing the OpenMarch dev environment

Assuming you have [Node Package Manager](https://docs.npmjs.com/cli/v8/commands/npm-install) installed...

- If not, install [Node Package Manager](https://docs.npmjs.com/cli/v8/commands/npm-install)
  - `$ brew install node`
  - You can use [Yarn](https://yarnpkg.com/) if you want, though I haven't tested this at all.

```bash
# (in repo root ./OpenMarch)
npm i
```

It will run for about a minute, there may be some deprecation warnings. You're good to go when you see this:

```bash
✔ Rebuild Complete

added 708 packages, and audited 709 packages in 54s

84 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

Then, run  `npm run dev` to start OpenMarch's Electron dev environment.
You should see a window pop up with OpenMarch and some dev tools.
If you do, that means you're all set and ready to start developing!

As always, feel free to ask me questions.
