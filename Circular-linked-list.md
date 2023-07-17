#include<stdio.h>

#include<stdlib.h>

#include<string.h>

struct Node
{

    char song[20];
    int r_year;
    char singer[20];
    int duration;
    char film[20];
    struct Node*next;
};
typedef struct Node*node;

node insert_rear(node head);

node Create_Node();

void display(node head);

node insert_front(node head);

node delete_rear(node head);

node delete_front(node head);

void song_sung(node head);

void high_dur(node head);

void song_release(node head);

void song_name(node head);

main()
{

    node head;
    head=NULL;
    int choice;
    while(1)
    {
        printf("\n1->insert rear\n 2->display details of song \n 3->insert front\n 4->delete rear\n 5-> delete front\n 6->songs sung by particular singer\n7->highest duration song\n8->songs released in given year\n9->search based on song name\n10->exit\n");
        scanf("%d",&choice);
        switch(choice)
        {
            case 1:head=insert_rear(head);
            break;
            case 2:printf("display list\n");
            display(head);
            break;
            case 3:head=insert_front(head);
            break;
            case 4:head=delete_rear(head);
            break;
            case 5:delete_front(head);
            break;
            case 6:song_sung(head);
            break;
            case 7:high_dur(head);
            break;
            case 8:song_release(head);
            break;
            case 9:song_name(head);
            break;
            case 10:exit(0);
        }
        fflush(stdin);
    }
}
node insert_rear(node head)
{

    node cur,t;
    cur=head;
    t=Create_Node();
    if(head==NULL)
    {
        return(t);

    }
    while(cur->next!=head)
        cur=cur->next;
    cur->next=t;
    t->next=head;
    return (head);

}

node Create_Node()
{

    node t;
    t=malloc(sizeof(struct Node));
    if(t==NULL)
    {
        printf("node not created\n");
        exit(0);
    }
    printf("enter element to be inserted\n");
    scanf("%s%d%s%d%%s",t->song,&t->r_year,t->singer,&t->duration,t->film);
    t->next=t;
    return(t);

}
void display(node head)
{

    node cur;
    cur=head;
    if(head==NULL)
    {
        printf("empty list\n");
        return;
    }
    while(cur->next!=head)
    {
        printf("\nsong name:%s\nreleased year:%d\nsinger name:%s\nduration:%d\nfilm name:%s\n",cur->song,cur->r_year,cur->singer,cur->duration,cur->film);
        cur=cur->next;

    }
    printf("\nsong name:%s\nreleased year:%d\nsinger name:%s\nduration:%d\nfilm name:%s\n",cur->song,cur->r_year,cur->singer,cur->duration,cur->film);
}

node insert_front(node head)
{

    node cur,t;
    cur=head;
    t= Create_Node();
    if(head==NULL)
    {
        return(t);
    }
    while(cur->next!=head)
    cur=cur->next;
    cur->next=t;
    t->next=head;
    return (t);
}
node delete_rear(node head)
{

    node cur,prev;
    cur=head;
    prev=NULL;
    if(head->next==head)
    {
     printf("deleted data\n");
     printf("\nsong name:%s\nreleased year:%d\nsinger name:%s\nduration:%d\nfilm name:%s\n",head->song,head->r_year,head->singer,head->duration,head->film);
        free(head);
        head=NULL;
        return(head);
    }
    while(cur->next!=head)
    {
        prev=cur;
         cur=cur->next;
    }
    prev->next=head;
    printf("deleted data\n");
   printf("\nsong name:%s\nreleased year:%d\nsinger name:%s\nduration:%d\nfilm name:%s\n",cur->song,cur->r_year,cur->singer,cur->duration,cur->film);
    free(cur);
    return (head);
}
node delete_front(node head)
{

    node cur,t;
    cur=head;
    t=head;
    head=head->next;
    if(head->next==head)
    {
     printf("deleted data\n");
     printf("\nsong name:%s\nreleased year:%d\nsinger name:%s\nduration:%d\nfilm name:%s\n",head->song,head->r_year,head->singer,head->duration,head->film);
        free(head);
        head=NULL;
        return(head);
    }
    while(cur->next!=t)
        cur=cur->next;
       cur->next=head;
        printf("deleted data\n");
        printf("\nsong name:%s\nreleased year:%d\nsinger name:%s\nduration:%d\nfilm name:%s\n",t->song,t->r_year,t->singer,t->duration,t->film);
        free(t);
        return(head);
}
void song_sung(node head)
{

    node cur;
    char singer_nm[20];
    int f=0;
    cur=head;
    printf("enter a singer name whose songs have to be displayed\n");
    scanf("%s",singer_nm);
    while(cur->next!=head)
    {
        if(strcmp(singer_nm,cur->singer)==0)
        {
            f=1;
            printf("songs\n");
            printf("%s",cur->song);
        }
        cur=cur->next;
    }
    if(strcmp(singer_nm,cur->singer)==0)
        {
            f=1;

            printf("%s",cur->song);
        }
        if(f==0)
            printf("No songs are sung by the name given\n");

}
void high_dur(node head)
{

    node cur;
    int max=0;
    cur=head;
    while(cur->next!=head)
    {
        if(cur->duration>max)
            max=cur->duration;
        cur=cur->next;
    }
    if(cur->duration>max)
    max=cur->duration;
    cur=head;
    while(cur->next!=head)
    {
        if(cur->next==max)
    printf("\nsong name:%s\nreleased year:%d\nsinger name:%s\nduration:%d\nfilm name:%s\n",cur->song,cur->r_year,cur->singer,cur->duration,cur->film);
    cur=cur->next;
    }
if(cur->next==max)
printf("\nsong name:%s\nreleased year:%d\nsinger name:%s\nduration:%d\nfilm name:%s\n",cur->song,cur->r_year,cur->singer,cur->duration,cur->film);

}
void song_release(node head)
{

    node cur;
    int year;
    int f=0;
    cur=head;
    printf("enter a singer name whose songs have to be displayed\n");
    scanf("%d",&year);
    while(cur->next!=head)
    {
        if(cur->r_year==year)
        {
            f=1;
            printf("songs released in %d\n",year);
            printf("%s",cur->song);
        }
        cur=cur->next;
    }
        if(cur->r_year==year)
        {
            f=1;
            printf("%s",cur->song);
        }
        if(f==0)
            printf("No songs are released in the given year\n");
}

void song_name(node head)
{

    node cur;
    char song_nm[20];
    int f=0;
    cur=head;
    printf("enter a singer name whose songs have to be displayed\n");
    scanf("%s",song_nm);
    while(cur->next!=head)
    {
        if(strcmp(song_nm,cur->song)==0)
        {
            f=1;
        printf("\nsong name:%s\nreleased year:%d\nsinger name:%s\nduration:%d\nfilm name:%s\n",cur->song,cur->r_year,cur->singer,cur->duration,cur->film);
        }
        cur=cur->next;
    }
    if(strcmp(song_nm,cur->song)==0)
        {
            f=1;

        printf("\nsong name:%s\nreleased year:%d\nsinger name:%s\nduration:%d\nfilm name:%s\n",cur->song,cur->r_year,cur->singer,cur->duration,cur->film);
        }
        if(f==0)
            printf("No song with the entered data exist\n");
}
