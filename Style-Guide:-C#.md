
The goal of this page is to help create a cohesive coding standard for the team in order to make it easier to move between C# code written by other team members. Let me know if this style guide is missing something or could use some changes.  

# Naming Conventions
### Script Names
Script names should be written in UpperCamelCase and should match the class name

**ex:** NewClassObject.cs

### Manager Classes
All manager scripts _**need**_
 to end in "Boi"

**ex:** GameBoi.cs

### Variables
Non-constant variable names should be written in lowerCamelCase. Parameters as well.

` bool batmanBeyond; `

Constant variable names should be written in SNAKE_CASE.

`const bool SECURED_THE_BAG = true; `

### Functions
Function names should be UpperCamelCase.

```
int BeyondAllReason()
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
When using code from elsewhere, always make sure to cite sources **with a link.** Here's an example from the repo.

```
 //some help w/ slopes https://www.reddit.com/r/Unity3D/comments/2b696a/rotate_player_to_angle_of_slope/
```
## Example Snippet

```
/*
    This is an example of a Unity class script
    No Bob's were harmed in the making of this psuedocode
*/
class BobFoo : public MonoBehaviour
{
    const int BOB_IS_TWO = 2
    int bob = 1; //This is Bob

    //Please clap
    void BobsBirthday()
    {
        bob = BOB_IS_TWO;
    }
}
```
