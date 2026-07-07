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

 
