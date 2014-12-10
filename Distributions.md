How to track uniform distribution in polar coordinates?

## 4 OPTIONS:
1. [[modify the source code]] of SixTrack in order to have it slice the conf space with a 
new_amp_delta=sqrt(current_amp_delta)

2. [[fort.13]] 

3. SixTrack 2 particles by 2 particles

4. BNLelens

L'opzione 2 sembra funzionare piuttosto bene!


### Uniform Distribution of points in a circle

I need to generate a uniformly random point within a circle of radius R.

I realize that by just picking a uniformly random angle in the interval [0 ... 2π), and uniformly random radius in the interval (0 ... R) I would end up with more points towards the center, since for two given radii, the points in the smaller radius will be closer to each other than for the points in the larger radius.

Let's approach this like Archimedes would have.

How can we generate a point uniformly in a triangle ABC, where |AB|=|BC|? Let's make this easier by extending to a parallelogram ABCD. It's easy to generate points uniformly in ABCD. We uniformly pick a random point X on AB and Y on BC and choose Z such that XBYZ is a parallelogram. To get a uniformly chosen point in the original triangle we just fold any points that appear in ADC back down to ABC along AC.

Now consider a circle. In the limit we can think of it as infinitely many isoceles triangles ABC with B at the origin and A and C on the circumference vanishingly close to each other. We can pick one of these triangles simply by picking an angle theta. So we now need to generate a distance from the center by picking a point in the sliver ABC. Again, extend to ABCD, where D is now twice the radius from the circle center.

Picking a random point in ABCD is easy using the above method. Pick a random point on AB. Uniformly pick a random point on BC. Ie. pick a pair of random numbers x and y uniformly on [0,R] giving distances from the center. Our triangle is a thin sliver so AB and BC are essentially parallel. So the point Z is simply a distance x+y from the origin. If x+y>R we fold back down.

Here's the complete algorithm for R=1. I hope you agree it's pretty simple. It uses trig, but you can give a guarantee on how long it'll take, and how many random() calls it needs, unlike rejection sampling.

`t = 2*pi*random()`
`u = random()+random()`
`r = if u>1 then 2-u else u`
`[r*cos(t), r*sin(t)]`

### Annulus Uniform Distribution

[http://stackoverflow.com/questions/9048095/create-random-number-within-an-annulus/9048443#9048443](StackOverflow discussion)

### Sphere Picking
A simple way to randomly (uniform) distribute points on sphere is called the "hypercube rejection method". 
To apply this to a unit cube at the origin, choose coordinates (x,y,z) each uniformly distributed on the interval [-1,1]. 
If the length of this vector is greater than 1 then reject it, 
otherwise normalise it and use it as a sample.

[Sphere Point Picking](http://mathworld.wolfram.com/SpherePointPicking.html)

###Disk point picking

[Disk Point Picking](http://mathworld.wolfram.com/DiskPointPicking.html)

`import matplotlib.pyplot as plt`

`import numpy as np`

`rad = 10 #disk radius`

`num = 1000`

`t = 2*np.pi*np.random.uniform(0.0,1.0,num)`

`r = rat*np.sqrt(np.random.uniform(0.0,1.0,num))`

`x = r*np.cos(t)`

`y = r*np.sin(t)`

`plt.figure()`

`plt.plot(x,y,'.')`