//SHAIKH MOHAMMED ANAS,UIN:251P085,Roll No:10
//Class:F.E,Div:D
#include <stdio.h>

int SumsOfNumber(int *a,int *b){
int sum = *a + *b;
return sum;
};

int main(){
int num1,num2;
printf("Enter the Numbers:-");
scanf("%d,%d", &num1,&num2);

printf("Sum of numbers: %d", SumsOfNumber(&num1, &num2));

return 0;}
