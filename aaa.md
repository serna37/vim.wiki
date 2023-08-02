
# plugins
- easymotion/vim-easymotion
- jiangmiao/auto-pairs
- mhinz/vim-startify
- junegunn/fzf
- junegunn/fzf.vim
- neoclide/coc.nvim
- github/copilot.vim
- sheerun/vim-polyglot
- uiiaoo/java-syntax.vim
- vim-airline/vim-airline
- vim-airline/vim-airline-themes
- thinca/vim-quickrun
- puremourning/vimspector
- junegunn/goyo.vim
- junegunn/limelight.vim

# plugins from CocInstall
- coc-explorer
- coc-lists
- coc-fzf-preview
- coc-snippets
- coc-sh
- coc-vimlsp
- coc-json
- coc-sql
- coc-html
- coc-css
- coc-tsserver
- coc-clangd
- coc-go
- coc-pyright
- coc-java

# debug
## TODO 工事中 
1. custom DAP adaptors on vimrc. all list is [here](https://github.com/puremourning/vimspector#supported-languages)
```.vimrc
let g:vimspector_install_gadgets = [ 'debugpy', 'CodeLLDB', 'delve', 'vscode-js-debug' ]
```
2. install gadget by vim command
```
:VimspectorInstall
```
3. create .vimspector.json on project root
```sh
curl https://raw.githubusercontent.com/serna37/vim/master/.vimspector.json > .vimspector.json
```
4. keymap is [here](https://github.com/puremourning/vimspector#visual-studio--vscode)

※ kind of Server hosting program cannot debug... only java can with `request: attach` [ref](https://zenn.dev/urawa72/articles/d942c96241200fd9adda#%E3%83%87%E3%83%90%E3%83%83%E3%82%B0)
