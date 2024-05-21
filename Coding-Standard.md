# Coding Standards  

## Naming Conventions  

### Variable Name:  
* Variable names should be in lower case. For multiple word variables they should be in “lower_case_with_underscores”.  


**Example:**  
company_names  
my_companies  
for Boolean type variables start with “is/has/have”. (if it’s not necessary then you can use a general naming convention).  
Examples is_available = True  


### Constants Name:  
Constants are usually defined on a module level and written in all capital letters with underscores separating words.  


**Examples**  
MAX_SIZE  
SUM  


**Method Name:**  
Method name should be in lower case. For multiple words they should be in “lower_case_with_underscores”.  


**Example:**  
function my_message() {  
  echo "Hello world!";  
}  


### Package and Module Names:
Package or module name should be in lower case and short. For multiple words they should be in “lower_case_with_underscores”.  


### Class Name:  
Class names should normally use the Pascal Casing convention.  


**Example:**  
class MyClass:  
….x = 5  


### Exception Names:
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).  


### Indentation:  
Use 4 spaces per indentation level.  


**Example:**  
if (this_is_one_thing and  
….that_is_another_thing):  
….do_something()  
