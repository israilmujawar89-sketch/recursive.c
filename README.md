#include <stdio.h>

 int factorial(int num) {
 int fact = 1;
for (int i = 1; i <= num; i++) {
fact =fact * i;
}
return fact;
}
int main()
{
    printf("factorial of %d is %d",5,factorial(5));
    return 0;
}
