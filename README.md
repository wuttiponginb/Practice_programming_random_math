import random
import time

find_ones = random.randint(1,9)
find_tens = random.randint(1,9)

print(f"{find_ones} + {find_tens} = ?")
start = time.time()
find_math = int(input())
if find_ones + find_tens == find_math:
    print("ถูกต้อง")
else:
    print("ผิด")
end = time.time()
print(f"ใช้เวลา: {end-start:.2f} วินาที")
