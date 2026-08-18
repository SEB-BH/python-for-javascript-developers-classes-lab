<h1>
  <span class="headline">Classes Lab</span>
  <span class="subhead">Exercise</span>
</h1>

### Concepts Practiced:

* Classes and constructors
* Inheritance
* Instance and static methods
* Passing object references to methods
* Bonus: Conditional logic and static instance tracking

---

## Part 1: Base Class — `Character`

### Instructions:

1. Create a class called `Character`.

2. This class should have the following attributes:

   * `name`
   * `health`
   * `level`

3. Add two instance methods:

   * `describe(self)` — logs something like:

     ```
     Name: Abdulrahman | Health: 80 | Level: 3
     ```

   * `takeDamage(self,amount)` — reduces `health` by `amount` and prints:

     ```
     Abdulrahman takes 10 damage. Remaining health: 70
     ```

---

## Part 2: Subclasses — `Warrior` and `Healer`

### Warrior Class

#### Instructions:

1. Create a subclass `Warrior` that inherets from `Character`.

2. The `Warrior` \__init__ should:

   * Set `health = 100`, `level = 4` by default (unless passed differently)

3. Add a method `attack(self, target)`:

   * Accepts another character as the `target`
   * Damage is calculated as `self.level * 5`
   * Logs:

     ```
     Nawaf attacks Abdulrahman for 20 damage!
     ```

---

### Bonus 1: Conditional Logic for Attacking

* Only allow the warrior to attack if:

  * The target is alive (i.e., `target.health > 0`)
  * The warrior is also alive

* Prevent self-attack

* If the target's health drops below 0, set it to 0 and print `"Abdulrahman has been defeated!"`

---

## Healer Class

### Instructions:

1. Create a subclass `Healer` that inherets from `Character`.

2. The `Healer` \__init__ should:

   * Set `health = 100`, `level = 3` by default

3. Add a method `heal(self, target)`:

   * Heals the target by `self.level * 4`
   * print:

     ```
     Fadhel heals Abdulrahman for 12 health!
     ```

---

### Bonus 2: Conditional Logic for Healer

Add the following rules:

* The healer **cannot heal**:

  * Characters who are already at or above `100` health
  * Dead characters (`health == 0`)
  * Themselves

* Ensure healed health **does not exceed 100**

---

## Part 3: Static Property & Method for Warriors (Bonus 3)

### Instructions:

1. In the `Warrior` class:

   * Create a static property called `allWarriors` that is a list

2. Every time a new `Warrior` is created:

   * add the instance into `Warrior.allWarriors`

3. Create a static method `listWarriors()` that prints:

```
2 warriors available:
- Nawaf (Health: 90)
- Mujtaba (Health: 120)
```

---

## Part 4: Put It All Together

### Instructions:

1. Create the following characters:

```python
w1 = Warrior("Nawaf")
w2 = Warrior("Mujtaba")
h1 = Healer("Fadhel")
c1 = Character("Abdulrahman", 80, 2) # // just a regular character
```

2. Simulate a battle:

* Nawaf attacks Abdulrahman
* Mujtaba attacks Abdulrahman
* Fadhel heals Abdulrahman
* Mujtaba attacks Fadhel
* Fadhel attempts to heal himself (should be blocked)

3. Use `Warrior.listWarriors()` to show all warrior statuses.