import sys  
input = sys.stdin.readline  

***

### 문자열 입력  
string = input()  
print(string)  

***

### 정수 입력  
n = int(input())  
print(n)  

***

### 공백 기준으로 입력받기  
li = list(map(int,input().split()))  
print(li)  

***

### 공백없이 입력받고 나누기  
li = list(input().rstrip())  
print(li)  

***

### n번 리스트에 입력받기  
loop_li = [list(map(int,input().split())) for i in range(n)]  
print(loop_li)