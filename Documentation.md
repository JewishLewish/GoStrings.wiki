## HasPrefix

```C
#include "gostrings.h"


int main() {
    const char* str = "hello world";
    const char* prefix = "hello";
    if (has_prefix(str, prefix)) {
        printf("'%s' has prefix '%s'\n", str, prefix);
    } else {
        printf("'%s' does not have prefix '%s'\n", str, prefix);
    }
    return 0;
}

//Outputs True
```