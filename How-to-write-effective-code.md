### Here are some examples:
#### 1
TURN THIS:<br>
`print("There was a man named " + character_name + ".")`<br>
INTO THIS:<br>
`print(f"There was a man named {character_name}.")`
#### 2
TURN THIS:<br>
`inp = input()`<br>
`if inp == "a":`<br>
`    print(1)`<br>
`elif inp == "A":`<br>
`    print(1)`<br>
INTO THIS:<br>
`inp = input()`<br>
`if inp == "a" or inp == "A": #1`<br>
`    print(1)`<br>
#### 3
TURN THIS:
`a, A = 1, 1`
INTO THIS:
`a = A = 1`
#### 4
TURN THIS:
`i = i + 1`
INTO THIS:
`i += 1`
#### 5
TURN THIS:<br>
`message_pt1 = "Veritas"`<br>
`message_pt2 = "means \"truth\"."`<br>
`print(f"\n{message_pt1} {message_pt2}")`<br>
INTO THIS:<br>
`message = ["Veritas", "means \"truth\"."]`<br>
`print(f"\n{message[0]} {message[1]}")`<br>
#### 6
TURN THIS:<br>
`accepted_1 = "cage"`<br>
`accepted_2 = "dragon"`<br>
`accepted_3 = "key"`<br>
`guess = input("Give me a password: ")`<br>

`if guess == accepted_1 or guess == accepted_2 or guess == accepted_3:`<br>
`	 print("Hi")`<br>
INTO THIS:<br>
`accepted_passwords = ["cage", "dragon", "key"]`<br>
`guess = input("Give me a password: ")`<br>

`if guess in accepted_passwords:`<br>
`	 print("Hi")`