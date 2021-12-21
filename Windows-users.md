As our programs were written on Unix platforms, Windows users might need some additional steps to get things working.

This wiki guides you on how to install required dependencies on WSL.

## Install WSL

Please first follow the guide on how to install [WSL](https://docs.microsoft.com/en-us/windows/wsl/install). 

## Install required dependencies

First of all:

```
sudo apt update
```

then:

```
sudo apt install openjdk-17-jdk
sudo apt install wget
sudo apt install unzip
```

Normally, everything should work in your WSL now!

## Nasty end of lines

Depending on your configuration, you might get into trouble with end of lines.
In that case, we suggest you to read the [Git documentation on the topic](https://docs.github.com/en/get-started/getting-started-with-git/configuring-git-to-handle-line-endings).