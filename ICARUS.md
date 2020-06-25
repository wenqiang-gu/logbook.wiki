### How to plot the field response given a MIP track parallel to wire planes and is perpendicular to the collection wire?
```
wirecell-sigproc plot-garfield-track-response --ymax 25 --ymin -25 -e 15000 -t 0.4 -g -17.8075 -s 1.3 --adc-voltage 3.3 --elec-type=warm -a 1 -n -1 -p 20 icarus_fnal_commissioning.tar.gz plot_icarus_garfield_repsonse.png
```
### How to carry out a WireCell simulation in ICARUS?

* gen stage

lar -n1 -c prodsingle_common_icarus.fcl -o gen.root # single particle (default: muon)

lar -n1 -c prodcorsika_standard_icarus.fcl -o gen.root # corsika cosmics ray

lar -n1 -c simulation_genie_icarus_bnb.fcl -o gen.root # genie BNB neutrino

* geant4 stage

lar -n1 -c cosmics_g4_icarus_volCryostat.fcl gen.root -o g4.root

* detector sim stage

lar -n1 -c wcls-multitpc-sim-drift-simchannel.fcl g4.root -o wcsim.root

* signal processing stage

lar -n1 -c wcls-decode-to-sig.fcl wcsim.root -o decon.root



