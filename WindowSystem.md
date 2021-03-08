### Window System
ALink uses GLFW window abstraction library to be cross platform. But also has it's own abstraction and link to internal event system.

... as everything, based on Hazel :D But there GLFW is only window API able to use. In hazel it can be changed to any platform specific API (like X11 or Win32)


#### Window Class
``` C++
class Window {
 public:
  explicit Window(const WindowProps& props);
  ~Window();
  void ShutDown();
  void OnUpdate();

  inline uint32_t GetWidth() const { return windowProps.Width; }
  inline uint32_t GetHeight() const { return windowProps.Height; }

  // Window attributes
  void SetEventCallback(const EventCallbackFn& callback);
  void SetVSync(bool isEnabled);
  bool IsVSync() const;

 private:
  void SetWindowEvents();
 private:
  WindowProps windowProps;
  GLFWwindow* windowHandle;
};
```

All window data is stored in WindowProps struct.
``` C++
using EventCallbackFn = std::function<void(Event&)>;
struct WindowProps {
  WindowProps(const std::string& title = "ALink", uint32_t width = 1600,
              uint32_t height = 900)
      : Title(title), Width(width), Height(height) {}

  std::string Title;
  uint32_t Width;
  uint32_t Height;
  bool isVsync;
  EventCallbackFn eventCallback;
};
```
It's not stored directly in class because it's also passed as GLFW user pointer to be able to receive this data in GLFW event callbacks.
And as a side effect, code looks a little bit cleaner :) 


#### Window class constructor:
``` C++
Window::Window(const WindowProps& props) {
  this->windowProps.Title = props.Title;
  this->windowProps.Width = props.Width;
  this->windowProps.Height = props.Height;
  ALINK_LOG_INFO("Creating window %s with size: %ux%u",
                 this->windowProps.Title.c_str(), this->windowProps.Width,
                 this->windowProps.Height);
  
  if (!isGLFWInitialized) {
    int isSuccess = glfwInit();
    ALINK_ENGINE_ASSERT(isSuccess, "Could not initialize GLFW");
    isGLFWInitialized = true;
  }
  this->windowHandle =
      glfwCreateWindow(static_cast<int>(this->windowProps.Width),
                       static_cast<int>(this->windowProps.Height),
                       this->windowProps.Title.c_str(), nullptr, nullptr);

  glfwMakeContextCurrent(this->windowHandle);
  glfwSetWindowUserPointer(this->windowHandle, &this->windowProps);

  this->SetVSync(true);
  this->SetWindowEvents();
}
```
Takes WindowProps ref as a argument and copy data to it's own. 
Then initializing GLFW, isGLFWInitialized variable is for initializing it once. Because 
many windows can be created and it's not necessary to initialize it every time.

#### ShutDown function

``` C++
void Window::ShutDown() { glfwDestroyWindow(this->windowHandle); }
```
Simply destroys the window

#### SetEventCallback Function
``` C++
void Window::SetEventCallback(const EventCallbackFn& callback) {
  this->windowProps.eventCallback = callback;
}
```
Simply sets the event callback in window props

#### OnUpdate function
``` C++
void Window::OnUpdate() {
  glfwPollEvents();
  glfwSwapBuffers(this->windowHandle);
}
```
Nothing interesting, just calling GLFW poll functions.

#### SetVsync and IsVsync functions

``` C++
void Window::SetVSync(bool isEnabled) {
  glfwSwapInterval(isEnabled ? 1 : 0);
  this->windowProps.isVsync = isEnabled;
}

bool Window::IsVSync() const { return windowProps.isVsync; }
```
Getter and Setter for GLFW Vsync.

#### SetWindowEvents function (private) 
``` C++
void Window::SetWindowEvents() {
    glfwSetWindowSizeCallback(
      this->windowHandle, [](GLFWwindow* window, int width, int height) {
        WindowProps* props =
            reinterpret_cast<WindowProps*>(glfwGetWindowUserPointer(window));
        props->Width = width;
        props->Height = height;
        WindowResizeEvent event(width, height);
        props->eventCallback(event);
      });

  glfwSetWindowCloseCallback(this->windowHandle, [](GLFWwindow* window) {
    WindowProps* props =
        reinterpret_cast<WindowProps*>(glfwGetWindowUserPointer(window));
    WindowCloseEvent event;
    props->eventCallback(event);
  });

  glfwSetKeyCallback(
      this->windowHandle,
      [](GLFWwindow* window, int key, int scanCode, int action, int mods) {
        WindowProps* props =
            reinterpret_cast<WindowProps*>(glfwGetWindowUserPointer(window));
        switch (action) {
          case GLFW_PRESS: {
            KeyPressedEvent event(key, 0);
            props->eventCallback(event);
            break;
          }
          case GLFW_RELEASE: {
            KeyReleasedEvent event(key);
            props->eventCallback(event);
            break;
          }
          case GLFW_REPEAT: {
            KeyPressedEvent event(key, 1);
            props->eventCallback(event);
            break;
          }
        }
      });
  glfwSetMouseButtonCallback(
      this->windowHandle,
      [](GLFWwindow* window, int button, int action, int mods) {
        WindowProps* props =
            reinterpret_cast<WindowProps*>(glfwGetWindowUserPointer(window));
        switch (action) {
          case GLFW_PRESS: {
            MouseButtonPressedEvent event(button);
            props->eventCallback(event);
            break;
          }
          case GLFW_RELEASE: {
            MouseButtonReleasedEvent event(button);
            props->eventCallback(event);
            break;
          }
        }
      });
  
  glfwSetScrollCallback(this->windowHandle, [] (GLFWwindow* window, double xOffset, double yOffset) {
    WindowProps* props =
      reinterpret_cast<WindowProps*>(glfwGetWindowUserPointer(window));
    MouseScrolledEvent event(static_cast<float>(xOffset), static_cast<float>(yOffset));
    props->eventCallback(event);
  });

  glfwSetCursorPosCallback(this->windowHandle, [] (GLFWwindow* window, double xPos, double yPos) {
    WindowProps* props =
      reinterpret_cast<WindowProps*>(glfwGetWindowUserPointer(window)); 
    MouseMovedEvent event(static_cast<float>(xPos), static_cast<float>(yPos));
    props->eventCallback(event);
  });
}
```

Sets all window event callbacks where ALink's event are raised.



