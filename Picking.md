![No, not this kind of picking](http://cs.unc.edu/~freeman/DDAD/media/picking.png)

##### The Problem

Picking is the process of selecting the foremost object in a view that lies under a user's mouse click. In our case, we are given an input mouse click from either the orthographic or perspective views, and must choose from among the [[scene objects]]. 

##### Possible Solutions

1. Color each object a unique color, render a frame, and use the final pixel color to determine which object to select. OpenGL provides a picking mode that does this. 
2. Generate a 3D world-space ray from the mouse click and intersect this ray with scene objects to determine which object it intersects first. 

##### Our Solution

We chose method #2 because it was more straightforward to get working than #1 and probably more efficient. In particular, we take click events from the orthographic and perspective views and convert them into a 3D worldspace ray. We iterate over all [[scene objects]] (there is no hierarchical acceleration structure) and produce `Ray_3rSceneObject` intersection objects. These objects are quite simple:

```C++
namespace Intersection {

class Ray_3rSceneObject {
public:
    Ray_3rSceneObject();
    Ray_3rSceneObject(bool empty, const rational& time);

    bool empty() const;
    const rational& time();

private:
    bool empty_;
    rational time_;
};

}
```

We hill climb over the intersection times to determine which object intersected first.

##### Selecting and Deselecting

The `Select` method should usually just highlight the object's edges and vertices with the global selection color (for the moment, methods all just use `Visual::Color::SKYBLUE`, see [this](../issues/3) issue.) Here is an example `Select` implementation from `ScenePolyline_2r`:

```C++
void Select() override {
    LOG(DEBUG) << "selecting polyline.";

    Visual::Material selected_mat;
    selected_mat.set_ambient(Visual::Color::SKYBLUE);

    SharedPoint_2r last_vertex;
    for (auto vertex : model_polyline_.vertices()) {
        SigPushVisualPoint_2r(*vertex, Visual::Point(selected_mat, 
            model_polyline_.z_order()));

        if (last_vertex) {
            SigPushVisualSegment_2r(Segment_2r(last_vertex, vertex),
                                    Visual::Segment(selected_mat));
        }

        last_vertex = vertex;
    }
}
```
