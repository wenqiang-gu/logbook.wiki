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

### How to use the ported WireCell particle flow?
You can find the port module here 
/uboone/app/users/hanyuwei/v08_00_00_40/srcs/ubreco/ubreco/WcpPortedReco/ProducePort/WireCellPF_module.cc
All info is put in simb::MCparticle (https://nusoft.fnal.gov/larsoft/doxsvn/html/classsimb_1_1MCParticle.html)
The so called tagger label "neutrino_type" is shared by all particles as their StatusCode().

The bits for each tagger are listed below:
```
  bool cosmic = (neutrino_type >> 1) & 1U;
  bool numuCC = (neutrino_type >> 2) & 1U;
  bool NC = (neutrino_type >> 3) & 1U;
  bool nueCC = (neutrino_type >> 5) & 1U;
```
Two independent logic chains:
```
if not cosmic —> numuCC? —> NC (if not numuCC)
if not cosmic —> nueCC?
```
