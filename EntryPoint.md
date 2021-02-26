### ALink entry point

ALink application should be linked as static library and has main function inside.
So it provides an virtual ALinkEntryPoint class

In our application's main file we need to create a class which inherits from ALinkEntryPoint

```C++
#include <AlinkEngine.h>

class FancyLowCodeApp : public ALinkEngine::ALinkEntryPoint {
 public:
  void Init() override {
    // called at start
  }

  void ShutDown() override {
    // called at end
  }

  void Run() override {
    // application mainloop
  }
};

```

And then we should implement CreateEntry function
``` C++
ALinkEgine::ALinkEntryPoint* ALinkEngine::CreateEntry() { 
  return new FancyLowCodeApp(); 
}
```

