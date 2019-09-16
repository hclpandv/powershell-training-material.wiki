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
#----------- Arrays
$my_server_list = "vm00001234", "vm00002534", "vm00004567", "vm00006969"
$my_server_list | ForEach-Object {"Server Name: $_"}
$my_server_list.Count
# Append
$my_server_list += "vm00007878"
$my_server_list
# Multi Dimentional
$my_stack_list = ("Web","vm00001234"), ("App","vm00002534"), ("DB","vm00004567")
$my_stack_list[1][1]

#----------- Hash Table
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
$MyVmConfig = @{
                HostName = "vm00002314"
                PvtIp   = "10.48.3.12" 
                Domain   =  "vikiscripts.github.io"
                NetworkConfig = @{
                                     MgmtIp = "192.169.3.12"
                                     vnet    = "vnet1"
                                     nic     =  2
                                  }
                }

$MyVmConfig['NetworkConfig']['MgmtIp']
```
[Back to top](#top)

<a name="string-manipulations" />

## 3. String Manipulations

```powershell
$my_string = "https://vikiscripts.github.io/pythontutorial"

# Length
$my_string.Length

# Slicing
$my_string[5]
$my_string[0..4]
$my_string[0..-3]

# Concatination
$my_string + $my_string

# Repitition
$my_string * 3

# Spliting
$my_string.split("/")
$my_string.split(".")

# Trimming
$my_string.Trim("ial")

# Case Inversion
$my_string.ToUpper()

# Replace
$usernames = "CN=juser,CN=jdoe,CN=jsmith,CN=bwhite,CN=sjones"
$usernames = $usernames.replace("CN=","")

# Substring
$my_string.substring("0", "4")
```

[Back to top](#top)

<a name="operators" />

## 1. Operators

> Mathematical operators `+ - * %` Boolean ```(Get-help About_logical_operators).split("`n")[21..47]```  
Assignment ` = `, and few more, which are important and needs separate discussion

```powershell
-eq  -lt  -Match    -in
-ne  -le  -Contains
-gt  -like
-ge  -NotLike
      
# Replace  
"This is PowerShell." –replace "Power","a Turtle"

# Match [cmatch is case sensitive]
"This Matches Any Character" –cmatch "."
# Match any character in string that is $null
"" –cmatch "."
"This Matches Just The Period." –cmatch "\."
"This Matches Nothing" –cmatch "\."
# Match Uppercase O OR Lowercase u
"Domain\User23" –cmatch "(O|u)"
# Match Lowercase a-u or Uppercase A-U or numbers 2-3
"Domain\User23" –cmatch "[a-uA-U2-3]"

# Validate MAC address
"00:a0:f8:12:34:56" -match "^([0-9a-f]{2}:){5}[0-9a-f]{2}$"
# Example On How to Validate a UNC Path
"\\servername\Public\" -match "^\\{2}\w+\\{1}\w+"

```

[Back to top](#top)
