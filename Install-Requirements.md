
You must have the following installed:

1. [Node.js 22+](https://nodejs.org/en/download)
2. [Python](https://www.python.org/downloads/) (Since some npm packages needs `node-gyp`. See node-gyp's [repo](https://github.com/nodejs/node-gyp) for Python version requirements.)


### For Mac

Xcode Command Line Tools which will install clang, clang++, and make:
- Install the Xcode Command Line Tools standalone by running `xcode-select --install`

### For Windows

[WSL](https://learn.microsoft.com/en-us/windows/wsl/install) (Windows Subsystem For Linux) is recommended for evaluation and development:

Install WSL by:
```
wsl --install
```

When WSL installed, enter WSL and install C++ build tools by:

```
sudo apt install build-essential
```

### For Linux

- make
- A proper C/C++ compiler toolchain, like [GCC](https://gcc.gnu.org/)

If you are using ubuntu/debian, install build-essentials which contains c++ build tools/libs.


### FAQ

#### distutils not found

Upgrade node-gyp to v10, see [distutils is removed in Python 3.12](https://github.com/nodejs/node-gyp/issues/2869)
