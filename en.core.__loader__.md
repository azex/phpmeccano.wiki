**[>>> Contents <<<](en.index)**

## Module \_\_loader\_\_.php ##

### General description ###

The module ```__loader __.php``` is loaded along with the configuration file ```conf.php``` and contains functions intended for easy loading of various libraries (modules) of the core and installed plug-ins.

### Functions ###

**```bool / NULL loadPHP(string $lib, string $plugin = "core")```**

**Description**  
Intended for loading of PHP libraries by specified names of plug-in and it's library.

**Parameters**  
*```lib```* - library name. The sequence of symbols ```../``` is not allowed.  
*```plugin```* - plug-in name. The sequence of symbols ```../``` is not allowed.```.

**Return values**  
```TRUE```, if the library is loaded.  
```NULL```, if received parameters contain sequence of symbols ```../```.  
```FALSE```, if specified library is not found or if it is read-restricted.

** **

**```FALSE / NULL / string loadJS(string $lib, string $plugin = "core")```**

**Description**  
Intended for inserting code of JavaScript libraries into the body ofHTML documents by specified names of plug-in and it's library.

**Parameters**  
*```lib```* - library name. The sequence of symbols ```../``` is not allowed.  
*```plugin```* - plug-in name. The sequence of symbols ```../``` is not allowed.```.

**Return values**  
In case of success, code of the library as a string.  
```NULL```, if received parameters contain sequence of symbols ```../```.  
```FALSE```, if specified library is not found or if it is read-restricted.

** **

**```FALSE / NULL / string loadCSS(string $lib, string $plugin = "core")```**

**Description**  
Intended for inserting code of CSS libraries into the body ofHTML documents by specified names of plug-in and it's library.

**Parameters**  
*```lib```* - library name. The sequence of symbols ```../``` is not allowed.  
*```plugin```* - plug-in name. The sequence of symbols ```../``` is not allowed.```.

**Return values**  
In case of success, code of the library as a string.  
```NULL```, if received parameters contain sequence of symbols ```../```.  
```FALSE```, if specified library is not found or if it is read-restricted.
