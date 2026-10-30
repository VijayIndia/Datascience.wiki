# Basics: 
i)Scalar means 0d (1 row , 1 col) - Only 1 element <br>
ii)Vector means either row or column is 1d<br>
&nbsp;&nbsp;&nbsp;&nbsp;Ex: Row Vector    -  (1 row , n col) or<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    Column Vector -  (n row , 1 col)<br>

# Vector Addition:
Given $$\mathbf{a} = [a_1, a_2, \dots, a_n]$$, $$\mathbf{b} = [b_1, b_2, \dots, b_n]$$<br>
$$\mathbf{c} = \mathbf{a} + \mathbf{b} = [a_1 + b_1,\ a_2 + b_2,\ \dots,\ a_n + b_n]$$

# Vector Multiplication: 
 Vector Multiplication we use is called as `Dot Multiplication` , its represented as angle between points(costheta) <br>
&nbsp;&nbsp;&nbsp;&nbsp;a = [a1,a2,a3,....an], a is of shape(1,n)<br>
&nbsp;&nbsp;&nbsp;&nbsp;b = [b1,b2,b3,....bn], b is of shape(1,n)<br>
&nbsp;&nbsp;&nbsp;&nbsp;a.b = [(a1*b1)+(a2*b2)+(a3*b3)+(a4*b4)....(an*bn)] = $$\mathbf \sum_{i=1}^{n} a_i b_i$$ <br>
&nbsp;&nbsp;&nbsp;&nbsp;it internally works in this way $$\mathbf{a} \cdot \mathbf{b} = \mathbf{a}^Tb$$<br>
&nbsp;&nbsp;&nbsp;&nbsp;a.b = a is of shape (n,1) * b is of shape (1,n) // a is Transposed from (1,n) to (n,1)<br>

# Vector Multiplication in Coordinated geometric representation: 

In a Vector we represent the dimensions in either row or column vector.Ex: Lets consider a row vector a=[a1,a2] ,if we represent in x-y graph axis ,It will be represented at the point (a1,a2), x axis=a1,y axis=a2 <br>

a.b =>  ||a|| ||b|| $\cos\theta$ ----> Main Equation1 New formula from this Coordinated geomentry representation,<br> where<br> &nbsp;&nbsp;&nbsp;&nbsp;||a|| is length of a (distance from origin),<br> &nbsp;&nbsp;&nbsp;&nbsp;||b|| is length of b (distance from origin)<br>
&nbsp;&nbsp;&nbsp;&nbsp; $$\theta = \cos^{-1}\left\lbrace \frac{a_1 b_1 + a_2 b_2}{\lVert \mathbf{a} \rVert \ \lVert \mathbf{b} \rVert} \right\rbrace$$<br>
a.b => a1b1+a2b2 -----> Equation2 Dot Product formula <br>
||a||= $\sqrt{a1^2 + a2^2}$ ---> Equation3 // we already know this from distance from origin<br>
$$\theta = \cos^{-1}\left\lbrace \frac{a_1 b_1 + a_2 b_2}{\sqrt{a_1^2 + a_2^2}\,\sqrt{b_1^2 + b_2^2}} \right\rbrace$$<br>
when $\theta$ = 90, then cos90 = 0 , a.b = 0 ,<br>
when a.a = ||a||^2<br><br>
a.b representation<br>
<img width="613" height="451" alt="Screenshot 2026-10-18 at 4 16 16 PM" src="https://github.com/user-attachments/assets/18d97a87-54ba-424c-a929-6f72ae051b0a" /><br><br>
a.a Representation:<br>
<img width="387" height="264" alt="Screenshot 2026-10-30 at 8 35 21 AM" src="https://github.com/user-attachments/assets/d100baa9-733f-425d-92ce-3f6e279cfe31" />

