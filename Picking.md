![Picking drawing](http://freemancw.com/junk/picking.jpg)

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