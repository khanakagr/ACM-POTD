### APPROACH
Store the keyboard layout in a string in the given order. Traverse the input string and find the position of each character in the keyboard string.
- If the direction is `R`, take the character one position to the left.
- If the direction is `L`, take the character one position to the right.
  
Print the corrected characters to get the original message.

---

### CODE (C++)
```
#include <bits/stdc++.h>
using namespace std;

int main() {
    string s = "qwertyuiopasdfghjkl;zxcvbnm,./";

    char d;
    cin >> d;

    string x;
    cin >> x;

    for(int i=0; i<x.size(); i++) {
        for(int j=0; j<s.size(); j++) {
            if(x[i]==s[j]) {
                if(d=='R') cout << s[j-1];
                else cout << s[j+1];

                break;
            }
        }
    }
}
```
---

### SUBMISSION
<img width="452" height="257" alt="image" src="https://github.com/user-attachments/assets/a0ee9add-9f51-439a-a4ca-49f780ee2cac" />
<img width="191" height="43" alt="image" src="https://github.com/user-attachments/assets/7d021c26-5309-42c1-a882-d0bd76e3d840" />
