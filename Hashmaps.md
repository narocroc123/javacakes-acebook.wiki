

* Similar to ArrayLists, in order to use HashMaps, we need to import HashMap class from java.util -package.
* Also similar to ArrayLists, when creating a HashMap, we should declare the data types of keys and values, if known. Using 'Object' as a key or a value will allow the HashMap accept multiple types of information. 
* e.g:

`Map<String, Integer> stringKeyIntegerValue = new HashMap<String, Integer>();`
`Map<Integer, Boolean> integerKeyBooleanValue = new HashMap<Integer, Boolean>();`
`Map<String, Object> stringKeyFlexibleValue = new HashMap<String, Object>();`

* New HashMap is created with the 'new' constructor
* Map is the parent class of HashMap. Therefore by declaring HashMap as the broader Map class but defining it as the more specific HashMap allows more flexibility later in case we need to transform the hashMap. 
* Content to HashMap is added with the `.put(key, value)` -method with the key and value included as arguments. First argument is the key and the second argument is the value
* `.get(key)` -method is used to access the value corresponding to the key passed as an argument
* There are lots of built in methods for HashMaps, including .keySet() (returns all keys), .values() (retuns all values), .containsKey("fish") (checks whether key exists), same for a value, for loop...
