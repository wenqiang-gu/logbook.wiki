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

### How to setup WireCell Prototype environment?
```
export WCP_INSTALL=/uboone/app/users/wgu/wire-cell-prototype/install
export PATH=${WCP_INSTALL}/bin:$PATH
export LD_LIBRARY_PATH=${WCP_INSTALL}/lib:${WCP_INSTALL}/lib64:$LD_LIBRARY_PATH
export PYTHONPATH=${WCP_INSTALL}/lib:${WCP_INSTALL}/lib64:$PYTHONPATH
```
Change your $WCP_INSTALL accordingly.

### How to convert nue selection file to bee dispalay?
See [Here](https://github.com/BNLIF/wire-cell/blob/master/bee/readme)
```
python dump_json.py nue_selection_file.root flash cluster deadarea simple charge
./upload-to-bee.sh to_upload.zip
```

### How to get POT for BNB and EXT BNB data?
```
/uboone/app/users/zarko/getDataInfo.py -v2 --run-subrun-list runsubrun_list.txt
```
For BNB, "tor875" indicates the POT. "E1DCNT" indicates the trigger number.
For EXT BNB, "EXT" indicates the trigger number, one should scale with BNB's "E1DCNT" to get the corresponding POT.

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
