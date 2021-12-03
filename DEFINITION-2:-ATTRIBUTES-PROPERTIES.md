Attributes are a key feature of modern C++ that allow the programmer to provide additional information to the compiler in order for it to enforce constraints (conditions), optimize specific pieces of code, or generate specific code. In basic terms, an attribute serves as an annotation or a note to the compiler, providing additional information about the code for optimization and enforcing certain conditions on it. 

![attributes](https://icarus.cs.weber.edu/~dab/cs1410/textbook/9.Classes_And_Objects/images/features.png)
 
```
#include <iostream>

// Not implemented by compilers as of now
// but will be implemented in the future
[[nodiscard]] int f(int i)[[expects:i > 0]]
{
	std::cout << " Always greater than 0!"
			<< " and return val must "
			<< "always be utilized";
}

```

My reference: 
- https://www.geeksforgeeks.org/attributes-in-c/
