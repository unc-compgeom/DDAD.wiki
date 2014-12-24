The geometry library defines a number of intersection types that represent the intersection between two objects. It makes sense to create full types for intersections because there is often quite a bit of information to capture (is the intersection empty, a point, a line segment, a ray? when did the intersection occur?). Perhaps more interestingly, intersection types nicely align the C++ concept of constructors with our geometric concept of a construction. The inspiration for this design is David Eberly's [geometric tools](http://www.geometrictools.com/Source/Intersection2D.html).

Intersection types are placed in the `Intersection` namespace and follow a naming convention: simply repeat the names of the two types being intersected. The `Line_2rLine_2r` type is a good example:

```C++
namespace Intersection {

/*!
 * @brief Represents the intersection of two 2D lines.
 *
 * Maintains raw pointers to the two lines, and is not responsible for deleting
 * these lines. This class does not modify the lines. Users of this class are
 * responsible for ensuring that the pointers remain valid during an instance's
 * lifetime.
 *
 * The intersection, like most points, is canonically allocated on the heap.
 */
class Line_2rLine_2r {
public:


    enum Type {
        INTERSECTION_EMPTY,
        INTERSECTION_POINT,
        INTERSECTION_COINCIDENT
    };

    Line_2rLine_2r();
    Line_2rLine_2r(const Line_2r* line_imp, const Line_2r* line_par);

    void Update();

    const Point_2r& intersection() const;
    const Type type() const;
    const rational& time() const;
    SharedPoint_2r intersection_sptr();

private:
    const Line_2r* line_imp_;
    const Line_2r* line_par_;

    SharedPoint_2r intersection_;
    Type type_;
    rational time_;
};

}
```