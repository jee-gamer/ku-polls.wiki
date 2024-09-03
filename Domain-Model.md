## Iteration 1 Domain Model
![image](https://github.com/user-attachments/assets/fc302ad9-1e58-4e7c-acfd-f551a2b62227)

## Iteration 3 Domain Model
![image](https://github.com/user-attachments/assets/e4c19d73-90c0-4814-8aed-275e70060d1d)
### Example python code to  for "count(choice: Choice)"
def votes(choice: Choice) -> int:
    return Vote.objects.filter(question=question_id).count()
