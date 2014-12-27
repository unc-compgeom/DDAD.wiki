##### The Problem

Rendering transparent surfaces is not as easy as one might imagine. Most ways of compositing layers of translucent pixels on top of one another show _order-dependency_, meaning that the order that surfaces are rendered can affect the final pixel color.  This problem arises because the terms in the blending equation are not commutative, so different orders of compositing result in different pixel colors. 

##### Possible Solutions

There are a number of techniques to achieve _order-independent transparency_ (OIT), since a seminal paper in the 1980s; techniques include [A buffers](http://dl.acm.org/citation.cfm?id=808585), [depth peeling](https://developer.nvidia.com/content/interactive-order-independent-transparency), [dual depth peeling](http://developer.download.nvidia.com/SDK/10/opengl/src/dual_depth_peeling/doc/DualDepthPeeling.pdf), and others. Hardware
manufacturers are moving toward providing special hardware to solve OIT quickly for real-time rendering
applications.

OIT techniques may be categorized into exact and approximate methods. The ground truth is the industry-accepted OVER operator. Examples of approximate techniques include McGuire's [weighted, blended OIT](http://jcgt.org/published/0002/02/09/).

##### Our Solution

The workbench does not currently have a full implementation of OIT available (see [this](../issues/4) issue.) However, the main framework is in place. Most OIT techniques require a separation between opaque and transparent geometry. The visual interface supports transparent materials, and when we generate vertex buffers to send to OpenGL for rendering, opaque and transparent vertices are segregated into different buffers. This means that it is easy to render opaque objects before transparent ones.

