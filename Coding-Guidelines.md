Many organizations and individuals have taken the time to author style guidelines for the C++ language. A thorough style document is an undertaking in its own right; they may span many pages and include detailed rules, exceptions, and justifications for both. For this project, it made sense to leverage the work of others by adopting and customizing an existing set of guidelines. [Google's C++ style guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.html).

**It is very important that contributors pay attention to coding style so that we can keep the code uniform, clean, and easy to read.**

Some highlights:

* Strictly adhere to 80-char line widths.
* Use lowercase, underscore separated variable names instead of camelCase.
* Private member variables should be suffixed with an underscore: `my_member_var_`.

Some important additions or exceptions:

* Geometric types are suffixed with their dimension and underlying arithmetic type.
  * `f` = single-precision floating-point
  * `d` = double-precision floating-point
  * `i` = MPIR integer
  * `r` = MPIR rational