# Prerequisites
 * CMake
 * Microsoft Visual C++ 2008-2013 (latest recommended)

# Instructions

1. Fetch Bullet and BulletSharp
 * git clone **https://github.com/bulletphysics/bullet3**
 * git clone **https://github.com/AndresTraks/BulletSharpPInvoke**

2. Generate Bullet solution files with CMake-gui. Set the build directory to
 * bullet3/msvc/2008 for "Visual Studio 9 2008"
 * bullet3/msvc/2010 for "Visual Studio 10 2010"
 * bullet3/msvc/2012 for "Visual Studio 11 2012"
 * bullet3/msvc/2013 for "Visual Studio 12 2013"
 * bullet3/build for Unix Makefiles

 Change these options:
 * BUILD_BULLET2_DEMOS, BUILD_CPU_DEMOS, BUILD_OPENGL3_DEMOS = unchecked
 * CMAKE_BUILD_TYPE = MinSizeRel
 * CMAKE_CXX_FLAGS (Advanced option, needed on Unix) = -fPIC
 * USE_MSVC_RUNTIME_LIBRARY_DLL = checked

 Double precision is currently not available for P/Invoke.

3. Build Bullet

 a. On Windows, open **bullet3/msvc/20xx/BULLET_PHYSICS.sln** and build the **MinSizeRel** configuration.

 b. On Unix, open a terminal at bullet3/build and run "make".

4. Generate libbulletc solution files with CMake-gui or use the given libbulletc.sln for Visual Studio 2010.

 Change these options in CMake:
 * CMAKE_BUILD_TYPE = MinSizeRel
 * CMAKE_CXX_FLAGS (Advanced option, needed on Unix) = -fPIC
 * To force Bullet3 library path on linux, you may add to CMAKE_CXX_FLAGS: -Wl,-rpath=pathToBullet3Libs

5. Build the libbulletc solution on Windows or run "make" on Unix.

6. Open **BulletSharpPInvoke/BulletSharpPInvoke/BulletSharpPInvoke.sln** and build the solution.


# Instructions for x64

The process is the same, except:
 * for Bullet and libbulletc, select the "Visual Studio xx Win64" generator in CMake.


# Errors

Compiling libbulletc can give the following error:<br>

    error LNK2038: mismatch detected for 'RuntimeLibrary': value 'MT_StaticRelease' doesn't match value 'MD_DynamicRelease' in AssemblyInfo.obj

To fix the error, open the CMake-gui settings for bullet again and make sure that USE_MSVC_RUNTIME_LIBRARY_DLL is checked. Then compile everything again.