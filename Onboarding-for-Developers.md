
This guide will go cover every step needed to get OpenMarch's development environment running on your machine. It's specifically targetted for people who are new to web development entirely.

For more details on development, beyond just installation go to <https://openmarch.com/developers/codebase/> or any of the other developer guides.

## Installing Node

Node (or Node.js) is how we run the development environment on your computer to test locally.

You could just install Node directly, but it's easier and often recommended to do it through NVM (node version manager).

### MacOS

From - <https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating>

> If you have Node installed on your computer, be sure to uninstall it before trying to install NVM

1. Install NVM

    ```bash
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
    ```

1. Add NVM to your `.zshrc` file (basically a config for your terminal)

    ```bash
    echo 'export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"' >> ~/.zshrc
    echo '[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm' >> ~/.zshrc
    ```

1. Test to make sure it worked

    ```bash
    nvm --version
    # should output some number
    ```

1. Install and use Node v22

    ```bash
    nvm install 22
    nvm use 22
    ```

1. Confirm it worked

    ```bash
    node --version
    # should be 22.x.x
    ```

### Windows

This can be a lot trickier than Mac... You only have to do this once though, so please don't be discouraged! Use AI to help and power through :)

1. Follow Microsoft's very verbose instructions - <https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-windows>
1. Install and use Node v22

    ```bash
    nvm install 22
    nvm use 22
    ```

1. Confirm it worked

    ```bash
    node --version
    # should be 22.x.x
    ```

## Setting up OpenMarch for development

These steps are the same whether you're helping us with the desktop app or website.

1. Download [VSCode](https://code.visualstudio.com/)
1. Install `pnpm` and confirm it worked

    ```bash
    npm install -g pnpm

    # after install
    pnpm --version
    ```

1. Clone the [OpenMarch repository](https://github.com/OpenMarch/OpenMarch) (through any of these means)
   - [GitHub Desktop](https://desktop.github.com/download/) - through a UI (easiest if you're new to git)
   - [Git CLI](https://git-scm.com/) - most common

       ```bash
       git clone https://github.com/OpenMarch/OpenMarch.git
       ```

   - [GitHub CLI](https://cli.github.com/) - my favorite (the GitHub CLI is very helpful)

       ```bash
       gh repo clone OpenMarch/OpenMarch
       ```

1. Open the OpenMarch folder (the one you cloned) in VSCode
1. Open a [terminal in VSCode](https://code.visualstudio.com/docs/terminal/basics)
1. Install the dependencies for OpenMarch

    ```bash
    # in the openmarch folder
    pnpm install
    ```

1. Try it out!

    ```bash
    # start the desktop app
    pnpm desktop dev

    # start the website
    pnpm site dev
    ```

   - More commands at - <https://openmarch.com/developers/codebase/>

Please don't hesitate to reach out on Discord if you are having issues. I have heard that windows and Linux users especially run into some friction. I'd love to update this guide with more info for them

On my monitor, I have a sticky note that says "We choose to do the other things, not because they are easy, but _because they are hard_.
Web dev isn't easy when you start. It's confusing, it's messy, and it's not like your Java coding assignments from freshman year.
You dive into it, you get annoyed at it, and eventually pick it up.
Don't give up!

As always, please don't hesitate to reach out on Discord if you are having issues. I have heard that windows and Linux users especially run into some friction. I'd love to update this guide with more info for them
