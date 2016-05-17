[[Back to home|Home]]

# Table of contents
* [Brief](#brief)
* [Requirements](#requirements)
* [Downloading](#downloading)
  * [If you use git](#if-you-use-git)
  * [If you use mercurial](#if-you-use-mercurial)
  * [If you use subversion](#if-you-use-subversion)
  * [None of the above](#none-of-the-above)
* [Setting the include path](#setting-the-include-path)

# Brief
Wigwag is a header-only library, so you just have to download it via git or as an archive, put it inside your project directory, and set the include path.

# Requirements
C++11-compatible-enough compiler should be ok.

Here are the minimal compiler versions that have been tested for being able to build wigwag:
* GCC 4.8
* Clang 3.5
* Visual C++ 2013

# Downloading
## If you use git
Add https://github.com/koplyarov/wigwag.git as a submodule
```
cd $PROJECT_DIR
git submodule add https://github.com/koplyarov/wigwag.git ./thirdparty/wigwag
git submodule update
```

## If you use mercurial
Add https://github.com/koplyarov/wigwag.git as a subrepository
```
cd $PROJECT_DIR
echo "thirdparty/wigwag = [git]https://github.com/koplyarov/wigwag.git" >> .hgsub
hg add .hgsub
git clone https://github.com/koplyarov/wigwag.git thirdparty/wigwag
```

## If you use subversion
Add https://github.com/koplyarov/wigwag/trunk to the svn:externals property
```
cd $PROJECT_DIR
svn propget svn:externals . | head -c -1 > svn:externals.prop
echo "thirdparty/wigwag https://github.com/koplyarov/wigwag/trunk" >> svn:externals.prop
svn propset svn:externals -F svn:externals.prop .
rm svn:externals.prop
svn commit
svn up
```

## None of the above
Download and unzip https://github.com/koplyarov/wigwag/archive/master.zip
```
cd $PROJECT_DIR
wget https://github.com/koplyarov/wigwag/archive/master.zip
unzip -d thirdparty master.zip
mv thirdparty/wigwag-master thirdparty/wigwag
rm master.zip
```

# Setting the include path
You should add the [wigwag/include](https://github.com/koplyarov/wigwag/tree/master/include/wigwag) directory to your project include paths. This is how it looks like in CMake:
```
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/thirdparty/wigwag/include)
```