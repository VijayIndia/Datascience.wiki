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
