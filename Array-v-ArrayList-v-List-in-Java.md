* An ArrayList can fluctuate in size as things are added or removed. A single ArrayList is also capable of holding variety of different types of objects.

* An Array is stricter. Their length/size may not fluctuate. All items within it must be of the same type (such as String, or Integer).
* List is the parent class of ArrayList. ArrayList is a specific type of List. 


### ArrayList
* in order to create/use ArrayList we need to import the ArrayList and List packages from java.util
* in order to include multiple types of data in the ArrayList, the ArrayList must be declared as a generic one like this: 'ArrayList<Object> variableName = new ArrayList<Object>();'
* it can also be declared with the List parent class in order to maximise flexibility like this: 'List<Object> variableName = new ArrayList<Object>();' ==== this allows to change the type of the List from ArrayList to another type of List easily. 
* content is added with '.add(contentToBeAdded)' -method  with the content to be added included as a argument
* indexes start from 0 like with Arrays
* elements are accessed with '.get(0)' -method, with the index of the item to be accessed included as an argument

see also: https://www.geeksforgeeks.org/array-vs-arraylist-in-java/