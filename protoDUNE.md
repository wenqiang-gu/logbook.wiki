### How to generate a line charge with larwirecell::BlipMaker module?
First, update `pdsp/wcls-sim-drift-simchannel.jsonnet` to read the correct label for SimEnergyDeposit.
```
depos: wcls.input.depos(name='', art_tag='plopper:bogus'),
```