## How do i use it? Very simple. Look at the code below.

Config.h file:
```c
#define BINARY_NAME "UnityFramework" 

#define WAIT_TIME_SEC 60
```

Tweak.xm file:
```c

#include "IOS-Il2cppResolver/IL2CPP_Resolver.hpp"

static inline const char* IL2CPP_FRAMEWORK(const char* NAME) {
        NSString *appPath = [[NSBundle mainBundle] bundlePath];
        NSString *binaryPath = [NSString stringWithFormat:@"%s", NAME];
        if ([binaryPath isEqualToString:@"UnityFramework"])
        {
            binaryPath = [appPath stringByAppendingPathComponent:@"Frameworks/UnityFramework.framework/UnityFramework"];
        }
        else
        {
            binaryPath = [appPath stringByAppendingPathComponent:binaryPath];
        }
        return [binaryPath UTF8String];
    }

void init() {
    IL2CPP::Initialize(true, WAIT_TIME_SEC, IL2CPP_FRAMEWORK(BINARY_NAME)
}
```