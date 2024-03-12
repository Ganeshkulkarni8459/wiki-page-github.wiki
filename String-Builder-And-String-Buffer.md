# String Builder : 
* In Java, a StringBuilder is a class that helps you manipulate strings more efficiently.
* It's like a container where you can easily add, remove, or change characters in a string
* Unlike regular strings, which are fixed and cannot be modified once created, a StringBuilder allows you to modify the content of the string without creating a new string object each time.
* This makes it useful when need to perform a lot of operations on a string, like concatenating many strings together or modifying parts of a string frequently.

## Different Methods of String Builder :
1.**append(String str)** : Appends the specified string to the end of the StringBuilder.<br>

2.**insert(int offset, String str)** :Inserts the specified string at the specified position within the StringBuilder.<br>

3.**delete(int start, int end) :** Removes the characters in a substring of the StringBuilder, starting at the specified start index and ending at the specified end index.<br>

4.**deleteCharAt(int index):** Removes the character at the specified position in the StringBuilder.<br>

5.**length():** Returns the length (number of characters) of the StringBuilder.<br>

6.**charAt(int index):** Returns the character at the specified index within the StringBuilder.

## When To Use String Builder :
A StringBuilder in Java is like a tool we can use when we need to work with strings that might change a lot, especially if we are doing a lot of adding or editing.


***

# String Buffer :
1.In Java, String Buffer is another class used for working with strings, similar to StringBuilder. <br>
2.The key difference between StringBuffer and StringBuilder is that StringBuffer is thread-safe.<br>
3.Meaning it's designed to be used in multithreaded environments where multiple threads may try to access and modify the same object concurrently.<br>
4.String Buffer is less efficient than String builder 


### Example : 
```
class StringBufferExample{
  
    public static void main(String args[]){  
        StringBuffer sb=new StringBuffer("Hello ");  
        sb.append("Java");
        System.out.println(sb);4.
}
```




