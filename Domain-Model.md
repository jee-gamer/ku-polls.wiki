## Iteration 1 Domain Model
![image](https://github.com/user-attachments/assets/fc302ad9-1e58-4e7c-acfd-f551a2b62227)

## Iteration 3 Domain Model
![image](https://github.com/user-attachments/assets/6ca5915c-382e-4b78-aea0-f8887db2c72f)
### Example python code to  for "count(choice: Choice)"
def votes(choice: Choice) -> int: <br>
    return choice.vote_set.count()
