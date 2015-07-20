## 1   Floating Point Precision
The following is a trigonometric identity:

    sin(u)+sin(v)=2sin((u+v)/2)cos((u−v)/2)

We want to use this formula to test the precision of `float` and `double`.


1. First, please write a program and choose floating numbers for `u`, and `v` with `float` to test above equations. Given above identity, we know that the following two terms: `T1` and `T2` should be the same. Please calculate the difference between the two terms under your assumed values.  

     T1=sin(u)+sin(v)

     T2=2sin((u+v)/2)cos((u−v)/2)

2. Next, please redefine the numbers in `double` with the same values as above. What results do you observe? Are they the same?
3. Now scale `u` and/or `v` to much smaller or larger values. For example, we can multiply or divide the numbers by 10^10. One possible scaling is to be as close to the extremes of `float` numbers as possible. What results do you observe now? Please try different scaling factors.
4. Please explain the differences you observed in above experiments.
5. To call a sin() function from the library, you will need to include <cmath>:  
    #include <cmath>
    using namespace std;
    int main() {
        cout << "sin(1.00) = " << sin(1.00) << endl;
        return 0;
     }

## 2   Fixed-Point Multiplication
Assume we use two unsigned chars, a1 (8 bits) and a2 (8 bits), to store an unsigned fixed-point value: a=a1+a2∗2−8. That means we use a total of 16 bits to store the value for a and it has an integer part of 8 bits (a1) and a fractional part of 8 bits (a2).
Please implement a program to calculate the multiplication of two above fixed-point values. Assume the two numbers are a=(a1,a2) (16 bits) and b=(b1,b2) (also 16bits).
a∗b==(a1+a2∗2−8)(b1+b2∗2−8)a1∗b1+a1∗b2∗2−8+a2∗b1∗2−8+a2∗b2∗2−16
Note that if the result of a∗b exceed 28−2−8 (the largest value of the fixed-point number), we will get an overflow. How do you find out if there is an overflow?
Please convert your fixed-point values to floating point values in float. You can use this converted values to verify your results.
Note that your programs will process a set of char integers as variables, and these variables has to be read in with cin. For output, you need to cout the two unsigned char and the values in double.
(Optional) Please write a program to store the overflowed parts to another unsigned char. To do this, you will need to perform binary integer multiplication on a∗b with logic shift and arithmetic addition. Please refer to the wiki page for explanations on binary multiplication.
(Optional) If you work with above calculation entirely with unsigned char, you will get additional scores.