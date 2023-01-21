# Map Structures
A **map** is a generalized array that consists of key-value-pairs. While the keys in an ordinary array are always the consecutive integers 0,1,...,n−1, where n is the size of the array, the keys in a map can be of any data type and they do not have to be consecutive values.

The following code creates a map where the keys are strings and the values are integers:
```cpp
       map<string,int> m;
       m["monkey"] = 4;
       m["banana"] = 3;
       m["harpsichord"] = 9;
       cout << m["banana"] << "\n"; // 3
```
If the value of a key is requested but the map does not contain it, the key is automatically added to the map with a default value. For example, in the following code, the key ”iecse” with value 0 is added to the map.
```cpp
      map<string,int> m;
      cout << m["iecse"] << "\n"; // 0
```
