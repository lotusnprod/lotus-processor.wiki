Any user wanting to add referenced structure-organism pairs to Wikidata can do it. We also provide ways to upload data in batches and those are detailed in https://github.com/lotusnprod/lotus-wikidata-interact.

Before doing so, we **strongly suggest** you run your data through our processing pipeline in order to format it correctly. An example file showing the minimal input you need to have is given in [data/example/manual_example.tsv](https://github.com/lotusnprod/lotus-processor/blob/main/data/example/manual_example.tsv).

Once you have the referenced pairs collected in the same format, you can then:

```
conda env create --file environment.yml
conda activate lotus_env
```

Then, briefly format your data:
```
cd src
Rscript 1_gathering/db/manual/standardizing.R <path_to_your_file>
# Rscript 1_gathering/db/manual/standardizing.R ../data/example/manual_example.tsv 
```

Finally, you can process it in order to improve the quality of your data and add additional metadata required within Wikidata.
```
# cd .. (if you continue directly from the previous step)
make MODE=manual manual-entry
```

You'll then find your Wikidata-ready file in `data/interim/tables_manual/4_analyzed/validated_referenced_structure_organism_pairs.tsv.gz`. This is the file you will then use as input for the [Wikidata import step](https://github.com/lotusnprod/lotus-wikidata-interact/blob/main/uploadLotus/README.md).

:warning:
**Data quality is of utmost importance**. You are the only one responsible for the initial data quality. If your original referenced pairs are wrong, you will end up with wrong results.