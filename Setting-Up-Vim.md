# Setting Up Vim
<br>

If you are a Mac User, you will most likely have Vim pre-installed. <br />

If you wish to have MacVim Installed (similar functionality to gVim), please refer to <a href="https://github.com/nus-cs2030/2021-s1/wiki/Setting-Up-MacVim">here</a>!

## For Windows with WSL

If you have WSL installed, your WSL's Ubuntu should have Vim pre-installed. <br />
Otherwise, you can install from WSL terminal with `sudo apt install vim`.

## Working with `.vimrc` file

For all users, you can get the recommended `.vimrc` file [here](https://github.com/nus-cs2030/2021-s1/blob/master/.vimrc).

After downloading the `.vimrc` file, copy the `.vimrc` file to your home directory:
```
# For WSL
$ cp /mnt/c/Users/<your pc username>/Downloads/.vimrc ~/.vimrc

# For Mac
$ cp ~/Downloads/.vimrc ~/.vimrc
```

Proceed to perform these steps:
1. `vim ~/.vimrc`, press Enter to go into the Vim Editor
2. `:w! ++ff=unix` this command changes the file's (.vimrc) format to `unix`.

[Conversion of File Formats (Stack Overflow)](https://stackoverflow.com/questions/82726/convert-dos-line-endings-to-linux-line-endings-in-vim)