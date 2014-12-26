This page covers how to add new geometric types to the DDAD workbench.

1. Create a new header and implementation file under the geometry library folder. See [[folder structure]]. File names are in lower case with underscores between words (e.g. `geometry/my_geometric_type.h`.) Smaller, closely related items should be placed in the same file to avoid proliferation of tiny fragment files (e.g. polyline and polygon types are both placed into files named `polygon.h/polygon.cpp`.) See the [[coding guidelines]] for more detail on naming conventions.
1. Define the interface of your new geometric type. You may use the template provided below or look to existing geometric types for guidance. Importantly, you must inherit from `Visual::Geometry`. Some things you should notice about the template:
  * All files start with the [[license]]. 
  * Next is a short one-liner describing the file that uses the [Doxygen](http://www.stack.nl/~dimitri/doxygen/) tag `@brief`. 
  * All header files use [include guards](http://en.wikipedia.org/wiki/Include_guard). Include guards in the geometry project are prefixed with `GE_` and workbench include guards are prefixed with `WB_`. Next, add the name of your file in uppercase. All guards end with `_H`. 
  * All files include `common.h` which includes system utilities and logging. Visual types include `visual.h` which defines the visual geometry interfaces.
  * Geometric types are suffixed with their dimension and the underlying arithmetic type. For example, `_2f` denotes a 2 dimensional object with single-precision floating-point coordinates. See the [[coding guidelines]] for a full suffix listing.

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
1. Provide implementations of the default constructor, copy constructor, and destructor. The copy constructor is important to implement if you plan on returning a copy of your type from functions, e.g. `Melkman` returns a `Polygon_2r`. If you have not implemented a copy constructor, you may experience double-destruction of returned visualization primitives.
1. Implement your geometric type as you normally would.
1. Augment the type's methods with visual signals to reflect the state of the object. For example, adding a point to a polyline also registers the point so it can be viewed:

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

1. Define a [[scene object|Scene Objects]] type in `workbench/scene.h` that corresponds to your geometric type. You may use the following template:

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
          return SceneObjectType::MY_GEOMETRIC_TYPE_2;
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
1. Implement the `Select`, `Deselect`, and `Intersect` methods so that your object can be selected in the editor. Refer to [[picking]] for more details.
1. Add a button to the Create tab defining ways for the user to create your object. Add the button using Qt Designer by opening `workbench/forms/window_main.ui`. The button should have a human-readable name for your object and an icon representation. Add your button to the `buttonGroup` with `Right-click -> Assign to button group`.
1. Create a custom `MyGeometricObjectCreationMethod` widget. Click on `File -> New File or Project`. You will see the following dialog:

  ![New file for creation method widget](http://cs.unc.edu/~freeman/DDAD/media/gui-creation-method-new-file.png)

1. Implement the `toggle` event handler for the button. Right-click on the button in Qt Designer and choose `Go to slot...` then `toggled(bool)`. This will automatically add the appropriate member functions onto the main window class and navigate you to the implementation stub in `qt_window_main.cpp`. Below is the toggled handler for Polyline_2r objects. Some things to notice:

  * All creation buttons must call `uncheckInputModeButtons()` since creation and input mode buttons are mutually exclusive. 
  * Use a static function variable for the `creation_method` QWidget. The first time the button is `toggled(true)`, we create the widget and we destroy the widget when we are `toggled(false)`. _Be sure to delete the widget to avoid a memory leak._
  * We set the input mode so that click events in the Orthographic Widget will be handled appropriately.

  ```C++
  void MainWindow::on_create_polyline_toggled(bool checked) {
      qDebug() << "on_create_polyline_toggled: " << checked;

      static PolylineCreationMethod *creation_method = nullptr;

      if (checked) {
          ConfigManager::get().set_input_state(InputState::CREATE_POLYLINE);
          uncheckInputModeButtons();

          creation_method = new PolylineCreationMethod();

          QLayoutItem *spacer = ui->create_tab_spacer;
          ui->create->layout()->removeItem(spacer);
          ui->create->layout()->addWidget(creation_method);
          ui->create->layout()->addItem(spacer);

      } else if (creation_method) {
          ui->create->layout()->removeWidget(creation_method);
          delete creation_method;
          creation_method = nullptr;
      }
  }
  ```