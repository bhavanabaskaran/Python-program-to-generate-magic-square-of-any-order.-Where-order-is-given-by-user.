# Python-program-to-generate-magic-square-of-any-order.-Where-order-is-given-by-user.
import numpy as np
import sys

order = int(input(&quot;Enter order of magic square (order must be odd): &quot;))

# if even number is given then it will be incremented by one
if order%2==0:
order = order+1
print(&quot;Given order is even so it is incremented by 1.&quot;)

mid = order//2

magic = np.zeros((order,order))

k = mid
j = 0

for i in range(1,order*order+1):
magic[j][k] = i
p = j
j = j-1
q = k
k = k+1

if j&lt;0:
j = order-1

if k&gt;order-1:
k = 0

if magic[j][k]!=0:

k = q
j = p+1

print(&quot;Generated Magic Square is: \n&quot;)

for j in range(order):
print(&quot;|&quot;, end=&quot;&quot;)

for k in range(order):
print(&quot;%4d |&quot; % magic[j][k], end=&quot;&quot;)

print()

for i in range(1, 6*order+1):
print(&quot;-&quot;, end=&quot;&quot;)

print()
