# c code to generate unique numbers 

#include<stdio.h>

#include<stdlib.h>

#include<time.h>


int main()

{


int i,j,n,a[1000];

printf("Enter the value of n\n");

scanf("%d",&n);

srand(time(NULL));

FILE *fp;

fp=fopen("c:unique.txt","w");

if(fp==NULL)

{
    printf("Error in opening file\n");

    exit(0);
}

printf("The unique random  numbers are:\n");

for(i=0;i<n;i++)

{

a[i]=rand() % 100;

for(j=0;j<=(i-1);j++)

{

if (a[i]!=a[j])

   {

    continue;

   }
   else

   {

    a[i]=rand()%100;

   }
   }

   printf("%d\n",a[i]);
   fprintf(fp,"%d\n",a[i]);

}
fclose(fp);

}
