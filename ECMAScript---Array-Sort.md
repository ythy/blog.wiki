# Syntax
> arr.sort()  
> arr.sort(compareFunction)  
## Parameters
_compareFunction_   (Optional)  
Specifies a function that defines the sort order. If omitted, the array is sorted according to each character's Unicode code point value, according to the string conversion of each element.
## Return value
The sorted array. Note that the array is sorted, and no copy is made.
# Description
If _compareFunction_ is not supplied, elements are sorted by converting them to strings and comparing strings in Unicode code point order. For example, "Banana" comes before "cherry". In a numeric sort, 9 comes before 80, but because numbers are converted to strings, "80" comes before "9" in Unicode order.  
  
If _compareFunction_ is supplied, the array elements are sorted according to the return value of the compare function. If a and b are two elements being compared, then:  

* If compareFunction(a, b) is less than 0, sort a to an index lower than b, i.e. a comes first.
* If compareFunction(a, b) returns 0, leave a and b unchanged with respect to each other, but sorted with respect to all different elements. Note: the ECMAscript standard does not guarantee this behaviour, and thus not all browsers (e.g. Mozilla versions dating back to at least 2003) respect this.
* If compareFunction(a, b) is greater than 0, sort b to a lower index than a.
* compareFunction(a, b) must always return the same value when given a specific pair of elements a and b as its two arguments. If inconsistent results are returned then the sort order is undefined.

 
# Conclusion  
return a - b 升序；  return b - a 降序