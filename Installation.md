[[Back to home|Home]]

Wigwag is a header-only library, so you just have to download it via git or as an archive, put it inside your project directory, and set the include path.

# Requirements
* C++11-compatible compiler

# Installation
## If you use git
```
cd $PROJECT_DIR
git submodule add https://github.com/koplyarov/wigwag.git ./thirdparty/wigwag
git submodule update
```

## If you use Subversion
**TODO: test this!!!**
```
cd $PROJECT_DIR
svn propset svn:externals 'thirdparty/wigwag https://github.com/koplyarov/wigwag/trunk' .
svn commit
svn up
```

## None of the above
**TODO: unzip**
```
cd $PROJECT_DIR
wget https://github.com/koplyarov/wigwag/archive/master.zip
```