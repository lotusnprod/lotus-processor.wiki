# Requirements

Before getting started, you need:

- R
- Python
- Java >= 15
- Git (this should not really be a problem if you are reading this...)
- Conda

# Programs use

## Repository preparation

```
git clone git@github.com:lotusnprod/lotus-processor.git <directory>
cd <directory>
```

### Having the data in a different place

If you want to have the data in a different place (for example for running a test), you can set the environment variable **DATA_PATH**.

### Docker container

:warning: Only working on Linux for now
If you want to, first install docker on your machine, make sure it is on your path and then:

```
make docker-build
make docker-bash
```

This will bring you to a container that will already have all the dependencies installed so you can run your commands in it.

## Programs dependency graph

![dependency graph](https://github.com/lotusnprod/lotus-processor/blob/main/res/flowchart.svg)
