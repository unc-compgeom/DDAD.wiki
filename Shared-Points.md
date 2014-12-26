The visualization code makes heavy use of the STL's [shared pointer](http://en.cppreference.com/w/cpp/memory/shared_ptr). In particular, the geometry library defines a number of `SharedPoint` types as:

```C++
namespace DDAD {

typedef std::shared_ptr<Point_2i> SharedPoint_2i;
typedef std::shared_ptr<Point_2f> SharedPoint_2f;
typedef std::shared_ptr<Point_2r> SharedPoint_2r;
typedef std::shared_ptr<Point_3i> SharedPoint_3i;
typedef std::shared_ptr<Point_3f> SharedPoint_3f;
typedef std::shared_ptr<Point_3r> SharedPoint_3r;

}
```

You construct new shared points as:

```C++
SharedPoint_2r my_shared_point = std::make_shared<Point_2r>(3, 4);
```

Points are the basic unit of visualization and geometric objects are composed of shared points. We share points such that we can ensure uniqueness. This way we can build multiple combinatorial objects from the same set of points. In general, no one object takes ownership of destroying the points - instead they will be destroyed when the shared pointer's reference count drops to zero.   

Each point is given a unique ID (UID) by the visualizer when you register it with `SigRegisterPoint2`. These UID's are used to identify combinatorial groupings of points such as segments and triangles. This causes an [issue](https://github.com/unc-compgeom/DDAD/issues/12) with directed vs. undirected line segments. Currently, most geometric objects use rational shared points since this allows for rapid development (rationals are a superset of integers and floating point numbers). 

Shared points are paired with an approximate point when they are registered. The approximate point observes the rational point for signals. The rational point may signal that its coordinates have changed with `SigPositionChanged`. Since we may need to update a large number of coordinates at once, signaling a change in coordinates does not regenerate the VBO, instead you must use `SigUpdate`.

Of course, naively sharing points comes at the cost of loss of locality. For now, our data sets are small enough to get away with it, but in the future we plan to fix this [issue](https://github.com/unc-compgeom/DDAD/issues/11) with a point pool/custom allocator. 