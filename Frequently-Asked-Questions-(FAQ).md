# Frequently Asked Questions (FAQ)

## Parallelization issues

### Windows

Sorry, we suggest using a Linux machine instead.

### Linux / Mac OS

Try adding the following to your .bash/zshrc file:

```
export OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES

export DISABLE_SPRING=true
```