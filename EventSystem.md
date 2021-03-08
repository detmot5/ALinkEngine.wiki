### Event system

Event System is mostly based on The Cherno's Hazel Event system
> https://github.com/TheCherno/Hazel


There are few types of events in ALink
  * Application Events
    * WindowResizeEvent
    * WindowCloseEvent
  * Mouse Events
    * MouseButtonPressedEvent
    * MouseButtonReleasedEvent
    * MouseScrolledEvent
    * MouseMovedEvent
  * Key Events
    * KeyPressedEvent
    * KeyReleasedEvent
    * KeyTypedEvent

If such part of code want to receive events, a  
```C++ 
  void OnEvent(Event& event); 
```
callback should be defined.

> It can be a regular C-style function or a memmber function.

To pass member funtion is has to be bound using provided macro
``` C++
 this->window->SetEventCallback(
      ALINK_BIND_EVENT_CALLBACK(ALinkApplication::OnEvent));
```


#### Dispaching particular events

ALink provides an EventDispatcher class with Dispatch function.
The template argument is an Event Type class and regular argument is callback which should be called when an Event occurs

``` C++
void ALinkApplication::OnEvent(Event& event) {
  EventDispatcher dispacher(event);
  dispacher.Dispatch<WindowCloseEvent>(
      ALINK_BIND_EVENT_CALLBACK(ALinkApplication::OnWindowCloseEvent));

  ALINK_LOG_INFO(event.ToString().c_str());
}
// Application shutdown
bool ALinkApplication::OnWindowCloseEvent(WindowCloseEvent& event) {
  this->isRunning = false;
  return true;
}

```
In this example WindowCloseEvent is defined. All window and input events are handled by glfw as below.

``` C++
  glfwSetWindowCloseCallback(this->windowHandle, [](GLFWwindow* window) {
    WindowProps* props =
        reinterpret_cast<WindowProps*>(glfwGetWindowUserPointer(window));
    WindowCloseEvent event;
    props->eventCallback(event);
  });
```








