

[url](https://leetcode.com/problems/container-with-most-water/)


# O(N log N)

First we sort the sequence.

Then we keep taking the max point in the sequence into another set, that set only contains the points who is higher than or equal to the new point, since the new point become the bottleneck, we only need to figure out the left most point and right most point in the set and pick up the best soluton.


I am using the different but problematic idea, by taking the smallest out of the candidate. This is not good. Because of the proble.

## Problem

Given a sequence, each time I take one of the number, I want to maintain the min/max of the sequence

Given a sequence, each time I put one of the number inside, I want to maitain the min/max of the sequence.

The No.2 is easier to do by comparing the min/max with the new number. The No.1 is difficult to figure out which is the next candidate.


# O(N) Theory

Suppose yi is the height of the No.i

## Consider the right-most points among the points who is heigher than you
If you stand at a left point (l, yl), and you need to choose the points at your right side.
Two situations:
1. For those points whose height is smaller than you, you should consider
2. For those points whose height is bigger than you, you only need to consider the right-most point.

## Get rid of the short point among two hight points

If there exists (x0, y0), (x1, y1), (x2, y2), and y2 > y1, y0 > y1 while (x0 < x1 < x2), the (x1, y1) could be ignored
Because if there exists a solution contains (x1, y1), suppose the other node is (xx, yy), there must be solution among `(xx, yy) and (x0, y0)` or `(xx, yy) and (x2, y2)` that are better than, or at least equal to that solution.

Using this theory, we could get rid of the middle-low points. It will become a rising sequence at left side, and reach the highest point, then become a downing sequence at the right side.

Because the theory, for the first situation we discuss above, we only need to consider the lower points, right of the right most point, which is higher than you.


## Code


```python
# Container

def next_big(hs, idx, step):
    """
    >>> next_big([8, 6, 9, 2, 3, 18], 2, 1)
    5
    >>> next_big([8, 6, 9, 2, 3, 18], 4, -1)
    2
    """
    cur = hs[idx]
    idx = idx + step
    while hs[idx]<cur:
        idx = idx + step
    return idx        

def cal(x1, y1, x2, y2):
    """
    >>> cal(1, 3, 10, 2)
    18
    """
    return (x2-x1) * min(y1, y2)

def f(hs):
    il, ir, ans = 0, len(hs)-1, 0
    while il < ir:
        ans = max(ans, cal(il, hs[il], ir, hs[ir]))
        if hs[il] > hs[ir]:
            ir = next_big(hs, ir, -1)
        else:
            il = next_big(hs, il, 1)
    return ans
        
if __name__ == "__main__":
    import doctest
    doctest.testmod()

    print f([1, 3, 2, 5, 3, 2, 1])

```
