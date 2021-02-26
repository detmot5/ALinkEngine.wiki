### Logging

ALink uses loguru for logging, but there are some macros which abstracts it.

``` C++
#define ALINK_LOG_INFO(...)  LOG_F(INFO, __VA_ARGS__)
#define ALINK_LOG_WARN(...)  LOG_F(WARNING, __VA_ARGS__)
#define ALINK_LOG_ERROR(...) LOG_F(ERROR, __VA_ARGS__)
```

It uses printf syntax for formatting

``` C++
ALINK_LOG_WARN("tessst %d", 20);
ALINK_LOG_ERROR("Testtt %d", 50);
ALINK_LOG_WARN("iiiiiiiiiiiiii %d", 20);
ALINK_LOG_INFO("iiiiiiiiiiiiii %d", 400);
```


#### Asserts
ALink provedes two simple macros for asserting - one for engine and one for client application.
``` C++
#define ALINK_ASSERT(x, ...)   
#define ALINK_ENGINE_ASSERT(x, ...)
```
Note: Assers works only in debug mode.