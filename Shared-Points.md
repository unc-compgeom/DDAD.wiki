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

geometric objects are composed of shared points. in general, no one object takes ownership of destroying the points - instead they will be destroyed when the shared pointer's reference count drops to zero. points are the basic unit of visualization. we share points such that we can ensure uniqueness. sharing points comes at the cost of loss of locality. could fix this with a point pool/custom allocator (issue). this way we can build multiple combinatorial objects from the same set of points. each point is given a unique ID by the visualizer when you register it with `SigRegisterPoint2`. these uid's are used to identify combinatorial groupings of points such as segments and triangles. this can cause issues with directed vs undirected line segments (issue). currently, most geometric objects use rational shared points since this eases development (rationals are a superset of integers and floating point numbers). shared points are paired with an approximate point when they are registered. the approximate point observes the rational point for signals. the rational point may signal that it's coordinates have changed `SigPositionChanged`. since we may need to update a large number of coordinates at once, signaling a change in coordinates does not regenerate the VBO, instead you must use `SigUpdate`