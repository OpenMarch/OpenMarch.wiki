If you're a seasoned open source developer and already have your IDE up and running, skip down to **Setting up the Backend**. 

This guide will go cover every step needed to get OpenMarch's development environment running on your machine. Currently this guide **only covers MacOS** though a lot of the information translates to Windows (guide coming soon, email for questions). All code blocks `that look like this` should be run in the terminal.

### IDE Setup
- On MacOS, install [Homebrew](https://brew.sh) 
  - `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
  - Helpful for installing packages. Not needed for OpenMarch, but much of this guide will be using it.
- [VSCode](https://code.visualstudio.com) 
  - `brew install --cask visual-studio-code`
  - Also not needed if you prefer another IDE, just what this guide is based on.
- Clone OpenMarch and open it in VSCode
- MacOS: Make sure that Xcode command line tools are installed.

### Backend Setup
- Install [Ruby](https://www.ruby-lang.org/en/documentation/installation/)
  - You may already have it. `ruby -v` to check.
  - `brew install ruby`
- Install [Ruby on Rails](https://guides.rubyonrails.org/v5.0/getting_started.html)
  - Check if you have ruby `ruby -v`
  - Check if you have SQLite3 `sqlite --version`
  - `gem install rails`
  - `rails -v`
