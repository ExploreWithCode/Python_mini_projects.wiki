
## How to write effective code

TURN THIS:
`print("There was a man named " + character_name + ".")`
INTO THIS:
`print(f"There was a man named {character_name}.")`

TURN THIS:

`inp = input()`<br>
`if inp == "a": #1`<br>
`    print(a)`<br>
`elif inp == "A": #1`<br>
`    print(A)`<br>

INTO THIS:

`inp = input()`<br>
`if inp == "a" or inp == "A": #1`<br>
    `print(a)`<br>

TURN THIS:
`a, A = 1, 1`
INTO THIS:
`a = A = 1`

TURN THIS:
`i = i + 1`
INTO THIS:
`i += 1`
