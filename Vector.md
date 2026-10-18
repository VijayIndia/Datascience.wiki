# Basics: 
i)Scalar means 0d (1 row , 1 col) - Only 1 element <br>
ii)Vector means either row or column is 1d<br>
&nbsp;&nbsp;&nbsp;&nbsp;Ex: Row Vector    -  (1 row , n col) or<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    Column Vector -  (n row , 1 col)<br>

# Vector Addition:
Given $$\mathbf{a} = [a_1, a_2, \dots, a_n]$$, $$\mathbf{b} = [b_1, b_2, \dots, b_n]$$<br>
$$\mathbf{c} = \mathbf{a} + \mathbf{b} = [a_1 + b_1,\ a_2 + b_2,\ \dots,\ a_n + b_n]$$

# Vector Multiplication: 
 Vector Multiplication we use is called as `Dot Multiplication`<br>
&nbsp;&nbsp;&nbsp;&nbsp;a = [a1,a2,a3,....an], a is of shape(1,n)<br>
&nbsp;&nbsp;&nbsp;&nbsp;b = [b1,b2,b3,....bn], b is of shape(1,n)<br>
&nbsp;&nbsp;&nbsp;&nbsp;a.b = [(a1*b1)+(a2*b2)+(a3*b3)+(a4*b4)....(an*bn)] = $$\mathbf{b} \sum_{i=1}^{n} a_i b_i$$ <br>
&nbsp;&nbsp;&nbsp;&nbsp;it internally works in this way $$\mathbf{a} \cdot \mathbf{b} = \mathbf{a}^Tb$$<br>
&nbsp;&nbsp;&nbsp;&nbsp;a.b = a is of shape (n,1) * b is of shape (1,n) // a is Transposed from (1,n) to (n,1)<br>

# Vector Multiplication in geometric representation: 

a.b => a1b1+a2b2<br>
a.b =>  ||a|| ||b|| $\cos\theta$ <br> where<br> &nbsp;&nbsp;&nbsp;&nbsp;||a|| is length of a (distance from origin),||a||= $\sqrt{a^2 + b^2}$<br> &nbsp;&nbsp;&nbsp;&nbsp;||b|| is length of b (distance from origin)<br>&nbsp;&nbsp;&nbsp;&nbsp; $$\theta = \cos^{-1}\left\lbrace \frac{a_1 b_1 + a_2 b_2}{\lVert \mathbf{a} \rVert \ \lVert \mathbf{b} \rVert} \right\rbrace$$<br>
when $\theta$ = 90, then cos90 = 0 , a.b = 0  <br>
<img width="613" height="451" alt="Screenshot 2026-10-18 at 4 16 16 PM" src="https://github.com/user-attachments/assets/18d97a87-54ba-424c-a929-6f72ae051b0a" />
