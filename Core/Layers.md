### Layers

ALink uses layer system based on Hazel with one little change.


##### Layer abstract class 
``` C++
class Layer {
 public:
  explicit Layer(const std::string& name = "Layer") 
    : debugName(name) {}
  virtual ~Layer() {}

  virtual void OnAttach() {}
  virtual void OnDetach() {}
  virtual void OnUpdate() {}
  virtual void OnEvent(Event& event) {}

  inline const std::string GetName() const { return debugName; }
 private:
  std::string debugName;
};
```


##### Layerstack
The data storage for layers is std::list because inserting and deleting elements at the middle is much faster than in std::vector and we don't really need access to random element.

There are layers and overlays.
Overlays are always stored higher than layers, it's useful for rendering GUI components.
It works like that - layers are inserted at lastLayerPosition which is incremented when every layer is added. While the overlays are inserted always at back of the list.
``` C++
using LayerStackDataStorage = std::list<Layer*>;

class LayerStack {
 public:
  LayerStack();
  ~LayerStack();
  void AddLayer(Layer* layer);
  void AddOverlay(Layer* overlay);
  void DeleteLayer(Layer* layer);
  void DeleteOverlay(Layer* overlay);
  LayerStackDataStorage::iterator begin() { return layers.begin(); }
  LayerStackDataStorage::iterator end() { return layers.end(); }
  LayerStackDataStorage::reverse_iterator rbegin() { return layers.rbegin(); }
  LayerStackDataStorage::reverse_iterator rend() { return layers.rend(); }

 private:
  LayerStackDataStorage layers;
  LayerStackDataStorage::iterator lastLayerPosition;
};
```


##### AddLayer vs AddOverlay
``` C++ 
void LayerStack::AddLayer(Layer* layer) {
  this->lastLayerPosition =
      this->layers.emplace(this->lastLayerPosition, layer);
  this->layerLastPosition++;
}

void LayerStack::AddOverlay(Layer* overlay) {
  this->layers.emplace_back(overlay);
}
```

##### DeleteLayer vs DeleteOverlay

``` C++
void LayerStack::DeleteLayer(Layer* layer) {
  auto position = std::find(this->layers.begin(), this->layers.end(), layer);
  if (position != layers.end()) {
    this->layers.erase(position);
    this->lastLayerPosition--;
  }
}

void LayerStack::DeleteOverlay(Layer* overlay) {
  auto position = std::find(this->layers.begin(), this->layers.end(), overlay);
  if (position != layers.end()) this->layers.erase(position);
}
```

##### Layers are owned and deleted by layerstack
``` C++
LayerStack::~LayerStack() {
  for (Layer* layer : this->layers) delete layer;
}
```



