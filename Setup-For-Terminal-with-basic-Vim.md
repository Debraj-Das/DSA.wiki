# Terminal alias and comment

set this line to you .bashrc file
```bash
alias gpp='c++ -Wall -Wconversion -Wfatal-errors -g -std=c++17 -DLOCAL'
```

# Complied the C++ file
```bash
gpp a.cpp -o a
```

# Setup for git bash for starting points
```vim
ru! defaults.vim                
set mouse=a                    
aug vimStartup | au! | aug END
let g:skip_defaults_vim = 1  
set encoding=utf-8
set ai                      
set showmatch              
set vb                    
set showmode             
set wildmode=list:longest,longest:full  
set wildmenu
set wildignore=*.docx,*.jpg,*.png,*.gif,*.pdf,*.pyc,*.exe,*.flv,*.img,*.xlsx
filetype on
filetype indent on
set smartindent         " even better autoindent (e.g. add indent after '{')
set nobackup
set nowritebackup
set backspace=indent,eol,start

if has("autocmd")
    autocmd BufReadPre COMMIT_EDITMSG,MERGE_MSG,git-rebase-todo setlocal fileencoding=utf-8
    autocmd BufReadPost *
      \ if line("'\"") > 0 && line("'\"") <= line("$")
      \           && &filetype !~# 'commit\|gitrebase'
      \           && expand("%") !~ "ADD_EDIT.patch"
      \           && expand("%") !~ "addp-hunk-edit.diff" |
      \   exe "normal! g`\"" |
      \ endif

      autocmd BufNewFile,BufRead *.patch set filetype=diff

      autocmd Filetype diff
      \ highlight WhiteSpaceEOL ctermbg=red |
      \ match WhiteSpaceEOL /\(^+.*\)\@<=\s\+$/
endif 

syntax on
set clipboard=unnamed
set clipboard^=unnamedplus
set relativenumber
set backspace=2
set laststatus=2
set autoread

set autoindent
set tabstop=4
set shiftwidth=4
set smarttab
set softtabstop=4
set foldmethod=manual
hi Visual cterm=NONE ctermbg=blue ctermfg=white

let mapleader = " "

nnoremap <Leader>s :source %<CR>
nnoremap <Leader>n :tabnew <CR>
map <Leader>j <esc>:tabprevious <CR>
map <Leader>k <esc>:tabnext <CR>
nnoremap <leader>h :set hlsearch!<CR>
inoremap <C-backspace> <esc>"_diwi

nnoremap <C-Down> :m+1<CR>
nnoremap <C-Up> :m-2<CR>
inoremap <C-Down> <esc>:m+1<CR>
inoremap <C-Up> <esc>:m-2<CR>
vnoremap <C-Down> :m '>+1<CR>gv=gv
vnoremap <C-Up> :m '<-2<CR>gv=gv 

vnoremap < <gv
vnoremap > >gv

nnoremap d "_d
vnoremap d "_d
noremap <C-a> ggVG

inoremap {<CR> {<CR>}<esc>ko

"---- Create template for C++ language ----"
autocmd BufNewFile *.cpp 0r ~/Desktop/DSA/CPSetup/Main_Boiler_Template.cpp

"---- formatting keybinding ----"
nnoremap <silent> <Leader>i :w <CR>:!~/Desktop/DSA/CPSetup/config/clang-format.exe -i  -style=file --fallback-style=Google *.cpp <CR>


```

***If you did not Known the vim than I suggest you use CPEditor which setting present in my reprojectory***