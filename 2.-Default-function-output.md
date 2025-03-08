# Default function output

clc99 has a lot of special symbol output.

![image](https://github.com/user-attachments/assets/29da00ac-1463-4bfc-a8ed-f0e402fb8024)

The most famous symbol are `print_status`  `print_good` and `print_error`

All the default output function can be used like this

```python
print_status(str,full=False,end="\n")
```

The parameter‌ `str` is string or anything else which you wanna output, it can be string, integer or a dictionary. Just like the "print" function.

The parameter‌ `full` depends  the color, it's type is bool, True means the color will fill all the context, and False means the color just fill the symbol.

The usage of the parameter `end` as same as `print(end=)`.

For example, you can use the print_status function, just put this code into your programm.

```python
print_status("hello, world!")
```

this code will output a string like this

![image](https://github.com/user-attachments/assets/24763884-4a5e-45b6-8271-d224608cadce)

What about full=True ?

![image](https://github.com/user-attachments/assets/96d4239a-8e65-4890-928d-1a967c9970f2)

And if the end is "foo" ?

![image](https://github.com/user-attachments/assets/cf5cd378-b82b-4ea3-bcac-427c0c1b0812)

Alright! ?It's working!!

I'll tell you about the Special output function on next page.