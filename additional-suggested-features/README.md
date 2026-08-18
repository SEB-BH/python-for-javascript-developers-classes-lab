<h1>
  <span class="headline">Classes Lab</span>
  <span class="subhead">Additional Suggested Features</span>
</h1>

## 🎮 Bonus 4: Make the Battle Interactive

Now that your characters can attack and heal, use `input()` to let the user control the battle from the terminal.

### Your Goal

Create a game loop that repeatedly asks the player what they want to do.

For example:

```text
What would you like to do?

1. Attack
2. Heal
3. View characters
4. Quit

Choose an option: 
```

Use `input()` to collect the player's choice:

```python
choice = input("Choose an option: ")
```

Then use `if`, `elif`, and `else` statements to decide what happens.

For example:

```python
if choice == "1":
    print("Attack selected!")
elif choice == "2":
    print("Heal selected!")
elif choice == "3":
    print("Viewing characters...")
elif choice == "4":
    print("Thanks for playing!")
else:
    print("Invalid choice.")
```

### Keep the Game Running

Put your menu inside a `while` loop so the player can keep choosing actions:

```python
while True:
    print("\nWhat would you like to do?")
    print("1. Attack")
    print("2. Heal")
    print("3. View characters")
    print("4. Quit")

    choice = input("Choose an option: ")

    # your game logic goes here
```

Use `break` when the player chooses to quit.

### ⚔️ Attack

If the player chooses **Attack**, ask which warrior they want to use and which character they want to attack.

For example:

```text
Choose your warrior:
1. Nawaf
2. Mujtaba

Choose a target:
1. Abdulrahman
2. Fadhel
```

Then call the appropriate method:

```python
w1.attack(c1)
```

or:

```python
w2.attack(h1)
```

### ❤️ Heal

If the player chooses **Heal**, ask which character Fadhel should heal.

Then call:

```python
h1.heal(c1)
```

Your `Healer` class should still enforce all of its rules, so the player should not need to check everything in the game loop.

For example, if the player tries to make Fadhel heal himself, the `heal()` method should block it.

### 👀 View Character Status

Give the player an option to check everyone's current health.

You can use the `describe()` method you already created:

```python
w1.describe()
w2.describe()
h1.describe()
c1.describe()
```

Your output might look like:

```text
Name: Nawaf | Health: 100 | Level: 4
Name: Mujtaba | Health: 100 | Level: 4
Name: Fadhel | Health: 80 | Level: 3
Name: Abdulrahman | Health: 52 | Level: 2
```

### 🏁 Ending the Game

The game should end when either:

* the player chooses **Quit**, or
* you decide on your own winning or losing condition

For an extra challenge, automatically end the game when all possible enemies have been defeated.

### ⭐ Challenge

Try to make your menu behave something like this:

```text
--- BATTLE GROUNDS ---

1. Attack
2. Heal
3. View Characters
4. Quit

Choose an option: 1

Choose a warrior:
1. Nawaf
2. Mujtaba

Warrior: 1

Choose a target:
1. Abdulrahman
2. Fadhel

Target: 1

Nawaf attacks Abdulrahman for 20 damage!
Abdulrahman takes 20 damage. Remaining health: 60

--- BATTLE GROUNDS ---

1. Attack
2. Heal
3. View Characters
4. Quit
```

You do **not** need to make the game perfect. The goal is to practice combining:

* `input()`
* `while` loops
* `if` / `elif` / `else`
* objects
* methods
* passing objects as arguments

Once it works, try adding your own rules or menu options!
