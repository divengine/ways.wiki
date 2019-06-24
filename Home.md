# Div PHP Ways 1.2 Documentation

A "way" is different to a "route". We need a path for found 
a specific resource, but we need a way for do something. 
This library follow this concept when implements the 
routing and control of PHP application.

With Div Ways you should think more about "control points" 
than on controllers of an MVC pattern. Control points are 
activated when they are needed, ie on demand, depending on 
the definition you have made.

On other platforms it is common to define all routes to 
the drivers in the same file and once. In Div Ways this 
is not an obligation. As you can see in the examples, 
you can have an initial control point and depending on 
the URL go to another control point X where routes are 
defined, so that the path is formed on demand, thus 
improving performance of its application. The structure 
of a URL may suggest that Div Ways allows a hierarchical 
structure of contorl points, but it does not, it can 
create a whole graph structure.

![div ways MVC](https://github.com/divengine/resources/raw/master/div-ways/cards/div-ways-mvc-sample.png)

In addition to this, a control point may require the 
previous execution of another control point. You can also 
implement events or hooks, so you can execute one control 
point before or after another, without the latter knowing 
the existence of the first. These flexibilities are valid 
for example in a plugins architecture.

The control points can interact, and this means, redirect 
the flow to another, call control points directly, exchange 
data and url arguments, handle the output on screen, etc.

Div Ways is not only intended for the web but also for 
command line applications. Div Ways is implemented in a 
single class, in a single file. This allows quick start-up
and easy adaptation with other platforms.
