# Coding Standards: (Python)
### Naming Conventions:

### Variable Name:
Variable name should in lower case. For multiple word variable the should in **“lower_case_with_underscores”**. 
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
Method name should in lower case. For multiple word variable the should in **“lower_case_with_underscores”**.  <br/>
#### Example: 
def my_function():<br/>
 ….print("Hello from a function")<br/>

### Package and Module Names:
Package or module name should in lower case and short. For multiple word variable the should in **“lower_case_with_underscores”**. <br/>

### Class Name:
 Class names should normally use the **Pascal Casing** convention.<br/>
#### Example:
class MyClass:<br/>
….x = 5

### Exception Names:
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).

### Indentation:
Use 4 spaces per indentation level.
#### Example:
if (this_is_one_thing and <br/>
….that_is_another_thing): <br/>
….do_something() <br/>
