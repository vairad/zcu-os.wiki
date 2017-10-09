All rules: [External www](http://www.stroustrup.com/JSF-AV-rules.pdf)

# Common style guide:
```c
class Example_class_name
{
 public:
 uint16 example_function_name (void);
 private:
 uint16 example_variable_name;
 }; 
```
```c
const int64 fs_frame_rate = 64L; // Upper case letter for literal
```    
Recursion prevention
```c
#ifndef Header_filename
#define Header_filename
 // Header declarations…
#endif
``` 
include clause
```c
#include <foo.h> // Good
#include <dir1/dir2/foo.h> // Good: relative path used
#include “foo.h” // Bad: “filename.h” form used 
```

Hiding variables from outer scope
```c
int32 sum = 0;
{
 int32 sum = 0; // Bad: hides sum in outer scope.
 …
 sum = f (x);
} 
```