# Coding Standards: (Python)
### Indentation:
Use 4 spaces per indentation level.
#### Example:
if (this_is_one_thing and <br/>
….that_is_another_thing): <br/>
….do_something() <br/>

Continuation lines should align wrapped elements vertically using Python’s implicit line joining inside parentheses, brackets and braces.
#### Example:
Aligned with opening delimiter.<br/>
foo = long_function_name(var_one, var_two,<br/>
………………………………………..var_three, var_four)<br/>

Maximum Line Length<br/>
Limit all lines to a maximum of 79 characters.<br/>

Should a line break before or after a binary operator?<br/>
Line break should be before a binary operator.<br/>
#### Example:
income = (gross_wages <br/>
…………….+ taxable_interest <br/>
…………….+ (dividends - qualified_dividends) <br/>


### Imports:
Imports should usually be on separate lines. Imports are always put at the top of the file, just after any module comments and docstrings, and before module globals and constants.
#### Example:
import os<br/>
import sys<br/>
It’s okay to say this though:<br/>
from subprocess import Popen, PIPE<br/>

### Imports should be grouped in the following order:
standard library imports<br/>
related third party imports<br/>
local application/library specific imports<br/>

You should put a blank line between each group of imports.<br/>
#### Example:
import mypkg.sibling<br/>
from mypkg import sibling<br/>
from mypkg.sibling import example<br/>

### Naming Conventions:
### Variable Name:
Variable name should in lower case. For multiple word variable the should in “lower_case_with_underscores”. 
##### Example: 
price_of_tea_in_china<br/>
my_name<br/>
for Boolean type variable start with “is/has/have”. (if it’s not necessary then you can use general naming convention).<br/>
Examples
is_student = True

### Constants Name:
Constants are usually defined on a module level and written in all capital letters with underscores separating words. <br/>
#### Examples
MAX_OVERFLOW <br/>
TOTAL <br/>

### Method Name:
Method name should in lower case. For multiple word variable the should in “lower_case_with_underscores”.  <br/>
#### Example: 
def my_function():<br/>
 ….print("Hello from a function")<br/>

### Package and Module Names:
Package or module name should in lower case and short. For multiple word variable the should in “lower_case_with_underscores”. <br/>

### Class Name:
 Class names should normally use the CapWords (Pascal Casing ) convention.<br/>
#### Example:
class MyClass:<br/>
….x = 5
### Exception Names:
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).
