Rendering transparent surfaces is not as easy as one might imagine. Most ways of compositing layers of translucent pixels on top of one another show _order-dependency_, meaning that the order that surfaces are rendered can affect the final pixel color.  This problem arises because the terms in the blending equation are not commutative, so different orders of compositing result in different pixel colors. 

There are a number of techniques to achieve _order-independent transparency_ (OIT), since a seminal paper in the 1980s; techniques include A buffers, depth peeling, dual depth peeling, and others. Hardware
manufacturers are moving toward providing special hardware to solve OIT quickly for real-time rendering
applications.