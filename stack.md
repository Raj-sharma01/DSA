## Monotonic Stack

### Identification

1. Array.
2. Brute force is **O(n²)** *(inner loop `j` is dependent on outer loop `i`)*.

**Why does Identification #2 work?**

---

## Questions

---

### 1. Next Greater Element (Nearest Greater to Right)

**Input**

```text
[1,3,4,2]
```

**Output**

```text
[3,4,-1,-1]
```

#### Brute Force

```cpp
for(int i=0;i<n;i++){
    for(int j=i+1;j<n;j++){
        ...
    }
}
```

#### Optimal Approach

```cpp
for(int i=n-1;i>=0;i--){
    while(!st.empty() && st.top()<=arr[i])
        st.pop();

    if(st.empty()){
        answer.push_back(-1);
    }
    else{
        answer.push_back(st.top());
    }

    st.push(arr[i]);
}

reverse(answer.begin(), answer.end());
```

**Explanation**

This approach ensures a **monotonically increasing stack (top to bottom)**.

Every time we find a larger number, we remove all the previous smaller numbers as they are not useful anymore.

---

### 2. Next Greater Element II (Circular Nearest Greater to Right)

**Input**

```text
[1,2,1]
```

**Output**

```text
[2,-1,2]
```

#### Brute Force

Write the input twice

```text
[1,2,1,1,2,1]
```

Use the above brute force to find the answer and return only the first half.

---

#### Better Approach

```cpp
vector<int> arr = nums;

arr.insert(arr.end(), nums.begin(), nums.end());

vector<int> ans(2*n, -1);

stack<int> st;

for(int i=2*n-1;i>=0;i--){
    while(!st.empty() && st.top()<=arr[i]){
        st.pop();
    }

    if(!st.empty()){
        ans[i]=st.top();
    }

    st.push(arr[i]);
}

vector<int> firstHalf(ans.begin(), ans.begin()+n);

return firstHalf;
```

---

#### Optimal Approach

Instead of actually creating an appended array, use `%` to simulate it.

```cpp
vector<int> ans(n, -1);

stack<int> st;

for(int i=2*n-1;i>=0;i--){
    while(!st.empty() && st.top()<=nums[i%n]){
        st.pop();
    }

    if(i<n && !st.empty()){      // i<n check to only collect first half answer
        ans[i]=st.top();
    }

    st.push(nums[i%n]);
}

return ans;
```

---

### 3. Largest Rectangle in Histogram


**Input**

```text
[2,1,5,6,2,3]
```

**Output**

```text
10
```

---

#### Brute Force

* For every bar, assume it is the height of the rectangle.
* Move left until you find a smaller element.
* Move right until you find a smaller element.
* Calculate the area.

**Time Complexity**

```text
O(n²)
```

---

#### Optimal Approach

* Think of it like the height of the largest rectangle will always be one of the bars.
* So, for each bar `i`, find how far it can extend to the left and right while maintaining height `hist[i]`.
* In other words, for every bar we need to find the nearest smaller element to the left and nearest smaller element to the right.

Once we know these two indices,

```text
width = rightSmaller - leftSmaller - 1
area = width * hist[i]
```

Take the maximum area over all bars.

```cpp
int LargestRectangleInHistogram(vector<int>& hist){
    int n=hist.size();

    vector<int> lowerLeft(n,-1);   // index
    vector<int> lowerRight(n,n);   // index

    stack<int> st;                 // index

    for(int i=0;i<n;i++){
        while(!st.empty() && hist[i]<=hist[st.top()]){
            st.pop();
        }

        if(!st.empty()){
            lowerLeft[i]=st.top();
        }

        st.push(i);
    }

    stack<int> st1;

    for(int i=n-1;i>=0;i--){
        while(!st1.empty() && hist[i]<=hist[st1.top()]){
            st1.pop();
        }

        if(!st1.empty()){
            lowerRight[i]=st1.top();
        }

        st1.push(i);
    }

    int maxArea=0;

    for(int i=0;i<n;i++){
        int area = (i-lowerLeft[i] + lowerRight[i]-i-1) * hist[i];
        maxArea=max(area,maxArea);
    }

    return maxArea;
}
```

---

### 4. Maximal Rectangle


**Input**

```text
[
["1","0","1","0","0"],
["1","0","1","1","1"],
["1","1","1","1","1"],
["1","0","0","1","0"]
]
```

**Output**

```text
6
```

---

#### Idea

* The maximal rectangle will always have a base.
* If we knew where the base was, we could ignore everything below it and treat the problem as Largest Rectangle in Histogram.
* Since we don't know the base, we try every row as the potential base.
* For every row, build the histogram of consecutive 1s ending at that row.
* Run Largest Rectangle in Histogram on that histogram.
* The maximum among all rows is the answer.

```cpp
int maximalRectangle(vector<vector<char>>& matrix) {

    int row=matrix.size();
    int col=matrix[0].size();

    vector<int> hist(col,0);

    int ans=0;

    for(int i=0;i<row;i++){

        for(int j=0;j<col;j++){

            if(matrix[i][j]=='1'){
                hist[j]++;
            }
            else{
                hist[j]=0;
            }

        }

        ans=max(ans, LargestRectangleInHistogram(hist));
    }

    return ans;
}
```
