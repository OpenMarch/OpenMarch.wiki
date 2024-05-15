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

### Initialize Node Environment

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

Then, run `npm run dev` to start OpenMarch's Electron dev environment.
You should see a window pop up with OpenMarch and some dev tools.
If you do, that means you're all set and ready to start developing!

As always, feel free to ask me questions.

### Install canvas dependencies (if issue rebuilding electron)

If you're having electron rebuild problems (like I am on MacOS), you may need to recompile your canvas dependency.

Check the [node-canvas repo](https://github.com/Automattic/node-canvas?tab=readme-ov-file#compiling) for the most up-to-date compilation instructions.

> _From the node-canvas repo_:
>
> If you don't have a supported OS or processor architecture, or you use `--build-from-source`, the module will be compiled on your system. This requires several dependencies, including Cairo and Pango.
>
> For detailed installation information, see the [wiki](https://github.com/Automattic/node-canvas/wiki/_pages). One-line installation instructions for common OSes are below. Note that libgif/giflib, librsvg and libjpeg are optional and only required if you need GIF, SVG and JPEG support, respectively. Cairo v1.10.0 or later is required.
>
> | OS      | Command                                                                                                         |
> | ------- | --------------------------------------------------------------------------------------------------------------- |
> | macOS   | Using [Homebrew](https://brew.sh/):<br/>`brew install pkg-config cairo pango libpng jpeg giflib librsvg pixman` |
> | Ubuntu  | `sudo apt-get install build-essential libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev`        |
> | Fedora  | `sudo yum install gcc-c++ cairo-devel pango-devel libjpeg-turbo-devel giflib-devel`                             |
> | Solaris | `pkgin install cairo pango pkg-config xproto renderproto kbproto xextproto`                                     |
> | OpenBSD | `doas pkg_add cairo pango png jpeg giflib`                                                                      |
> | Windows | See the [wiki](https://github.com/Automattic/node-canvas/wiki/Installation:-Windows)                            |
> | Others  | See the [wiki](https://github.com/Automattic/node-canvas/wiki)                                                  |
>
> **Mac OS X v10.11+:** If you have recently updated to Mac OS X v10.11+ and are experiencing trouble when compiling, run the following command: `xcode-select --install`. Read more about the problem [on Stack Overflow](http://stackoverflow.com/a/32929012/148072).
> If you have xcode 10.0 or higher installed, in order to build from source you need NPM 6.4.1 or higher.
