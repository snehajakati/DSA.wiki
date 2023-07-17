// c program to revere the stack using recursion

#include<stdio.h>

#include<stdlib.h>

#define size 9


struct Stack
{

int top;
int a[size];
}st;

void initialize()
{

    st.top=-1;
}
int isfull()
{

    if(st.top>=size-1)
        return 1;
    else
        return 0;
}
int isempty()
{

    if(st.top==-1)
        return 1;
    else
        return 0;
}
void push(int n)
{

    if(isfull())
        printf("Stack us full\n");
    else
    {
        st.a[st.top+1]=n;
        st.top++;
    }
}
int pop()
{

    if (isempty())
        printf("Stack is empty\n");
    else
    {
        st.top=st.top-1;
        return(st.a[st.top+1]);
    }
}
void printfstack()
{

    if(!isempty())
    {
        int temp=pop();
        printfstack();
        printf("%d ",temp);
        push(temp);
    }
}
void insertbottom(int y)
{

    if(isempty())
    {
        push(y);

    }
    else
    {
    int top=pop();

    insertbottom(y);

    push(top);
    }
}

void reverse()
{

    if(!isempty())
    {
        int top=pop();
        reverse();

        insertbottom(top);
    }
}
int getsize()
{

    return st.top+1;
}
int main()
{

    initialize(st);
    for(int i=0;i<size ;i++)
    {
        push(i);
    }
    printf("Given input stack");
    printfstack();
    reverse();
    printf("\nReversed string \n");
    printfstack();
    return 0;
}
