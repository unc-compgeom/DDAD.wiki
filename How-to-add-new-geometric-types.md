This page covers how to add new geometric types to the DDAD workbench.

1. Create a new header and implementation file under the geometry library folder. See [[folder structure]]. File names are in lower case with underscores between words (e.g. `geometry/my_geometric_type.h`.) Smaller, closely related items should be placed in the same file to avoid proliferation of tiny fragment files (e.g. polyline and polygon types are both placed into files named `polygon.h/polygon.cpp`.) See the [[coding guidelines]] for more detail on naming conventions.
1. Define the interface of your new geometric type. You may use the template provided below or look to existing geometric types for guidance. Importantly, you must inherit from `Visual::Geometry`. Some things you should notice about the template:
  * All files start with the [[license]]. 
  * Next is a short one-liner describing the file that uses the [Doxygen](http://www.stack.nl/~dimitri/doxygen/) tag `@brief`. 
  * All header files use [include guards](http://en.wikipedia.org/wiki/Include_guard). Include guards in the geometry project are prefixed with `GE_` and workbench include guards are prefixed with `WB_`. Next, add the name of your file in uppercase. All guards end with `_H`. 
  * All files include `common.h` which includes system utilities and logging. Visual types include `visual.h` which defines the visual geometry interfaces.
  * Geometric types are suffixed with their dimension and the underlying arithmetic type. For example:
     * `2f` = 2 dimensional single-precision floating-point
     * `2d` = 2 dimensional double-precision floating-point
     * `2i` = 2 dimensional integer
     * `3r` = 3 dimensional rational

  ```C++
  /*
   * This file is part of DDAD.
   *
   * DDAD is free software: you can redistribute it and/or modify it under
   * the terms of the GNU General Public License as published by the Free
   * Software Foundation, either version 3 of the License, or (at your option)
   * any later version.
   *
   * DDAD is distributed in the hope that it will be useful, but WITHOUT
   * ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or
   * FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for
   * more details. You should have received a copy of the GNU General Public
   * License along with DDAD. If not, see <http://www.gnu.org/licenses/>.
   */

  /*!
   * @brief Short, high-level description of your file.
   */
 
  #ifndef GE_MY_GEOMETRIC_TYPE_H
  #define GE_MY_GEOMETRIC_TYPE_H
 
  #include "common.h"
  #include "visual.h"

  namespace DDAD {

  class MyGeometricType_2r : public Visual::Geometry {
  public:
      MyGeometricType_2r();
      MyGeometricType_2r(const MyGeometricType_2r& copy);
      ~MyGeometricType_2r();
  }

  } // namespace DDAD

  #endif // GE_MY_GEOMETRIC_TYPE_H
  ```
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

1. Define a scene object type in `workbench/scene.h` that corresponds to your geometric type. You may use the following template:

  ```C++
  class SceneMyGeometricType_2 : public ISceneObject, public Visual::Geometry {
  public:
      SceneMyGeometricType_2() {
          model_my_geometric_type_.AddObserver(this);
      }

      ~SceneMyGeometricType_2() {}

      void Select() override {}
      void Deselect() override {}
      Intersection::Ray_3rSceneObject intersect(const Ray_3r &ray) override {}
      void UpdateColor(const QColor &color) override {}
      SceneObjectType scene_object_type() const override {
          return SceneObjectType::POLYLINE_2;
      }
      const QString& name() const override {
          return name_;
      }
      void set_name(const QString &name) override {
          name_ = name;
      }
      const MyGeometricType_2r& model_my_geometric_type() const {
          return model_my_geometric_type_;
      }

  private:
      MyGeometricType_2r model_my_geometric_type_;
      QString name_;
  };
  ```