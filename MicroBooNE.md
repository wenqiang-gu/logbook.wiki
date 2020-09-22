### How to compile and install wire-cell-prototype on gpvm?
```
$ cd /uboone/app/users/<user name>
$ git clone https://github.com/BNLIF/wire-cell.git wire-cell-prototype
$ cd wire-cell-prototype

# master version
$ ./switch-git-urls
$ git submodule init
$ git submodule update
$ git submodule foreach git checkout master
or $ git submodule foreach git pull
# tagged version
$ git clone https://github.com/BNLIF/wire-cell.git v00_14_05
$ git tag -l
$ git checkout -b v00_14_05 v00_14_05
$ git log  | less # check the commit
$ git submodule init
$ git submodule update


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
### How to run reco 1.5 based on the reco 2 file?
Motivation: People may want to re-run the imaging application.
checkout the example in microboone/reco1.5

`reco1_WCPport_slimmed_overlay.xml` is the project xml

`endscript_OverlayWCP_omnibus.sh` does the real production work

`run_celltreeub_overlay_port_prod.fcl` is different from the default one. 
We want to drop the `PortRedux` after this fhicl, e.g., 
```
source.inputCommands: [ "keep *_*_*_*", "drop *_*_*_PortRedux" ]
```

`run_slimmed_port_overlay.fcl` is previously generated automatically in `reco1_WCPport_slimmed_overlay.xml`
The reason we want to keep copy here is that we want to change the process name. Although `PortRedux` has been
dropped in the previous stage, the name process name is not allowed.

### How to run reco 2 with private reco 1.5?
The difference between a private reco 1.5 and the official reco 1.5 is that the latter has a definition name in samweb and 
one can set the `celltree_dataset` through the xml.

If one wants to run his/her own celltree (reco 1.5), this section provides a solution. That is to provide a celltree filelist which shares the same order of parent files in the other reco1.5 artROOT filelist.

See examples in `microboone/reco2`

### How to convert nue*root file to a BEE link?
```
python dump_json_parallel.py nue*root simple charge deblob vtx mc
```