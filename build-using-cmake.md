
# How To Build: CMake Project

## Known Configurations

Did you saw the status badges in the [ReadMe](https://github.com/luncliff/coroutine#coroutine)?  
This library relies on various CI services. I'm testing the build with the following configurations.

You can create an issue (of course PR will be wellcomed!) if you can't try one of them. 
Also, if you think some complex configuration must be tested (for your development!), let me know with the issue!

## Linux

* Azure Pipelines
* Travis CI

I'm testing with Ubuntu distribution because it's the CI services above uses them. 
I think build test with Docker might be possible. The option is reserved for really complex conditions.

### Ubuntu
* Travis CI

#### Installing [libc++](https://github.com/llvm-mirror/libcxx)

By default the environment **won't** have libc++. We need it to use `<experimental/coroutine>`.
This library has a custom implementation so it can deal with the problem, but it is obvious that installing libc++ is more helpful and practical.

Review [this script file](https://github.com/luncliff/coroutine/blob/master/scripts/install-libc%2B%2B8.sh) and run the installation with `sudo`.

```sh
# suppose you are in coroutine/
sudo bash ./scripts/install-libc++8.sh;
```


> ToDo: can we install the latest with apt?


### Android
* Travis CI

## Mac OS

* Azure Pipelines
* Travis CI

### iPhone OS
* Travis CI

## Windows

* Azure Pipelines
* AppVeyor

You can try with the Visual Studio. But it's a Cross-Platform Make! How can I ignore the charming OS?  
Well, the configuration for the Windows OS is a bit special. It supports Clang-cl build.

### Visual Studio

Just set the Generator as Visual Studio.

```sh
```


### [LLVM Clang-cl](https://chocolatey.org/packages/llvm)

The build support only static build for now.
The known issue for this config is that clang's symbol generation doesn't fit for Windows DLL linkage.

> ToDo: Detail for the failure for the Windows DLL + Clang-cl
> ![image](./images/51475141_1590016804475956_9174564754352504832_n.jpg)

Currently, the repo uses static build for Clang-cl. [Build log (AppVeyor)](https://ci.appveyor.com/project/luncliff/coroutine/builds/25099366).

#### Install Chocolatey & Packages

Chocolatey can be installed easily. [Follow the official page](https://chocolatey.org)!

Did you finished installation? We need 2 packages. 
[The first one is LLVM, and the other is Ninja](https://github.com/luncliff/coroutine/blob/master/appveyor.yml#L68).

```ps1
choco install -y ninja;
choco install -y llvm;
```

After the installation, don't forget to check the version

```console
$ ninja --version
...
```

```console
$ choco info    llvm
...
```

Notice that **the build tool will invoke clang through clang-cl**.

```console
$ clang-cl --version
...
```

#### Invoke `vcvarsall.bat`

#### Specify 

I prefer setting `$env:CXX` via console in this case.
For Powershell, you can set the variable using the following command.

```ps1
$env:CXX = "clang-cl"
```

[As you can see in this file](https://github.com/luncliff/coroutine/blob/master/appveyor.yml#L76), for Cmdlet, it's a bit different.

```cmd
set CXX=clang-cl
```

However, if you hate using environment variable, you can set `CMAKE_C_COMPILER` and `CMAKE_CXX_COMPILER` in CMake configuration.

```cmd
cmake -G "Ninja" -DCMAKE_CXX_COMPILER=clang-cl -DCMAKE_C_COMPILER=clang-cl
```
