# i)Why Linear Algebra:

Linear Algebra can be represented in geometric form , so its easy to Visualize what we are doing.For EX: We can represent 2d,3d in geomentric forms , but dimensions greater than that can't be visually imagined ,but will still follow the same rules as 2d,3d.

For Ex: Its represented for 2d (feature1, feature2 are seperated by line)
 
<img width="583" height="407" alt="Screenshot 2026-10-18 at 1 27 13 PM" src="https://github.com/user-attachments/assets/008c6fd0-d330-479a-8fe1-bb692ce707af" />

Its represented for 3d (feature1, feature2 are seperated by plane)
 
<img width="525" height="519" alt="Screenshot 2026-10-18 at 1 27 50 PM" src="https://github.com/user-attachments/assets/02b5a749-c129-493f-90ac-93181414c753" />


# ii)Distance from Origin to Pt:

<img width="529" height="420" alt="Screenshot 2026-10-18 at 12 58 51 PM" src="https://github.com/user-attachments/assets/6fb94c8a-0f1c-4d95-a801-77399f3d700f" />

we use Pythogoras formulae to calculate the distance from Origin to Pt

$d = \sqrt{a^2 + b^2}$ // This is for 2 dimension<br>
$d = \sqrt{a^2 + b^2 + c^2}$ // This is for 3 dimension<br>
$d = \sqrt{a1^2 + a2^2 + a3^2 + a^n}$ // This is for n dimension<br>

# iii)Distance between 2 Pts : 
 
<img width="575" height="337" alt="Screenshot 2026-10-18 at 1 06 09 PM" src="https://github.com/user-attachments/assets/1d1b1dd4-a8e9-4bc9-9af6-2b7e4ea1dd78" />

we use Pythogoras formulae to calculate the distance from Pt1 to Pt2

$d = \sqrt{(a1-b1)^2 + (a2-b2)^2}$ // This is for 2 dimension<br>
$d = \sqrt{(a1-b1)^2 + (a2-b2)^2 + (a3-b3)^2}$ // This is for 3 dimension<br>
$d = \sqrt{(a1-b1)^2 + (a2-b2)^2 + (a3-b3)^2 + (an-bn)^2 }$ or $$d_{pq} = \sqrt{\sum_{i=1}^{n} (a_i - b_i)^2}$$// This is for n dimension<br>

# Projection of a on b:

"d" in the below diagram is the Projection of a on b <br>

$$ d = \frac{\mathbf{a} \cdot \mathbf{b}}{\lVert \mathbf{b} \rVert} $$ <br>

<img width="533" height="361" alt="Screenshot 2026-10-18 at 4 54 35 PM" src="https://github.com/user-attachments/assets/619bc99f-3fce-4b2e-9e3d-3e23a9fa5279" />

# Calculation : 

d = ||a||  cos $\theta$  ---> Equation1 // Derived from Right angle trignomentry based on the above image<br> 

$$ \cos\theta = \frac{\text{adjacent}}{\text{hypotenuse}} = \frac{d}{\|a\|} $$ <br>

As we know a.b =  ||a|| ||b|| $\cos\theta$ ---> Equation2 // Derived from Vector Dot Multiplication in Coordinated Geomentry<br>
||a|| $\cos\theta$ = a.b / ||b|| ---> Based on Equation1 and Equation2  <br> 
so d  = a.b / ||b||

# Unit Vector : 

$\hat{\mathbf{a}} = \frac{\mathbf{a}}{\lVert \mathbf{a} \rVert}$ <br>
$$\|\hat{a}\| = \left\|\frac{1}{\|a\|}\, a\right\| = \frac{1}{\|a\|}\,\|a\| = 1$$ <br>
Always $$\lVert\hat{\mathbf{a}}\rVert$$ = 1<br>
Note : $$\lVert\hat{\mathbf{a}}\rVert$$ has the same direction as a <br>

Ex: a = [3, 4] <br>
||a|| = $\sqrt{3^2 + 4^2}$ = 5 <br>
$$\hat{\mathbf{a}} = \frac{\mathbf{a}}{\lVert \mathbf{a} \rVert}$$ = (3/5 , 4/5) => (0.6,0.8)<br>
$$\lVert\hat{\mathbf{a}}\rVert$$ = $\sqrt{0.6^2 + 0.8^2}$ = 1<br>

<img width="523" height="354" alt="Screenshot 2026-10-28 at 10 56 37 PM" src="https://github.com/user-attachments/assets/efa969aa-2e22-4e62-b781-6e0ac3f5fef3" />


# Line,Plane,HyperPlane : 

For 2d line can be represented as y=mx+c ,<br> 
the above can also be represented in General format of Line as ax+by+c=0 <br>

when we extend the above formulae to n dimensions , instead of representing x,y , we represent as x1,x2  as ax1+bx2+c=0 <br>
Also we will represent constants to n dimensions , instead of a,b,c ,we represent it as w1x1+w2x2+w0=0<br>

Overall
For 2d, its "line" its original formaulae y=mx+c, its represented as ax1+bx2+c=0<br> 
For 3d, its "plane" its original formaulae is ax+by+cz=0 , its represented as w1x1+w2x2+w3x3+w0=0<br>
For nd, its "hyperplane" its original formulae is w1x1+w2x2+w3x3+wnxn+w0=0 , <br>
its represented as $\displaystyle \prod_{i=1}^{n} x_i$ = w0 + $\sum_{i=1}$ $w_i x_i$ = $w_0 + \mathbf{w}^T \mathbf{x}$ <br> 

# Line,Plane,HyperPlane when it passes through origin (0,0),then c=0 : 

<img width="850" height="432" alt="Screenshot 2026-10-30 at 8 34 27 PM" src="https://github.com/user-attachments/assets/0c146d7b-9d34-4a1e-9448-012af77d365a" />

Proof of why 2d(Line) when it passes through origin(0,0) w0(c) becomes 0,

General 2d formulae is w1x1+w2x2+w0 = 0 <br>
x2=-(w1x1/w2)-(w0/w2)<br>
Now according to the above image, if line passes through (0,0) , m actually becomes 0 <br>

For 2d, its "line" its original formaulae y=mx+c, its represented as ax1+bx2=0<br> 
For 3d, its "plane" its original formaulae is ax+by+cz=0 , its represented as w1x1+w2x2+w3x3=0<br>
For nd, its "hyperplane" its original formulae is w1x1+w2x2+w3z3+wnzn=0 , its represented as $\sum_{i=1}$ $w_i x_i$  = $\mathbf{w}^T \mathbf{x}$ <br>
so overall its represented as $\displaystyle \prod_{i=1}^{n} x_i$ = w0 + $\sum_{i=1}$ $w_i x_i$ = \mathbf{w}^T \mathbf{x}$ <br> 
<br> 



