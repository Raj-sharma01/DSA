Identification:
1. array
2. brute force is O(n^2) [inner loop j is dependent on outer loop i]

why identification 2 work??

Questions

1. Next largest element [nearest greater to right]
  input => [1,3,4,2]
  output=> [3,4,-1,-1]

  brute force => for(int i=0;i<n;i++){ for(int j=i+1;j<n;j++){...}}
  optimal approach =>
  ```cpp
  for(int i=n-1;i>=0;i--){
    while(!st.empty() && st.top()<=arr[i]) st.pop();

    if(st.empty()){
      answer.push_back(-1);
    }
    else{
      answer.push_back(st.top());
      st.push(arr[i])
    }
  }
  reverse(answer.begin(), answer.end());
  ```
  this approach ensure a monotonically increasing stack (top to bottom). every time we find a larger number we remove all the previous smaller numbers as they are not usefull any more.

2. Next largest element II (circularly nearest greater to right)
   input => [1,2,1]
   output=> [2,-1,2]

   brute force => write input twice [1,2,1,1,2,1] and use above broute for to find answer and return the first half

   better approach =>
   ```cpp
        vector<int>arr=nums;

        arr.insert(arr.end(), nums.begin(), nums.end());

        vector<int>ans(2*n, -1);

        stack<int>st;

        for(int i=2*n-1;i>=0;i--){
            while(!st.empty() && st.top()<=arr[i]){
                st.pop();
            }

            if(!st.empty()){
                ans[i]=st.top();
            }

            st.push(arr[i]);
        }

        vector<int> firstHalf(ans.begin(),ans.begin()+n);

        return firstHalf;
   ```

   optimal approach => instead of actually creating an appended array use % to simulate it.
   ```cpp
        vector<int>ans(n, -1);

        stack<int>st;

        for(int i=2*n-1;i>=0;i--){
            while(!st.empty() && st.top()<=nums[i%n]){
                st.pop();
            }

            if(i<n && !st.empty()){ // i<n check to only collect first half answer
                ans[i]=st.top();
            }

            st.push(nums[i%n]);
        }

        return ans;
   ``` 
