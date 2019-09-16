<a name="top" />

[**HOME**](Home) » [**Learning Modules**](learning-modules) » [**Variables Datatypes and operators**](windows-forms)

# Variables Datatypes and operators

- 1 [Overview](#overview)
- 2 [Datatypes](#types)
  - 2.1 [Strings](#strings)
  - 2.2 [Arrays](#arrays)
  - 2.3 [hash tables](#hashtable)
- 3 [String Manipulations](#string-manipulations)
- 4 [Operators](#operators)

<a name="overview" />

## 1. Overview

> Variables and Datatypes - No escape. Variables in PowerShell can store data or Object Reference!! (we will discuss)  

```powershell
# Variable stores data 
$myString = "My String Has Multiple Words"
$myNumber = 1
echo $myString 
echo $myNumber

$a = "1"
$b = "2"
$c = $a + $b

$a = 1
$b = 2
$c = $a + $b

# Bool
$MyBool = $True 

#  Storing an object in a variable, getting the object properties
$date = get-date
$date
$date | get-member
$date.addyears("5")
```
[Back to top](#top)


<a name="types" />

## 2. Data Types
```powershell
[int]$Number
[string]$String
[bool]$cond
[array]$myarray
[hashtable]$source

# Create an Array
$myArray = "Example 1", "Example 2", "Example 3", "Example 4", "Example 5"
$myArray[0]
$myArray = ("Example 1","Red"), ("Example 2","Orange"), ("Example 3", "Yellow"), ("Example 4", "Green"), ("Example 5", "Blue")
$myArray[0][0]
$myArray[4][1]
# Update a value
$myArray = ("John","Doe"), ("Jane","Smith")
$myArray
$myArray[1][1] = "Doe"
$myArray
# Append data
$myArray += ("Sam","Smith")

# Create a Hash Table
$users = @{"john.doe" = "jdoe"; "jane.doe" = "jdoe1"}
# Access it by key | Not by Index
$users["john.doe"]
# Add Values to A Hash table
$users.add("John.Smith", "jsmith")
# Update it
$users["jane.doe"] = "jadoe"
# Remove A Hash Value
$users.remove("Jane.Doe")

# Use case
$environments = @{
    Prod = 'SrvProd05'
    QA   = 'SrvQA02'
    Dev  = 'SrvDev12'
}

$server = $environments[$env]

```
[Back to top](#top)