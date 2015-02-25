# TODO: Automate this, via...
* ... a workstation setup repo/script, we will use sprout-wrap: https://github.com/pivotal-sprout/sprout-wrap
   * We can fork sprout-wrap and add our own custom additions, e.g. leveraging (as sprout already does for other things):
  * ... [homebrew](https://github.com/Homebrew/homebrew)
  * ... [homebrew casks](https://github.com/caskroom/homebrew-cask)
* And possibly add a standard dotfiles config: [dotfiles](http://dotfiles.github.io/)

# Manual setup (i.e. without sprout-wrap)
## SSH Key Generation
- [ ] `ssh-keygen -t rsa` # with no passphrase.  Creates keypair in ~/.ssh

## Homebrew Setup
- [ ] Install [homebrew](https://github.com/Homebrew/homebrew)
- [ ] Run `brew doctor` periodically and fix any warnings

## Homebrew Libs (TODO: flesh this out...)
- [ ] postgres
- [ ] watch
- [ ] git (?)
- [ ] Others???

## Git setup
- [ ] Use SSH keys (TODO: details)
- [ ] Add proper global git config (TODO: anything else?)
  - [ ] `git config --global push.default current`
  - [ ] `git config --global user.name Your Name`
  - [ ] `git config --global user.email you@example.com`

## Ruby Setup
- [ ] Install [ruby-install](https://github.com/postmodern/ruby-install) via homebrew: `brew install ruby-install`
- [ ] Use ruby-install to install needed version of ruby (whatever is in PROJECT_ROOT/.ruby-version): `ruby-install ruby 2.1.4`
- [ ] Install [chruby](https://github.com/postmodern/chruby) via homebrew: `brew install chruby`
  - [ ] Configure chruby (see Configuration and Auto Switching sections in chruby docs to add lines to `.bashrc`)

## RubyMine Setup
- [ ] Install [RubyMine](https://www.jetbrains.com/ruby/download/)
- [ ] Turn on Autoscroll to/from source (gear at top of Project tool window)
- [ ] Ensure your project .gitignore ignores `.idea` folder
- [ ] Globally ignore `.idea` folder:
  - [ ] Run `git config --global core.excludesfile ~/.gitignore_global`
  - [ ] Create a `.gitignore_global` file in your home directory and add `.idea`.
  - [ ] Save the file and run `git status` to see it's ignored.
  - [ ] `git add .`, `git commit -m "message"` and `git push` from your project folder.

# Sprout-wrap setup (work in progress)

## Installing Yosemite from scratch

### Example H3

* TODO: ...

```
$ example command line
```

## Running Sprout-wrap on a fresh Yosemite

TODO: ...

### etc...