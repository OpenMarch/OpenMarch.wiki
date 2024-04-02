# Onboarding

This guide will go cover every step needed to get OpenMarch's development environment running on your machine. Currently this guide **only covers MacOS** though a lot of the information translates to Windows (guide coming soon, email for questions). All code blocks `that look like this` should be run in the terminal.

## IDE Setup
- On MacOS, install [Homebrew](https://brew.sh)
  - `$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
  - Helpful for installing packages. Not needed for OpenMarch, but much of this guide will be using it.
- [VSCode](https://code.visualstudio.com)
  - `$ brew install --cask visual-studio-code`
  - Also not needed if you prefer another IDE, just what this guide is based on.
- Clone OpenMarch and open it in VSCode
- MacOS: Make sure that Xcode command line tools are installed.

## Initializing the OpenMarch dev environment
Assuming you have [Node Package Manager](https://docs.npmjs.com/cli/v8/commands/npm-install) installed...
>  - Install [Node Package Manager](https://docs.npmjs.com/cli/v8/commands/npm-install)
>    - `$ brew install node`
>    - You can use [Yarn](https://yarnpkg.com/) if you want, though I haven't tested this at all.

```
(in repo root ./OpenMarch)
$ npm i
```

It will run for about a minute, there may be some deprecation warnings. You're good to go when you see this -
```
✔ Rebuild Complete

added 708 packages, and audited 709 packages in 54s

84 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

Then, run  `$ npm run dev` to start OpenMarch's electron dev environment.
You should see a window pop up with OpenMarch and some dev tools.
If you do, that means you're all set and ready to start developing!

<!-- **Note -** you can always look in `package.json` in the root directory for scripts and what they do. -->

<!-- ### Backend Setup
- Install [Ruby](https://www.ruby-lang.org/en/documentation/installation/)
  - You may already have it. `ruby -v` to check.
  - `$ brew install ruby`
- Install [Ruby on Rails](https://guides.rubyonrails.org/v5.0/getting_started.html)
  - Check if you have ruby `ruby -v`
  - Check if you have SQLite3 `sqlite --version`
  - `$ gem install rails`
  - `$ rails -v`
- Open a terminal in the `OpenMarch/backend` directory
- `$ bundle install`
  - in the backend dir
  - install all required gemfiles
- `$ rails db:create`
  - create the database
- `$ rails db:migrate`
  - migrate and apply schema to database
- And finally `$ rails server`
  - launch the backend server
- If you see something like this, you're golden.
```
=> Booting Puma
=> Rails 7.0.7.2 application starting in development
=> Run `bin/rails server --help` for more startup options
Puma starting in single mode...
* Puma version: 5.6.7 (ruby 3.0.0-p0) ("Birdie's Version")
*  Min threads: 5
*  Max threads: 5
*  Environment: development
*          PID: 10509
* Listening on http://127.0.0.1:3001
* Listening on http://[::1]:3001
Use Ctrl-C to stop
``` -->

<!-- ### Frontend Setup
- open a **new terminal** in the OpenMarch/fronted directory
  - `$ cd ../frontend`
- Install [Node Package Manager](https://docs.npmjs.com/cli/v8/commands/npm-install)
  - `$ brew install node`
  - You can use [Yarn](https://yarnpkg.com/) if you want.
- `$ npm i`
  - in the frontend directory
  - Install all required packages
  - You may see something like `13 vulnerabilities (7 moderate, 6 high)`. It's a work in progress
- Finally, `$ npm start`
- If it doesn't launch automatically, go to [localhost:3000](http://localhost:3000/) in your browser.
  - Make sure the backend is running in the other terminal
- **OpenMarch** should be up and running!

### To summarize
When booting up OpenMarch
- Launch backend in backend dir
  - `$ rails server`
- Launch frontend in frontend dir
  - `$ npm start`
- In VSCode, you can use split terminals with the integrated terminal window (Cmd + J) -->
