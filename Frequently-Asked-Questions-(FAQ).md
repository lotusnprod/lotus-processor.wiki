# Rcrossref update

As described in https://github.com/ropensci/rcrossref/issues/218, rcrossref now forces using the polite pool of crossref API. Therefore, you need to follow the procedure to get results. Moreover, you must install the dev version as described since those changes are not taken into account in the CRAN (or Conda) version. The program will work but return empty results.

```
conda run -n lotus_env Rscript -e 'remotes::install_github("ropensci/rcrossref")'
```

# ClassyfireR not available on CRAN anymore

If you went deep into the details of our scripts, you might have seen we used classsyfireR to obtain Classyfire classification. It is no longer available from CRAN but can be installed from the GitHub repo archive or CRAN archive. It is an *optional* part of the pipeline.

# Flowchart

Your flowchart looks very nice! How did you draw it?

```
yarn global add @mermaid-js/mermaid-cli

mmdc -i docs/flowchart.mmd -o img/flowchart.svg
```

See [https://github.com/mermaid-js/mermaid-cli](https://github.com/mermaid-js/mermaid-cli) for more info

# Molconvert issue

At the moment, we use molconvert (commercial) for the structure to chemical name conversion.
Since we cannot disseminate it, you won't be able to proceed to the translation except if you modify the following variables in src/paths.R accordingly:

```
works_locally_only <- TRUE // FALSE
molconvertPath <- adapt_path_to // "~/../../Applications/MarvinSuite/bin/molconvert"
```

# PMID translation 

If you want to be able to use the [PMID translation](https://github.com/lotusnprod/lotus-processor/blob/main/src/2_curating/2_editing/reference/1_translating/pubmed.R) with fewer limitations and it to work faster, you have to set an API key as described in the following [vignette](https://cran.r-project.org/web/packages/rentrez/vignettes/rentrez_tutorial.html).

# Parallelization issues

## Windows

Sorry, we suggest using a UNIX machine instead. (For example *via* WSL)

## Linux / Mac OS

Try adding the following to your .bash/zshrc file:

```
export OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES

export DISABLE_SPRING=true
```