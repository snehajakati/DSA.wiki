#include<stdio.h>

#include<stdlib.h>

struct node
{

    int prior;
    int year;
    int time;
    struct node *rlink;
    struct node *llink;
};
struct node*createnode();

struct node *add(struct node *head);

void display(struct node *head);

void displaypos(struct node *head);

void displayback(struct node *head);

main()
{

    struct node *head;
    head=NULL;
    //createnode();
    int choice;
    while(1)
    {
        printf("1.add song  2.play from begin 3.play from end 4.play after the given number of songs\n");
        printf("enter the choice\n");
        scanf("%d",&choice);
        switch(choice)
        {
            case 1:head=add(head);
            break;
            case 2:display(head);
            break;
            case 3:displayback(head);
            break;
            case 4:displaypos(head);
            break;
            case 5:printf("invalid\n");
            exit(0);
            break;
        }
    }
}
struct node *createnode()
{

    struct node *new;
    int n;
    char song[10];
    new=(struct node *)malloc(sizeof(struct node));
     if(new==NULL)
    {
        printf("memory is not allocated\n");
        exit(0);
    }
    printf("enter the priority\n");
    scanf("%d",&new->prior);
    printf("enter the released year\n");
    scanf("%d",&new->year);
    printf("enter the time duration\n");
    scanf("%d",&new->time);
    new->rlink=NULL;
    new->llink=NULL;
    return new;
}
struct node *add(struct node *head)
{

 struct node *new,*cur;
 new=createnode();
 if(head==NULL)
 {
     head=new;
 }
 else
 {
     cur=head;
     while(cur->rlink!=NULL)
     {
         cur=cur->rlink;
     }
     cur->rlink=new;
     new->llink=cur;
 }
 return head;
}
void display(struct node *head)
{

    struct node *cur;
    if(head==NULL)
    {
        printf("the list is empty\n");
    }
    else
    {
        cur=head;
        while(cur!=NULL)
        {
            printf("%d  %d  %d\n",cur->prior,cur->year,cur->time);
            cur=cur->rlink;
        }
    }
}
void displayback(struct node *head)
{

    struct node *cur,*prev;
    if(head==NULL)
    {
        printf("the list is empty\n");
    }
    else
    {
        cur=head;
            while(cur->rlink!=NULL)
            {
                cur=cur->rlink;
            }

            while(cur!=NULL)
            {
                printf("%d  %d  %d\n",cur->prior,cur->year,cur->time);
                cur=cur->llink;
            }
    }
   // return head;
}
void displaypos(struct node *head)
{

    struct node *cur;
    int p;
    int c;
    c=0;
    printf("enter the position\n");
    scanf("%d",&p);
    if(head==NULL)
    {
        printf("the list is empty\n");
    }
    if(p==1)
    {
        printf("%d  %d  %d\n",head->prior,head->year,head->time);
    }
    else
    {
        cur=head;
        while(cur->rlink!=NULL)
        {
            cur=cur->rlink;
            c++;
            if(c==p)
            {
                while(cur!=NULL)
                {
                    printf("%d  %d  %d\n",cur->prior,cur->year,cur->time);
            cur=cur->rlink;
                }
            }
        }
    }
}

