
# How To Import: Visual Studio

## Follow the steps!

### Check the VC++ SDK and Visual Studio

The [coroutine.sln](https://github.com/luncliff/coroutine/blob/master/coroutine.sln) file might be accessing with the wrong version. Or the different version of the Visual Studio can bother you.  
[Try the build first](./build-using-visualstudio.md). If the step fails, [please create a new issue](https://github.com/luncliff/coroutine/issues)!

I tested with the following configurations

* Visual Studio 2017 (v141, 15.12, 15.13)
    * 10.0.14393: [AppVeyor](https://www.appveyor.com/docs/windows-images-software/#windows-sdks)
    * ...
* Visual Studio 2019 (v142, ...)
    * ...

### Add Reference to the vcxproj

#### About the [modules/windows.vcxproj](https://github.com/luncliff/coroutine/blob/master/modules/windows.vcxproj)

> a screen shot here?

### Try this example

> example code + screen shot  
> For ease of use, add a compiler explorer link for the code

## Questions & Trouble Shooting

if the add reference doesn't work, what should user try?

### I want to build with the Clang-cl

Wow, really? You must install the LLVM packages first. Make sure you've installed [the LLVM chocolatey package](https://chocolatey.org/packages/llvm). And follow [this document(missing)]().

### Another Trouble ...

> TBA ...