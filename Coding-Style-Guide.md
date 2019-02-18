Coding well and looking good doing it. 

# Naming Conventions
### Script Names
Script names should be written in UpperCamelCase and should match the class name

**ex:** NewClassObject.cs

### Variables
Non-constant variable names should be written in lowerCamelCase. Parameters as well.

` bool batmanBeyond; `

Constant variable names should be written in SNAKE_CASE.

`const bool SECURED_THE_BAG = true; `

### Functions
Function names should be UpperCamelCase.

```
int Bar()
{
    return 0;
}
 ```

# Comments
All comments should begin with a capital letter.
 
Variable comments should be relatively short and written alongside the variable name.

`[SerializeField] var hiMom; //This is a single line comment. `

Non-Unity function comments should be written above the function declaration and describe the function.

```
//This is a function comment
void Awake()
{
    //Do stuff here
}
```

### Multi-line Comments
Multi line comments should use `/**/`

```
/*
    This is a multi-line comment
    because    
    it requires multiple lines
*/
```

# Attribution
When using code from elsewhere, always make sure to cite sources **with a link**

## Example Snippet

```
class Foo : public MonoBehaviour
{
    //wip
}
```
