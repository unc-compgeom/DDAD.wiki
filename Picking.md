##### The Problem

Picking is the process of selecting the foremost object in a view that lies under a user's mouse click. In our case, we are given an input mouse click from either the orthographic or perspective views, and must choose from among the [[scene objects]]. 

##### Possible Solutions

One solution is coloring each object a unique color, rendering a frame, and using the final pixel color to determine which object to select. OpenGL provides a picking mode that does this. 

Another solution is to generate a 3D world-space ray from the mouse click and intersect this ray with scene objects to determine which object it intersects first. 

##### Our Solution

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

![Picking drawing](http://freemancw.com/junk/picking.jpg)