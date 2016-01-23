
[url](https://leetcode.com/problems/integer-to-roman/)

This is an elegant solution hinted by Wang Li.

He tell me the theory is:

99 is not 100 - 1, but (100 - 10) + (10 - 1). In fact, the Roman just need to consider each digit.

Thus there is simple representative for 0-9 for each digit. So we use `gen` to calculate them before hand.


```python

def split(num):
    d0 = num % 10
    num = num / 10
    d1 = num % 10
    num = num / 10
    d2 = num % 10
    num = num / 10
    d3 = num % 10
    return d0, d1, d2, d3

#r = [ ('M', '', ), ('C', 'D'), ('X', 'L'), ('I', 'V')]

def gen(r1, r5, r10):
    return "", r1, r1+r1, r1+r1+r1, r1+r5, r5, r5+r1, r5+r1+r1, r5+r1+r1+r1, r1+r10

r = [ gen("I", "V", "X"), gen("X", "L", "C"), gen("C", "D", "M"), gen("M","","") ]
print r
def f(num):
    """
    >>> map(f, [2500, 16, 42, 90])
    ['MMD', 'XVI', 'XLII', 'XC']
    """
    d0, d1, d2, d3 = split(num)
    return r[3][d3] + r[2][d2] + r[1][d1] + r[0][d0]


```
