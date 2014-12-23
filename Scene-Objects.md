The scene is composed of a collection of scene objects, all of which must implement the `ISceneObject` interface. This interface obligates scene objects to have a name, color, be able to intersect itself with a 3D ray for [[picking]], and define what it means to be selected or deselected.

```C++
struct ISceneObject {
    virtual ~ISceneObject() {}
    virtual void Select() = 0;
    virtual void Deselect() = 0;
    virtual void UpdateColor(const QColor& color) = 0;
    virtual const QString& name() const = 0;
    virtual void set_name(const QString& name) = 0;
    virtual Intersection::Ray_3rSceneObject intersect(const Ray_3r& ray) = 0;
};
```