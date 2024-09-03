## Iteration 1 Domain Model
![image](https://github.com/user-attachments/assets/fc302ad9-1e58-4e7c-acfd-f551a2b62227)

## Iteration 3 Domain Model
![image](https://github.com/user-attachments/assets/21b4f5d2-3cc0-4a53-aa02-fa62eb40aa60)
### Example python code to  for "count(choice: Choice)"
def votes(choice: Choice) -> int: <be>
    return Vote.objects.filter(Choice=choice.id).count()
