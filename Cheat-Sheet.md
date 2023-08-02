# My action cheat sheet

If you use this vimrc and plugins are active, you can use there keymaps.<br>
The `cheat sheet popup` is disabled by default, However you can always see the `cheat sheet in popup window` by
`Space`*3times.<br>

## Basic
- default vim
- default fzf popup window

## WINDOW
- Ctrl + q/n : prev / next buffer
- Space x : close buffer
- Ctrl + hjkl : move window forcus
- ↑↓←→ : resize window
- Space t : terminal (popup window)
- Space z : zen mode

## MOTION
- tab / Shift-tab : 5row jump
- Ctrl + udfb : comfortable scroll
- Space w : f-scope toggle

## SEARCH
### file search
- Space e : explorer
- Space f : fuzzy finder files / git files
- Space h : fuzzy finder history
- Space b : fuzzy finder buffer

### word serch
- s : jump word with easy-motion
- Space s : incremental search word with easy-motion
- Space Space s : grep interactive from current buffer (coc-lists)
- \* : search word (original vim but dont move cursor)
- \# : search word (original vim but dont move cursor)
- Space q : quit search highlight
- Space g : grep interactive Recursive (ripgrep)

### jump/mark
- mm : marking toggle
- m p/n : prev/next mark
- mc : clear mark
- Space m : show mark list (coc fzf-preview)
- Space l : line (= NUM+G, but preview window)
- Space j : jumped history
- Space c : changed line

## EDIT
- (visual mode) Ctrl jk : move line
- (insert mode) Ctrl hljk : move cursor

## IDE
- Space v : IDE functions menu
(explain shortcut on popup window)

## on popup (default keymap)
- Ctrl + n/p : chose down/up
- Ctrl + d/u : preview down/up
- Tab : select
- Ctrl + q : selections -> quickfix
(with quickfix -> fzf-preview.QuickFix)