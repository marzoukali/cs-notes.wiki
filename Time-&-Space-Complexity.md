
## Examples:

* O(n):

```
#include <iostream>
using namespace std;
int main(){
  int n = 10;  // O(1)
  int sum = 0;  // O(1)
  for (int i=0; i<n; i++)
    sum+=2;  // O(n)
  cout << sum;  // O(1)
  return 0;
}
```

```
int main() {
  int n = 10;    
  int sum = 0;   
  float pie = 3.14;  
  int var = 1;

  while (var < n){      // O(log n)
    cout << pie << endl; // O(log n)
    for (int j=0; j<var; j++)  // 2n
      sum+=1;    //  (2n-1)
    var*=2;  // O(log n)
  }
  cout<<sum; 
}
```

* O(nm):

```
int main(){
  int n = 5;   //O(1)
  int m = 7;   //O(1)
  int sum = 0;  //O(1)
  for (int i = 0; i<n; i++){  //O(n)
    for (int j = 0; j<m; j++)   //O(n^2)
      sum+=1;    //O(n^2)
  }
  cout<<sum;    //O(1)
  return 0;
}
```
* O(n) Vs. O(logn): https://stackoverflow.com/questions/10039098/why-is-this-function-loop-olog-n-and-not-on
