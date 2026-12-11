# Executor maps for the CI models

Maps here are for the models the CI actually compiles, taken from the same HuggingFace
artifacts the tests download. They exist so the CI can run the multiple-dispatch path on a
model whose executor assignment is known: pattern partitioning splits the ops that stayed on
the NSS path, and without that assignment every leftover linalg/tensor op falls back to CSS
(or to nothing, with `--torq-disable-host --torq-disable-css`), which the large models cannot
survive.

The maps in `../onnx/` are for the ONNX Model Zoo and are older than the current importer;
they are kept as they are. This folder is the one the tests should use.

## Generating one

Discovery runs **without** the partition flag, and the same model artifact the test uses:

```bash
torq-gen-config discover --model <model.onnx> --skip-mode --skip-executors=css \
  --output-dir /tmp/<model>-gc
cp /tmp/<model>-gc/torq_gen_config_<model>_compiler.json ci/
```

Then check that the map actually covers the model:

```bash
torq-compile <model.mlir> -o /tmp/m.vmfb --torq-hw=SL2610 \
  --torq-executor-map=ci/torq_gen_config_<model>_compiler.json \
  --torq-pattern-partition=boundary
```

A map that matches nothing compiles as if it were absent, so also compare the number of
assignments against the ops in the module, and treat an entry that matched no op as an error
of the map, not of the model.

## Recording provenance

Each map is keyed by source location (`"line:col"`) in the imported MLIR, so it is bound to
the model file **and** the importer version. Add a sibling `<model>.source.txt` with:

- the model repository and revision the test downloads;
- the importer (`python -m iree.compiler.tools.import_onnx`) version or commit;
- the date the map was generated.

Regenerate the map when either changes; do not edit it by hand.
