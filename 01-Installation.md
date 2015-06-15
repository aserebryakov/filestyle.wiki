Installation
=========

#### Step 1: Install filestyle

##### Pathogen

    $ cd ~/.vim/bundle
    $ git clone https://github.com/aserebryakov/filestyle.git

##### NeoBundle

    NeoBundle 'aserebryakov/filestyle'

##### Without plugin manager

Clone or download this repository and copy its contents to your `~/.vim/`
directory.

#### Step 2: Check your colorscheme (Vim only)

When using Vim (not gVim), make sure your colorscheme explicitly defines
`ctermbg` in a `Normal` highlight group as it is required for the ignore
patterns feature. For example:

    hi Normal ctermbg=15