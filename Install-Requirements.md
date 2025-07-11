
You must have the following installed:

1. [Node.js 22+](https://nodejs.org/en/download)
2. [Python](https://www.python.org/downloads/) (Since some npm packages needs `node-gyp`. See node-gyp's [repo](https://github.com/nodejs/node-gyp) for Python version requirements.)


### For Mac

Xcode Command Line Tools which will install clang, clang++, and make:
- Install the Xcode Command Line Tools standalone by running `xcode-select --install`

### For Windows

[WSL](https://learn.microsoft.com/en-us/windows/wsl/install) (Windows Subsystem For Linux) is highly recommended for evaluation, since LLM will generate bash shell scripts in some projects (webpack, parcel, vite etc.)

```
wsl --install
```

Or Install Visual C++ Build Environment: 
- Install [Visual Studio Community 2022](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community), using the workload **"Desktop development with C++"** with its default selections. Select (or use Visual Studio Installer > Modify) to add Optional component **Windows 10 SDK**
- You can read [node-gyp-on-windows](https://github.com/nodejs/node-gyp/blob/main/README.md#on-windows) for more details

### For Linux

- make
- A proper C/C++ compiler toolchain, like [GCC](https://gcc.gnu.org/)

If you are using ubuntu/debian, install build-essentials which contains c++ build tools/libs.
```
sudo apt install build-essential
```

### FAQ

#### distutils not found

Upgrade node-gyp to v10, see [distutils is removed in Python 3.12](https://github.com/nodejs/node-gyp/issues/2869)
