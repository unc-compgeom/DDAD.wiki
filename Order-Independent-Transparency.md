Rendering transparent surfaces is not as trivial as one might imagine. Specifically, one runs into the problem
of _order-independent transparency_ (OIT), which is the problem of compositing layers of translucent pixels
on top of one another such that the order in which surfaces are rendered does not affect the final pixel color.
This problem arises because the terms in the blending equation are not commutative, so different orders of
compositing result in incorrect pixel colors. There are a number of solutions to this problem. Specifically,
there is a seminal 1980's paper about A buffers, depth peeling, dual depth peeling, and others. Hardware
manufacturers are moving toward providing special hardware to solve OIT quickly for real-time rendering
applications.