# The Optcarrot Playbook

This is a playbook for using the optcarrot Ruby benchmark for research.

Nobody is pretending that optcarrot is a realistic Ruby workload. Use it thoughtfully.

Benoit Daloze's `bench` branch simplifies output to print a running FPS.

```
% ruby -v -r ./tools/shim bin/optcarrot --benchmark -f 100000 examples/Lan_Master.nes
```

This is easy to use with something like the GraalVM Thermometer.

```
% --thermometer --thermometer.IterationPoint=lib/optcarrot/nes.rb:42
```

Chris Seaton's `bips` branch can be used as a benchmark-is benchmark.

```
% ruby -v bin/optcarrot-bips
```

You don’t need the shim for TruffleRuby, but it’s harmless to add it.