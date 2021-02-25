### ALink entry point

ALink application should be linked as static library and has main function inside.
So it provides an virtual ALinkEntryPoint class

In our application's main file we need to create a class which inherits from ALinkEntryPoint

```C++
class FancyLowCodeApp : public ALinkEngine::ALinkEntryPoint {
 public:
  SandBox() {
    // application initialization 
    // propably some Init function will be provided instead of it
  }
  void Run() override {
    // application main loop
  }
};
```

And then we should implement CreateEntry function
``` C++
ALinkEgine::ALinkEntryPoint* ALinkEngine::CreateEntry() { 
  return new FancyLowCodeApp(); 
}
```

