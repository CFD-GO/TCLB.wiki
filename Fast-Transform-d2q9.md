
Conventional names:
```c
#define m00 f1
#define m10 f2
#define m01 f3
#define m20 f4
#define m02 f5
#define m11 f6
#define m21 f7
#define m22 f8
#define m12 f9
```
Moment transform:
```c
m00 = m20 + m10 + m00; m10 = -m20 + m10; m20 = m10 + m20*2.; 
m01 = m21 + m11 + m01; m11 = -m21 + m11; m21 = m11 + m21*2.; 
m02 = m22 + m12 + m02; m12 = -m22 + m12; m22 = m12 + m22*2.; 
m00 = m02 + m01 + m00; m01 = -m02 + m01; m02 = m01 + m02*2.; 
m10 = m12 + m11 + m10; m11 = -m12 + m11; m12 = m11 + m12*2.; 
m20 = m22 + m21 + m20; m21 = -m22 + m21; m22 = m21 + m22*2.; 

```
Cumulant calculation:
```c
0 = 0;
c10 = m10/m00;
c20 = ( -c10*m10 + m20 )/m00;
c01 = m01/m00;
c11 = ( -c10*m01 + m11 )/m00;
c21 = ( -c11*m10 - c20*m01 - c10*m11 + m21 )/m00;
c02 = ( -c01*m01 + m02 )/m00;
c12 = ( -c10*m02 + m12 - c11*m01*2. )/m00;
c22 = ( -c12*m10 - c20*m02 - c10*m12 + m22 + ( -c21*m01 - c11*m11 )*2. )/m00;

```
Moments from cumulants:
```c
m00 = m00;
m10 = c10*m00;
m20 = c20*m00 + c10*m10;
m01 = c01*m00;
m11 = c11*m00 + c10*m01;
m21 = c21*m00 + c11*m10 + c20*m01 + c10*m11;
m02 = c02*m00 + c01*m01;
m12 = c12*m00 + c10*m02 + c11*m01*2.;
m22 = c22*m00 + c12*m10 + c20*m02 + c10*m12 + ( c21*m01 + c11*m11 )*2.;

```
Reverse moment transform:
```c
m00 = -m20 + m00; m10 = ( m20 + m10 )/2.; m20 = m20 - m10; 
m01 = -m21 + m01; m11 = ( m21 + m11 )/2.; m21 = m21 - m11; 
m02 = -m22 + m02; m12 = ( m22 + m12 )/2.; m22 = m22 - m12; 
m00 = -m02 + m00; m01 = ( m02 + m01 )/2.; m02 = m02 - m01; 
m10 = -m12 + m10; m11 = ( m12 + m11 )/2.; m12 = m12 - m11; 
m20 = -m22 + m20; m21 = ( m22 + m21 )/2.; m22 = m22 - m21; 

```
