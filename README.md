# Python_First_Assignment
Python_First_Assignment

# 1. String Concatenation: 
string1 = "Hello "
string2 = input("Enter Your Name : ")
result = string1+string2
print (result)

# concatenate string 3 “, welcome to Python programming” to the existing string and display the output string. 
string3 = result + ", Welcome to Python programming"
print(string3)

# 2 . String Slicing and Indexing: 
# a. Print the first character of the string. 
print("First character is : " + string3[0])
# b. Print the last character of the string. 
print("Last character is : " + string3[-1])
# c. Print the first 5 characters of the string. 
print("First 5 characters are : " + string3[:5])
# d. Print the last 11 characters of the string. 
print("Last 11 characters are : " + string3[-11:])
# e. Print the string in reverse. 
print("Reverse String is : " + string3[::-1])
# f. Use slicing and print the word “Python” from the existing string. 
print("Extract Python : " + string3[24:30])

# 3. String Methods: 
# Python program that takes a string, strM = “Python beginner tutorial”
strM = "Python beginner tutorial"
# a. Convert the sentence to uppercase. 
print("Upper Case : " + strM.upper())
# b. Convert the sentence to lowercase. 
print("Lower Case : " + strM.lower())
# c. Use Capitalize and return the sentence to the original input form. 
print("Capitalize Each Word : " + strM.capitalize())
# d. Count the total number of occurrences of character ‘t’  in the string. 
print("Count of t : " , strM.count('t'))
# e. Replace all occurrences of “Python” with “Machine Learning”  in the input string 
# strM = “Python beginner tutorial” 
print("Replace Python : " + strM.replace("Python" , "Machine Learning"))


# Create 1st tuple with values -> (10, 20, 30), 2nd tuple with values -> (40, 50, 60): 
t1 = (10, 20, 30)
t2 = (40, 50, 60)
# a. Concatenate the tuples
t_combine = t1 + t2
print("Combined Tuple:", t_combine)
# b. Repeat the elements 3 times
print("Repeated Tuple:", t_combine * 3)
# c. Access the 3rd element
print("Third Element:", t_combine[2])
# d. Access the first three elements
print("First Three Elements:", t_combine[:3])
# e. Access the last three elements
print("Last Three Elements:", t_combine[-3:])
