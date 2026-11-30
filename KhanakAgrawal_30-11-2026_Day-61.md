### APPROACH
First, count the number of standing hamsters (`X`). The required number of standing hamsters is `n/2`, so calculate the difference to get the minimum number of changes. 

Traverse the string and change `X` to `x` if there are too many standing hamsters, or `x` to `X` if there are too few. 

Stop changing characters once the required count is reached. Finally, print the number of changes and the updated string.

---

### CODE (C++)
```
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    string s;
    cin >> s;

    int cnt = 0;

    for(int i=0; i<n; i++) {
        if(s[i]=='X') cnt++;
    }

    int ans = abs(n/2-cnt);

    for(int i=0; i<n; i++) {
        if(cnt>n/2 && s[i]=='X') {
            s[i]='x';
            cnt--;
        } else if(cnt<n/2 && s[i]=='x') {
            s[i]='X';
            cnt++;
        }
    }

    cout << ans << endl << s;
}
```
---

### SUBMISSION
<img width="442" height="325" alt="image" src="https://github.com/user-attachments/assets/8a6a26c9-1f80-432b-ac7c-f3eb72e5d3ef" />
<img width="192" height="41" alt="image" src="https://github.com/user-attachments/assets/d9fb4a3b-6461-4d35-a9fa-5407e50a3f6c" />
