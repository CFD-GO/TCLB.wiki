
Conventional names:
```c
#define m00 f1
#define m10 f2
#define m01 f3
#define m20 f4
#define m02 f5
```
Moment transform:
```c
m00 = m20 + m10 + m00; m10 = -m20 + m10; m20 = m10 + m20*2.; 
m00 = m02 + m01 + m00; m01 = -m02 + m01; m02 = m01 + m02*2.; 

```
Cumulant calculation:
```c
0 = 0;
c10 = m10/m00;
c20 = ( -c10*m10 + m20 )/m00;
c01 = m01/m00;
c02 = ( -c01*m01 + m02 )/m00;

```
Moments from cumulants:
```c
m00 = m00;
m10 = c10*m00;
m20 = c20*m00 + c10*m10;
m01 = c01*m00;
m02 = c02*m00 + c01*m01;

```
Reverse moment transform:
```c
m00 = -m20 + m00; m10 = ( m20 + m10 )/2.; m20 = m20 - m10; 
m00 = -m02 + m00; m01 = ( m02 + m01 )/2.; m02 = m02 - m01; 

```
