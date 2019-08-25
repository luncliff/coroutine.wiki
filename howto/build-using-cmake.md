
# How To Build: CMake Project

## Known Configurations

Did you saw the status badges in the [ReadMe](https://github.com/luncliff/coroutine#coroutine)?  
This library relies on various CI services. I'm testing the build with the multiple config files.

Just follow those files and compare with the build log.
It won't be that hard :)

You can create an issue (of course PR will be wellcomed!) if you can't try one of them. 
Also, if you think some complex configuration must be tested (for your development!), let me know with the issue!

### Ubuntu Linux

I'm testing with Ubuntu distribution because it's the CI services above uses them. 
I think build test with Docker might be possible. The option is reserved for really complex conditions.

#### Installing [libc++](https://github.com/llvm-mirror/libcxx)

By default the environment **won't** have libc++. We need it to use `<experimental/coroutine>`.
This library has a custom implementation so it can deal with the problem, but it is obvious that installing libc++ is more helpful and practical.

Review [this script file](https://github.com/luncliff/coroutine/blob/master/scripts/install-libc%2B%2B8.sh) and run the installation with `sudo`.

```sh
# suppose you are in coroutine/
sudo bash ./scripts/install-libc++8.sh;
```

#### Android
* Travis CI

### Mac OS

#### iPhone OS

### Windows

* Azure Pipelines
* AppVeyor

You can try with the Visual Studio. But it's a Cross-Platform Make! How can I ignore the charming OS?  
Well, the configuration for the Windows OS is a bit special. It supports Clang-cl build.

#### Visual Studio

Just set the Generator as Visual Studio.

```ps1
git clone https://github.com/luncliff/coroutine
Push-Location coroutine;
    cmake .. -G "Visual Studio 15 2017 Win64" -DUSE_PORTABLE_HEADER="true"
Pop-Location;
```

#### [LLVM Clang-cl](https://chocolatey.org/packages/llvm)

Currently, I recommend [static build for clang-cl](https://ci.appveyor.com/project/luncliff/coroutine/builds/25099366).
But the DLL build is also available for current master branch.

To do so, please reference [the AppVeyor build steps](https://github.com/luncliff/coroutine/blob/master/appveyor.yml).

##### Install Chocolatey & Required Packages

Chocolatey can be installed easily. [Follow guide of the official page](https://chocolatey.org).
We need 2 packages.

```ps1
choco install -y ninja;
choco install -y llvm;
```

After the installation, don't forget to check the version

```console
$ ninja --version
...
$ choco info    llvm
```

**The clang-cl will invoke the clang appropriately**. So if clang-cl works well, then all setup is done correctly.

```console
$ clang-cl --version
...
```
