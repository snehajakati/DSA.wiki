#include<stdio.h>

#include<stdlib.h>

void duplicate_count(int a[],int n);

int main()

{

    int a[100],n,count,data;
    printf("\nEnter the value of n: ");
    scanf("%d",&n);
    if(n<0 || n>100)
    {
        printf("\nInvalid input");
        exit(0);
    }

    printf("\nEnter array elements\n");
    for(int i=0;i<n;i++)
    {
            scanf("%d",&a[i]);

    }
    printf("\n The array elements are: ");
    for(int i=0;i<n;i++)
    {

            printf("\n%d",a[i]);

    }

  duplicate_count(a,n);

}

void duplicate_count(int a[100],int n)

{

     for(int i=0;i<n;i++)
    {
        int count=0;
        if(a[i]==-1)
            continue;

        for(int j=1+i;j<n;j++)
        {
            if(a[i]==a[j])
            {
                count++;
                a[j]=-1;
            }
        }
            if(count>0)
            {
            printf("\n%d is repeated %d times\n",a[i],count+1);
            }
    }
}








