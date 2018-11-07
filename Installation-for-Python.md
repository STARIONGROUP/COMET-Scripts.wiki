# Introduction
The following references the steps to take to install the CDP4-Scripts library for python. The library being a .NET library, it is required to installed pythonnet to run it.

Pythonnet has a few dependencies and that needs to be installed beforehand so that it can be used in the python environment. 

# Installation in a GNU/Linux environment
### 1) Mono
Mono is a .NET framework for Unix/Linux system and is required to run .NET based libraries. The installation steps are provided for different distributions on the project page [https://www.mono-project.com/download/stable/#download-lin](https://www.mono-project.com/download/stable/#download-lin).

### 2) Clang
`
sudo apt-get install clang
`

### 3) glib
`
sudo apt-get install libglib2.0-dev
`

### 4) Pythonnet
git and pip are required as well to install pythonnet.

`
pip install git+https://github.com/pythonnet/pythonnet
`

# Installation in a MacOS environment

The library has not been tested on a MacOS environment yet but it should be supported nonetheless by installing the same dependencies but for MacOS.

# Installation in a Windows10 environment



pythonnet can be installed directly from [https://pypi.org/project/pythonnet/#files](https://pypi.org/project/pythonnet/#files)

# Installation CDP4-Scripts
Installation the library is only about unzipping the *.dll files to the directory of your choice.






