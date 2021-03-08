### Logging


ALink uses spdlog for logging, but there are some macros which abstracts it.
It's of course based on Hazel :) 




``` C++
// Core log macros
#define ALINK_ENGINE_LOG_TRACE(...)    ::ALinkEngine::Logger::GetEngineLogger()->trace(__VA_ARGS__)
#define ALINK_ENGINE_LOG_INFO(...)     ::ALinkEngine::Logger::GetEngineLogger()->info(__VA_ARGS__)
#define ALINK_ENGINE_LOG_WARN(...)     ::ALinkEngine::Logger::GetEngineLogger()->warn(__VA_ARGS__)
#define ALINK_ENGINE_LOG_ERROR(...)    ::ALinkEngine::Logger::GetEngineLogger()->error(__VA_ARGS__)
#define ALINK_ENGINE_LOG_CRITICAL(...) ::ALinkEngine::Logger::GetEngineLogger()->critical(__VA_ARGS__)

// Client log macros
#define ALINK_LOG_TRACE(...)           ::ALinkEngine::Logger::GetAppLogger()->trace(__VA_ARGS__)
#define ALINK_LOG_INFO(...)            ::ALinkEngine::Logger::GetAppLogger()->info(__VA_ARGS__)
#define ALINK_LOG_WARN(...)            ::ALinkEngine::Logger::GetAppLogger()->warn(__VA_ARGS__)
#define ALINK_LOG_ERROR(...)           ::ALinkEngine::Logger::GetAppLogger()->error(__VA_ARGS__)
#define ALINK_LOG_CRITICAL(...)        ::ALinkEngine::Logger::GetAppLogger()->critical(__VA_ARGS__)
```

The spdlog pattern: 
``` C++
spdlog::set_pattern("%^[%n - %l] [Thread - %t] - %v%$");
```

It uses similar to C# syntax for formatting

``` C++
ALINK_LOG_WARN("tessst {0}", 20);
ALINK_LOG_ERROR("Testtt {0}", std::string("something"));
```


#### Asserts
ALink provedes two simple macros for asserting - one for engine and one for client application.
``` C++
#define ALINK_ASSERT(x, ...)   
#define ALINK_ENGINE_ASSERT(x, ...)
```
Note: Assers works only in debug mode.