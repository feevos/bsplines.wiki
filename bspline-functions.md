# B-spline functions 

In this short page I describe how one can define and call b-spline functions. A b-spline function $f(x)$ is defined from a set of b-spline basis, $B_i(x)$, and a vector of coefficients, $a_i$, such that: $$f(x) = \sum_{i=0}^n a_i B_i(x)$$, where $n$ is the total number of coefficients. 

Define a b-spline basis object: 
```c++
// Construct a vector of breakpoints. 
vector<double> breakpts {0., .25, .5, .75, 1.};
// Define order of b-spline
int k=5;
// Define bspline basis: 
bspline_basis mybasis(breakpts,k);
```
then, for a given set of coefficients a_i: 
```c++
vector<double> ai;
// Insert some values for ai here: 
for (auto j=0; j < mybasis.get_nbasis(); ++j)
     ai.push_back(unif_real(gen));

// Construct function b-spline: 
f_bspline myf(ai,mybasis);
```

Alternative constructors, are:  
```c++
f_bspline(){};        
f_bspline(const vector<double> &_coeffs, const vector<pair<double,int> > &_knots_wth_mult, const int &_k);  
f_bspline(const vector<double> &_coeffs, const vector<double> &_breakpts, const int &_k);                                                       
f_bspline(const vector<double> &_coeffs, bspline_basis mybasis);                                                                                                      
```


Calls for evaluation of f is: 
```c++
myf.f_eval(x); 
```
or it's derivatives: 
```c++
myf.Djf_eval(j,x);
```
where `j` is the order of differentation. For the numerical integration of f(x) (analytic evaluation): 
```
myf.Intf_eval(j,x); 
```
However, using Gauss-Legendre quadrature may prove more computationally efficient. See numerical integration routines from Pavel Holoborodko: http://www.holoborodko.com/pavel/numerical-methods/numerical-integration/  

Other important functionalities, are: 
```c++
void set_coeffs(vector<double> &_coeffs); 			/*! Sets a new vector of coeffs, without needing to re-define knot vector etc. */
vector<double> 	get_coeffs(); 					/*! Returns coefficients of f_bspline */ 
```