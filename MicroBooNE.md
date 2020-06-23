### How to compile and install wire-cell-prototype on gpvm?
```
$ cd /uboone/app/users/<user name>
$ git clone https://github.com/BNLIF/wire-cell.git wire-cell-prototype
$ cd wire-cell-prototype
$ ./switch-git-urls
$ git submodule init
$ git submodule update
$ git submodule foreach git checkout master
or $ git submodule foreach git pull

$ source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh
$ setup uboonecode v08_00_00_40 -q e17:prof

$ waf-tools/configure-for-ups <directory to install>
$ waf-tools/waf --notests -p install
```