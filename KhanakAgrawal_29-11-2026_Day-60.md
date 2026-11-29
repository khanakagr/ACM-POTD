### APPROACH
A magic number is formed by combining `1`, `14` and `144` any number of times.

Traverse the number as a string and check the following conditions:
- It should contain only `1` and `4`.
- It must start with `1`.
- It should not contain three consecutive `4`s `(444)`.
  
If all three conditions are satisfied, print `YES`; otherwise, print `NO`.

---

### CODE (C++)
```
#include <bits/stdc++.h>
using namespace std;

int main() {
    string s;
    cin >> s;

    bool flag = true;

    if(s[0]!='1') flag = false;

    for(int i=0; i<s.size(); i++) {
        if(s[i]!='1' && s[i]!='4') {
            flag = false;
            break;
        }

        if(i+2<s.size() && s[i]=='4' && s[i+1]=='4' && s[i+2]=='4') {
            flag = false;
            break;
        }
    }

    if(flag) cout << "YES";
    else cout << "NO";
}
```
---

### SUBMISSION
<img width="479" height="287" alt="image" src="https://github.com/user-attachments/assets/c393e4ef-7c22-4167-8eae-d1f74e069466" />
<img width="191" height="42" alt="image" src="https://github.com/user-attachments/assets/4ed92af4-d63d-49b7-a227-64816c3b47c6" />
