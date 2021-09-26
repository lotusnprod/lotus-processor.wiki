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

# Parallelization issues

## Windows

Sorry, we suggest using a Linux machine instead.

## Linux / Mac OS

Try adding the following to your .bash/zshrc file:

```
export OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES

export DISABLE_SPRING=true
```