## Install Gcc
1. Insert the Mac OSX Snow Leopard DVD
2. Open the Optional Software folder
3. Install XCode by clicking on the icon 

## Install Git
1. Visit the web page http://code.google.com/p/git-osx-installer/
2. Download the Git installer image
3. Double-click the image file (git-[...].dmg)
4. Double-click the Git virtual drive (white drive icon on desktop)
5. Double-click the package file (git-[...].pkg)
6. Continue the steps until ended
7. Move setup[...].sh file to the Desktop
8. Open the Terminal (Applications > Utilities)
9. Type in two commands
`cd Desktop`
`./setup\ git\ PATH\ for\ non-terminal\ programs.sh`
10. Log out of your OSX session
11. Log in again

## Install RVM
1. Open the Terminal (Applications > Utilities)
2. Type in the following commands

```bash
bash -s stable < <(curl -s https://raw.github.com/wayneeseguin/rvm/master/binscripts/rvm-installer)
source ~/.bashrc
rvm install ruby-1.9.3-p125
```

## Install PostgreSQL
1. Visit the webpage [PostgreSQL - Dowload - Mac OS X](http://www.postgresql.org/download/macosx/)
2. Download the PostgreSQL installer image
3. Double-click the PostgreSQL installer image PostgreSQL[...].dmg
4. Double-click the PostgreSQL virtual drive (white drive on desktop)
5. Double-click the PostgreSQL application (it is an installer)
6. Reboot your computer
7. Double-click the PostgreSQL installer image PostgreSQL[...].dmg again
8. Double-click the PostgreSQL virtual drive (white drive on desktop) again
9. Double-click the PostgreSQL application (it is an installer) again

## Install Ontohub
1. Open the Terminal (Applications > Utilities)
2. Type in the following commands

```bash
mkdir ~/Repositories
cd ~/Repositories
git clone <ontohub:uri>
cd ontohub
bundle install
rake sunspot:solr:start
```

## Install Hets
1. Visit the web page http://www.informatik.uni-bremen.de/agbkb/forschung/formal_methods/CoFI/hets/installation_e.htm
2. Download the Hets installer image
3. Double-click the image file (hets-[...].dmg)
4. Double-click the Hets virtual drive (white drive icon on desktop)
5. move the Hets.app to your Application-Folder