Welcome to the Harmonograph wiki!

A simple, so-called "lateral" harmonograph uses two pendulums to control the movement of a pen relative to a drawing surface. One pendulum moves the pen back and forth along one axis and the other pendulum moves the drawing surface back and forth along a perpendicular axis. By varying the frequency and phase of the pendulums relative to one another, different patterns are created. Even a simple harmonograph as described can create ellipses, spirals, figure eights and other Lissajous figures.

More complex harmonographs incorporate three or more pendulums or linked pendulums together (for example hanging one pendulum off another), or involve rotary motion A harmonograph creates its figures using the movements of damped pendulums. The movement of a damped pendulum is described by the equation

x(t)=A\sin(tf+p)e^{-dt},\,\!
in which f represents frequency, p represent phase, A represent amplitude, d represents damping and t represents time. If that pendulum can move about two axes (in a circular or elliptical shape), due to the principle of superposition, the motion of a rod connected to the bottom of the pendulum along one axes will be described by the equation

x(t)=A_{1}\sin(tf_{1}+p_{1})e^{-d_{1}t}+A_{2}\sin(tf_{2}+p_{2})e^{-d_{2}t}.\,\!
A typical harmonograph has two pendulums that move in such a fashion, and a pen that is moved by two perpendicular rods connected to these pendulums. Therefore the path of the harmonograph figure is described by the parametric equations

x(t)=A_{1}\sin(tf_{1}+p_{1})e^{-d_{1}t}+A_{2}\sin(tf_{2}+p_{2})e^{-d_{2}t},\,\!
y(t)=A_{3}\sin(tf_{3}+p_{3})e^{-d_{3}t}+A_{4}\sin(tf_{4}+p_{4})e^{-d_{4}t}.\,\!
An appropriate computer program can translate those equations into a graph that emulates a harmonograph. Applying the first equation a second time to each equation can emulate a moving piece of paper in which one or more pendulums is mounted on gimbals to allow movement in any direction.
