
# How To Build: Visual Studio

## Before Build ...
### Check the Windows SDK and Visual Studio

Tool/Compiler/Platform are listed in [the 1.4.2 release note's 'Support' section](https://github.com/luncliff/coroutine/releases/tag/1.4.2).

* Visual Studio 2017, 2019
    * `msvc`: vc141, vc142
* CMake (3.14 or later)
    * `clang-cl`: 7.0.1, 8.0
* Windows SDK 
    * 10.0.17134
    * 10.0.14393

The list will be updated for every release. And the maintenance of those configs are top priority because it is the baseline for the purpose of this repo.  
You know, if you can't build & run this repo, how can people try the feature?
[**Never** hesitate to create a new issue for your configuration](https://github.com/luncliff/coroutine/issues).

## Follow the steps!
### Clone the repo and submodules

Nothing special. `git clone` + `git submodule` will do the work!

```
PS D:\> git clone https://github.com/luncliff/coroutine
PS D:\> cd .\coroutine\
PS D:\coroutine> git submodule update --init --recursive
Submodule 'external/guideline' (https://github.com/Microsoft/GSL) registered for path 'external/guideline'
Submodule 'external/ios-cmake' (https://github.com/leetal/ios-cmake) registered for path 'external/ios-cmake'
Cloning into 'D:/coroutine/external/guideline'...
Cloning into 'D:/coroutine/external/ios-cmake'...
Submodule path 'external/guideline': checked out 'b74b286d5e333561b0f1ef1abd18de2606624455'
Submodule path 'external/ios-cmake': checked out 'a177e3cafe05f0571218f3eeb39067aae7e5255a'
```

### Open the Visual Studio

Assuming you are using PowerShell.
If not, just double-click the `coroutine.sln`.

```
PS D:\coroutine> Invoke-Item .\coroutine.sln
```

The solution file includes 1 DLL project and the others are [Visual Studio Native Test](https://docs.microsoft.com/en-us/visualstudio/test/writing-unit-tests-for-c-cpp?view=vs-2019) projects.

![first look](../images/build-visualstudio-1.png)

And don't forget that this project is **only for x64**. The x86 arch is supported by MSVC, but it's not in the maintenance plan for now. 


![x64 only](../images/build-visualstudio-1-platform.png)

### Review the [modules/windows.vcxproj](https://github.com/luncliff/coroutine/blob/master/modules/windows.vcxproj)

Mostly you have to change Windows SDK Version that you are going to use.  
As far as I know, you don't need to touch the other settings.
However, try the combinations and bother the VC++ team :D (not me!)

![DLL project properties](./images/build-visualstudio-2-properties.png)


### Try The Build/Test!

Press `Ctrl + Shift + B` to start the solution build.
Afther the first build is done, open the 'Test Explorer' and run the tests.
If the test runs well, it's done!

The network test might fail because of permission or firewall issue. Or you can't sure about the reason, please, create an issue. The library still needs more tests.

![](../images/build-visualstudio-3-green.png)


If all tests fail immediately, it must be the issue of the test execution.  
Check the 'Test > Test Settings > Default Processor Architecture'. Select the `x64`.

![](../images/build-visualstudio-3-testarch.png)

