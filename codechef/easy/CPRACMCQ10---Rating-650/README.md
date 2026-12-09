# CPRACMCQ10 - Rating 650

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

### Chef Water Intake - MCQ

Recently, Chef visited his doctor. The doctor advised Chef to drink  **at least**  $2000$ ml of water each day.

Chef drank $X$ ml of water today. Select the options where Chef followed the doctor's advice.

## Solution

**Language:** C++  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-09T14:38:17.365Z  

```cpp
#include <stdio.h>

int main() {
    int t;
    scanf("%d", &t);

    // Loop for each test case
    while (t > 0) {
        int x, y;
        scanf("%d %d", &x, &y);
        
        // Check if the sum of the dice is greater than 6
        if (x + y > 6) {
            printf("YES\n");
        } else {
            printf("NO\n");
        }
        
        // Decrement t so the loop terminates after all test cases
        t--;
    }
    
    return 0;
}
```

---

[View on CodeChef](https://www.codechef.com/problems/CPRACMCQ10)