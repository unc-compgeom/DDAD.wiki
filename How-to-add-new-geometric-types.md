This page covers how to add new geometric types to the DDAD workbench.

1. Create a new header and implementation file under the geometry library folder. See [[folder structure]]. File names are in lower case with underscores between words (e.g. `geometry/my_geometric_type.h`.) Smaller, closely related items should be placed in the same file to avoid proliferation of tiny fragment files (e.g. polyline and polygon types are both placed into files named `polygon.h/polygon.cpp`.) See the [[coding guidelines]] for more detail on naming conventions.
1. Define the interface of your new geometric type. You may use the template provided below. Importantly, you must inherit from `Visual::Geometry`.
1. Provide implementations of the default constructor, copy constructor, and destructor. The copy constructor is important to implement if you plan on returning a copy of your type out of functions, e.g. `Melkman` returns a `Polygon_2r`. In this case, you may experience double-destruction of your visualization primitives if you have not implemented the copy constructor.
1. Implement your geometric type as you normally would.
1. Augment methods on the type with visual signals to reflect the state of the object. For example, adding a point to a polyline looks like:
    ```C++
    void Polyline_2r::push_back(SharedPoint_2r v) {
        vertices_.push_back(v);

        SigRegisterPoint_2r(*v);
        SigPushVisualPoint_2r(*v, Visual::Point(mat_vertex_, z_order_));

        if (vertices_.size() > 1) {
            SigPushVisualSegment_2r(Segment_2r(back(1), back(0)),
                                    Visual::Segment(mat_edge_));
        }
    }
    ```