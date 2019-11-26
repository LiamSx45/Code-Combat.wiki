### hero.attack(target) - `method`
The `attack` method makes the hero attack the `target` unit.\
Action name: `"attack"`. Takes: `0.5`s. Damage: `5`.\
**Example:**

```python
# Attack an enemy named "Treg" twice.
hero.attack("Treg")
hero.attack("Treg")

# Attack the nearest enemy once, using a variable.
enemy = hero.findNearestEnemy()
hero.attack(enemy)
```
***
### while-true loop - `snippet`
Using a <code>while-true loop</code> lets you run code over and over again. Put <strong>four spaces</strong> before each line to repeat or it won't work!