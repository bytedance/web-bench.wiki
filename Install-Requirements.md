
You must have the following installed:

1. [Node.js 22+](https://nodejs.org/en/download)
2. [Python](https://www.python.org/downloads/) (Since some npm packages needs `node-gyp`. See node-gyp's [repo](https://github.com/nodejs/node-gyp) for Python version requirements.)


#### For Mac

Xcode Command Line Tools which will install clang, clang++, and make:
- Install the Xcode Command Line Tools standalone by running `xcode-select --install`

#### For Windows

Install Visual C++ Build Environment: 
- For Visual Studio 2019 or later, use the **Desktop development with C++** workload from [Visual Studio Community](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community).

You can read [node-gyp-on-windows](https://github.com/nodejs/node-gyp/blob/main/README.md#on-windows) for more details

#### For Linux

- make
- A proper C/C++ compiler toolchain, like [GCC](https://gcc.gnu.org/)

#### FAQ

##### distutils not found

Upgrade node-gyp to v10, see [distutils is removed in Python 3.12](https://github.com/nodejs/node-gyp/issues/2869)
