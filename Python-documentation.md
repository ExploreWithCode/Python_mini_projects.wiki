# 
## How to write effective code
### 1
TURN THIS:
`print("There was a man named " + character_name + ".")`
INTO THIS:
`print(f"There was a man named {character_name}.")`
### 2
TURN THIS:<br>
`inp = input()`<br>
`if inp == "a":`<br>
`    print(1)`<br>
`elif inp == "A":`<br>
`    print(1)`<br>
### 3
INTO THIS:<br>
`inp = input()`<br>
`if inp == "a" or inp == "A": #1`<br>
`    print(1)`<br>
### 4
TURN THIS:
`a, A = 1, 1`
INTO THIS:
`a = A = 1`
### 5
TURN THIS:
`i = i + 1`
INTO THIS:
`i += 1`
