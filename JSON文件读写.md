"""
Reading and Writing JSON to a File in Python
https://www.geeksforgeeks.org/reading-and-writing-json-to-a-file-in-python/
The full form of JSON is Javascript Object Notation.
It means that a script (executable) file which is made of text in a programming language, is used to store and transfer the data.
Python supports JSON through a built-in package called JSON.
To use this feature, we import the JSON package in Python script.
The text in JSON is done through quoted-string which contains the value in key-value mapping within { }.
It is similar to the dictionary in Python.
"""

# Writing JSON to a file in Python

"""
Method 1: Writing JSON to a file in Python using json.dumps()
The JSON package in Python has a function called json.dumps() that helps in converting a dictionary to a JSON object. 
It takes two parameters:
    dictionary – the name of a dictionary which should be converted to a JSON object.
    indent – defines the number of units for indentation
After converting the dictionary to a JSON object, simply write it to a file using the “write” function.
"""
