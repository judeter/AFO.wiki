# 3rdparty Library Management
All 3rdpary libraries are maintained as sub-modules in AFO/3rdparty.  

## Boost
The boost 3rdparty library was added following the steps below which are based on, [boost getting started](https://github.com/boostorg/wiki/wiki/Getting-Started%3A-Overview).

***This is from memory, need to test that this was how I did it.***
```
cd 3rdparty # From root AFO directory.
git submodule add https://github.com/judeter/AFO.git
git checkout <tag of the version of interest.>
git submodule foreach git ---init --recursive
````
From powershell, (specifically I used the VS 2019 developer powershell).
```
cd 3rdparty\boost  # From root AFO directory.
./bootstrap.bat
./b2 headers
```
Note running `./bootstrap.bat` and  `./b2 headers` appear to create new files, however git doesent see them as new. Not sure why but these steps are nessisary to put the header files in nessisary location to reffrance them by `boost/<library>.hpp`


## Adding a library
```

```


## Updating 

 