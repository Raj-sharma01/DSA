Identification:
1. smallest/largest K

- smallest k => max heap/priority_queue
- largest k  => min heap/priority_queue
- it helps avoid sorting the entire arrray when the requiremnt is for k elements (smallest or largest)
- TC(nlongn)->TC(nlogk) [we restrict the size of heap to be k at max thus the longn operations become logk]

code:
max heap => priority_queue<int>pq
min heap => priority_queue<int, vector<int>, greater<int>>pq
pq.push(val) -> O(logn)
pq.top()     -> O(1)
pq.pop()     -> O(logn)
pq.size()    -> O(1)
pq.empty()   -> O(1)

