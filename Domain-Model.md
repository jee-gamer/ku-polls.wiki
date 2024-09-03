## Iteration 1 Domain Model
![image](https://github.com/user-attachments/assets/fc302ad9-1e58-4e7c-acfd-f551a2b62227)

## Iteration 3 Domain Model
![image](https://github.com/user-attachments/assets/4665a0ee-b831-4bc2-9463-8af0473b1871)
### Example python code to  for "count(choice: Choice)"
def votes(choice: Choice) -> int:
    return Vote.objects.filter(question=question_id).count()
