t = int(input())

for _ in range(t):
    n = int(input())
    arrA = list(map(int, input().split()))
    arrB = list(map(int, input().split()))
    
    a = set(arrA)  
    b = set(arrB) 
    
    c = a & b
    d = len(c)
    
    print(d)
