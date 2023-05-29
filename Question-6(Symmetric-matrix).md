# C code to check if the given matrix is symmetric or not
#include<stdio.h>

#include<stdlib.h>

int symmetric_matrix(int a[100][100],int m,int n);

int main()

{

    int a[100][100],m,n,s;
    printf("Enter the value of row and column:");
    scanf("%d %d",&m,&n);
    if(m!=n)
    {
    printf("Invalid input for rows and columns.");
    return(0);
    }
    if(m<=0 || n<=0 ||m>100 || n>100)
    {
        printf("\n Invalid size of matirx.");
        return(0);
    }
    printf("\n Enter the elements of matrix\n");
    for(int i=0;i<m;i++)
    {
        for(int j=0;j<n;j++)
        {
            scanf("%d",&a[i][j]);
        }
    }
    printf("\nThe array elements are\n");
     for(int i=0;i<m;i++)
    {
        for(int j=0;j<n;j++)
        {
            printf("\n%d",a[i][j]);
        }
        printf("\n");

    }

   s= symmetric_matrix(a,m,n);

   if(s==0)

   {

       printf("\nThe given matrix is not symmetric");

   }

   else

   {

       printf("\nThe given matrix is symmetric.\n");

   }

}

int symmetric_matrix(int a[100][100],int m,int n)

{

    for(int i=0;i<m;i++)
    {
        for(int j=0;j<n;j++)
        {
            if(a[i][j]!=a[j][i])
            {
                return(0);
            }
        }
    }
    return 1;

}
