### How to generate a line charge with larwirecell::BlipMaker module?
First, update `pdsp/wcls-sim-drift-simchannel.jsonnet` to read the correct label for SimEnergyDeposit.
```
depos: wcls.input.depos(name='', art_tag='plopper:bogus'),
```

### How to match the recob::Hit with the true info?

MCBacktracker::HitToTrackIDEs()

See example in protoduneana/sigprocana_module.cc