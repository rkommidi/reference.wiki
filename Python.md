### List Comprehension
```python
nums = [1, 2, 3, 4]
result = [ x*x for x in nums if x% 2 == 0]    # [4, 16]
```
### Map + Filter
```python
nums = [1, 2, 3, 4 ]
list(map(lambda x: x*x, nums))                # [1, 4, 9, 16 ]
list(map(lambda x: x*x,
         filter(lambda x: x % 2 == 0, nums))) # [4, 16]
```
