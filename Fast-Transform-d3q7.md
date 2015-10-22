
Conventional names:
```c
#define m000 f1
#define m100 f2
#define m200 f3
#define m010 f4
#define m020 f5
#define m001 f6
#define m002 f7
```
Moment transform:
```c
m000 = m200 + m100 + m000; m100 = -m200 + m100; m200 = m100 + m200*2.; 
m000 = m020 + m010 + m000; m010 = -m020 + m010; m020 = m010 + m020*2.; 
m000 = m002 + m001 + m000; m001 = -m002 + m001; m002 = m001 + m002*2.; 

```
Cumulant calculation:
```c
0 = 0;
c100 = m100/m000;
c200 = ( -c100*m100 + m200 )/m000;
c010 = m010/m000;
c020 = ( -c010*m010 + m020 )/m000;
c001 = m001/m000;
c002 = ( -c001*m001 + m002 )/m000;

```
Moments from cumulants:
```c
m000 = m000;
m100 = c100*m000;
m200 = c200*m000 + c100*m100;
m010 = c010*m000;
m020 = c020*m000 + c010*m010;
m001 = c001*m000;
m002 = c002*m000 + c001*m001;

```
Reverse moment transform:
```c
m000 = -m200 + m000; m100 = ( m200 + m100 )/2.; m200 = m200 - m100; 
m000 = -m020 + m000; m010 = ( m020 + m010 )/2.; m020 = m020 - m010; 
m000 = -m002 + m000; m001 = ( m002 + m001 )/2.; m002 = m002 - m001; 

```
