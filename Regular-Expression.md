# What is a Regular Expression?

A regular expression is a sequence of characters that forms a search pattern. When you search for data in a text, you can use this search pattern to describe what you are searching for.

Java does not have a built-in Regular Expression class, but we can import the java.util.regex package to work with regular expressions. The package includes the following classes: 
* ```Pattern``` Class - Defines a pattern (to be used in a search)
* ```Matcher``` Class - Used to search for the pattern
* ```PatternSyntaxException``` Class - Indicates syntax error in a regular expression pattern


***
# Examples of Regular Expressions
1. Username :
* The username must be between 3 and 16 characters in length.
* The username must contain only alphanumeric characters and underscores.
* Username should have only small letters and digits

> **Regular Expression = : [a-z0-9_]{3,16}**

***
2. Password : 
* Password Should be minimum of 8 character
* Password Should have atleast 1 capital letter
* Password Should have 1 small letter
* Password Should have atleast 1 special characterfrom => @, _ ,-

> **Regular Expression = :  [a-zA-Z]{8,15}[@,-,_]**

***

3. Mobile Number
* Mobile Number Should be Positive Integer
* Mobile Number size is 10 digits
>   **Regular Expression = ^\+?[0-9]{10,}$**

***

4. DateOfBirth:
* Format:YYYY-MM-DD
> **Regular Expression = \d{4}-\d{2}-\d{2}**

***

5. IFSC Code : 
* Matches exactly four uppercase letters, which represent the bank code.
* Matches the fifth character, which is typically a zero.
* Matches the last six characters, which can be a combination of uppercase letters and digits, representing the branch code.
> **Regular Expression = [A-Z]{4}[0][A-Z0-9]{6}**

***
6.Credit Card Number :
* Credit Card Number Should be Positive Integer
* Credit Card Number size is 16 To 19 digits
> **Regular Expression = [0-9]{16-19}**

***
7. Currency Code :
* Matches exactly three uppercase letters.
> **Regular Expression = [A-Z]{3}**

***

8.First Name : 
* Any uppercase or lowercase letter.
* The length of the first name to be between 2 and 30 characters.
> **Regular Expression = [A-Za-z]{2,30}**

***
9. Email : 
* Have a minimum of 3 to 50 characters.
* Should be all lowercase letters.
* Include the "@" and "." special characters.
> **Regular Expression = [a-z]{3,50}(@)[a-z]{3,50}(.)[a-z]{2,3}**

***
10. Account Number : 
* Matches between 8 to 12 digits.
> **Regular Expression = d{8,12}**
