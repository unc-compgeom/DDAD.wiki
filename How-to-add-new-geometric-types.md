This page covers how to add new geometric types to the DDAD workbench.

1. Create a new header and implementation file under the geometry library folder.
1. Define the interface of your new geometric type. You may use the template provided below. Importantly, you must inherit from Visual::Geometry.
1. Provide implementations of the default constructor, copy constructor, and destructor. The copy constructor is important to implement if you plan on returning a copy of your type out of functions, e.g. Melkman returns a Polygon_2r. In this case, you may experience double-destruction of your visualization primitives if you have not implemented the copy constructor.