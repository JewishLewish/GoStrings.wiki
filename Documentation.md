# Go Syntax to C

## Contains
```C
#include "gostrings.h"

int main() {
    const char* str = "hello world";
    const char* substr = "world";
    if (contains(str, substr)) {
        printf("'%s' contains '%s'\n", str, substr);
    } else {
        printf("'%s' does not contain '%s'\n", str, substr);
    }
    return 0;
}

//Outputs 'hello world' contains 'world'
```

## Join
```C
#include "gostrings.h"

int main() {
    const char* strings[] = {"apple", "orange", "banana", "grape"};
    char* result = join(strings, ", ");
    printf("Result: %s\n", result);
    free(result);
    
    return 0;
}

//Result: apple, orange, banana, grape
```

## ReplaceAll
```C
#include "gostrings.h"

int main() {
    char str1[] = "Hello World, World!";
    const char old1[] = "World";
    const char new1[] = "Earth";
    printf("%s\n", replaceall(str1, old1, new1)); // prints "Hello Earth, World!"
    return 0;
}

// prints "Hello Earth, World!"
```

# Index

## Index
```C
#include "gostrings.h"

int main() {
    char str[] = "hello world, world";
    char substr[] = "world";
    int index = index_of(str, substr);
    printf("Index of '%s' in '%s': %d\n", substr, str, index);
    return 0;
}

//Output: Index of 'world' in 'hello world and world': 6
```

## LastIndex
```C
#include "gostrings.h"

int main() {
    char str[] = "hello world";
    char substr[] = "o";
    int index = last_index_of(str, substr);
    printf("Last index of '%s' in '%s': %d\n", substr, str, index);
    return 0;
}
```

# Prefix/Suffix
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

## HasSuffix

```C
#include "gostrings.h"


int main() {
    const char* str = "hello world";
    const char* suffix = "world";
    if (has_suffix(str, suffix)) {
        printf("'%s' has suffix '%s'\n", str, suffix);
    } else {
        printf("'%s' does not have suffix '%s'\n", str, suffix);
    }
    return 0;
}
//In this case, it's "true" because char "world" is the suffix of char "hello world"
```