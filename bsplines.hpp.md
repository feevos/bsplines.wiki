#Class bspline_basis  

This class is included in the file `bsplines.hpp`. In order to use, you need to include 
```c++
#include "bsplines.hpp" 
```

For a basic understanding of b-splines please visit http://www.cs.mtu.edu/~shene/COURSES/cs3621/NOTES/index.html 


This is a short description of the class, however if you browse in the source code will not be too difficult to understand what is going on. The main functionalities, from the perspective of the user, are:

* Define the order k of the bspline basis (degree = k-1). _IMPORTANT_ In finite precision arithmetic it is not wise to go for k higher than 10. From some order and on, the derivatives will not fit into a `double` and you will get (silent) errors. 
```c++
int k=5; 
```
* Create a breakpoints vector, i.e. a vector that holds all the positions of the knots, including the first and last knot but without any multiplicities. 
e.g. 
```c++
vector<double> breakpts {0. 1.}; 
```
There is also the option of defining directly a knot vector, including multiplicities: 
```c++
vector<pair<double,int> > knots_wth_mult {{0,k},{1.,k}};
```
however most users will find the breakpoints definition easier to use. 
* Define the b-spline basis
```c++
bspline_basis mybasis(breakpts,k); 
```
or 
```c++
bspline_basis mybasis(knots_wth_mult,k); 
```

##Calling the b-spline basis, and it's derivatives at some value x: 

Bspline basis functions can be evaluated using: 
```c++
mybasis.get_Bix(i,x);
```
where `i` is the index corresponding to the given basis, and x the point to which is evaluated. For evaluating derivatives: 
```c++
mybasis.get_DjBix(j,i,x); 
```
where j: order of differentiation, i index of b-spline basis, x: point of evaluation. For j=0 the evaluation gives the bspline basis. 

## Important functions you will be interested in (browse file bsplines.hpp for full details): 
```c++
void set_nderivs (const int & new_nderivs);                     /*! Sets total number of derivatives to be evaluated. Default nderivs = min(3,k-1) */
void set_nintegrals(const int & new_nintegrals);                /*! Sets total number of Bix integrals. Default = 1 */


int get_nbasis();                                               /*! Returns number of Bix basis functions */
int get_nbreak();                                               /*! Returns dimension of breakpoints vector. */
int get_order();                                                /*! Returns number of Bix basis functions */
vector<pair<double,int> >  get_knots_wth_mult();                /*! Returns knot vector with multiplicities */
vector<double>  get_knots();                                    /*! Returns knot vector in vector<double> format, with possible multiple knots */
vector<double>  get_breakpts();                                 /*! Returns breakpoints vector */
vector<double> get_abscissa();                                  /*! If necessary, evaluates and returns vector of Greville abscissa */


void knots_TO_knots_wth_mult();                                 /*! Pass information from vector<double> to vector<pair<double,int> > */
void knots_wth_mult_TO_knots();                                 /*! Pass information from vector<pair<double,int> > to vector<double> */
void set_knots(vector<double> & knots_new);                     /*! Update knot vector in vector<double> form  */
void set_knots(vector<pair<double,int> > & knots_wth_mult_new); /*! Update knot vector in vector<pair<double,int>> form  */
```

Example file `bspline_basis.cpp`

```c++

#include <bsplines/bsplines.hpp>
#include <iostream>

using namespace std;

int main(){

        // Construct a vector of breakpoints.  See bsplines.hpp file for alternative definition. 
        vector<double> breakpts {0., .25, .5, .75, 1.};

        // Define order of b-spline
        int k=5;

        vector<pair<double,int> > knots_wth_mult {{0.,k}, {1.,k}};

        // Define bspline basis: 
        bspline_basis mybasis(breakpts,k);

        // Print all basis for x \in breakpts 
        for (double x=breakpts.front(); x <= breakpts.back(); x+=0.01)
                {
                cout << x << " ";
                for (auto j=0; j < mybasis.get_nbasis(); ++j)
                        cout << mybasis.get_DjBix(0,j,x)<< " "; // Zeroth order derivative = bspline basis. 
                cout << endl;
                }
}

```