# Dotfiles for linux (and possibly Windows)

All of my dotfiles are found in this repository. They are set up in a way that the repository can be managed via a custom alias command `config`. See [Installation](#installation) on how to setup this behaviour.

This repo also contains very useful little scripts (bash, python, binaries), mostly located in `~/.local/bin/` (that is added to PATH)

## Table of contents
1. [Supported applications](#supported-applications)
2. [XDG-Directories vs legacy dotfiles](#xdg-directories-vs-legacy-dotfiles)
3. [DABS support](#dabs-support)
4. [Installation](#installation)
    1. [Dependencies](#dependencies)
    2. [Use whole repository](#use-whole-repositories)
    3. [Cherry-Pick single dotfiles](#cherry-pick-single-dotfiles)
    4. [Customize repository location](#customize-repository-location)
    5. [Test](#test)
5. [Updating and further usage after installation](#updating-and-further-usage-after-installation)
6. [Contributing to this repository](#contributing-to-this-repository)


## Supported applications

| Application   | Dotfile type | Maintained         | Works out of box*  | Dependencies       | Required extra steps                    |
| ------------- | ------------ | ------------------ | :----------------: | ------------------ | --------------------------------------- |
| zsh           | XDG + Legacy | :heavy_check_mark: | :x:                | oh-my-zsh          | Install oh-my-zsh to `~/git/oh-my-zsh`  |
| nvim          | XDG          | :heavy_check_mark: | :x:                |                    | Run command `:PlugInstall`              |
| newsboat      | XDG          | :heavy_check_mark: | :heavy_check_mark: |                    |                                         |
| ~~sway~~      | XDG          | :x:                | :heavy_check_mark: |                    |                                         |
| i3            | XDG          | :heavy_check_mark: | :heavy_check_mark: |                    |                                         |
| polybar       | XDG          | :heavy_check_mark: | :heavy_check_mark: |                    |                                         |

"Maintained" means that I actively use this application with this configurations. If it is not maintained, I normally do not use this application anymore, but the (possibly outdated) dotfiles remain in this repository for everyone who uses the application anyway or for the case that I may return to the application.

\* "Works out of box" means that after the dotfiles are "installed" (basically only copied over), no more steps are needed to enable or use the configuration. Note that installing the dotfiles with DABS or dotfiles-installer-meta may automatically execute required extra steps to make these dotfiles work out of box. See [3. DABS support](#dabs-support) for more info.

## XDG-Directories vs legacy dotfiles

Welcome to one of the many keystones for a good linux rice: The dotfiles. 

Some applications already use the official standard for XDG-Directories (e.g. `~/.config`, `~/.local`) while others sit as plain dotfiles in the users home directory, cluttering it with dozens of files. I mark the different configuration styles in the table above as follows:

1. **XDG**: Fully uses XDG Directories. The corresponding configuration file is typically placed in `~/.config/application/config`.
2. **Legacy**: Does not use XDG as intended configuration customization. The file is typically placed in `~/.application`.
3. **Custom**: Uses an arbitrary configuration path that is somewhere inside the user's home directory. (e.g. `~/.mozilla` for most Mozilla applications: Firefox, Thunderbird...)
4. **Global**: Uses a global system directory (Mostly `/etc/application/...`). Inside this repository, these files are placed inside a special directory (`.config/dd-global/...`) and need to be copied over manually. (But there will be a script for that in the future!)


## DABS support
When deploying these dotfiles with [DABS](https://github.com/derdomee/DABS), every application customization should work flawlessly and out-of-box, regardless of the note in the application table above. DABS executes all "Required extra steps" for any application, including the installation of dependencies.

When installing this through [dotfiles-installer-meta](https://github.com/derdomee/dotfiles-installer-meta), "most" applications should work out-of-box. It will not install dependencies, but execute some "Required extra steps".

## Updating and further usage after installation
After a successfully installing the whole repository using the `config` alias, you can use `config` as a replacement for `git` in all regards of managing your dotfiles. For example, updating your dotfiles to the latest version from this repository, simply use
```bash
config pull
```

## Contributing to this repository
This repository shows my personal rice. **I will not accept any arbitrary pull request.**<br>
If you have any suggestions on what I should change in my configurations, you can use GitHub's new "Discussion" feature, placed directly next to the pull requests.<br>
If you find a typo in any of my dotfiles, you can either shut your mouth - or open a new issue for that, showing the world what a perfect human being you are.