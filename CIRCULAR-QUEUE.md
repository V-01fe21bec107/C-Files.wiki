# CIRCULAR QUEUE

#include<stdio.h>

#include<stdlib.h>

#include<string.h>

#define size 3

struct queue

{

    int data[size];
    int front;
    int rear;
};

void create(struct queue *q)

{

    q->front=-1;
    q->rear=-1;
}
int isEmpty(struct queue *q)

{

    if(q->rear==-1)
    {
        return 1;
    }
    return 0;
}

void enqueue(struct queue *q,int e)

{

    if((q->rear+1)%size==q->front)
    {
        printf("queue is full");
    }
    else if(q->front==-1)
        q->front++;
        q->rear=(q->rear+1)%size;
        q->data[q->rear]=e;
        printf("\n%d",q->data[q->rear]);
}

int dequeue(struct queue *q)

{

    int ele;
    if(q->rear==-1)
    {
        printf("queue is empty");
    }

    else
    {
        ele=q->data[q->front];
        if(q->front==q->rear)
        {
            q->front=-1;
            q->rear=-1;
        }
        else
        {
            q->front=(q->front+1)%size;
        }
        return ele;
       // printf("\n deleted elements=%d\n",ele);
    }
}

void display(struct queue *q)

{

    int i;
    for(i=q->front;i!=q->rear;i=(i+1)%size)
    {
        printf("%d\n",q->data[i]);
    }
    printf("%d",q->data[i]);
}

int main()

{

    struct queue *q,q1;
    q=&q1;
    int ch,e,a,E;
    FILE* fp2 = fopen("enqueue.txt", "w");
    FILE* fp3 = fopen("dequeue.txt", "w");
    create(q);
    while(1)
    {
        printf("\n1. insert\n2.delete\n3.display\n4.exit");
        printf("enter the choice\n");
        scanf("%d",&ch);
        switch(ch)
        {
            case 1:printf("enter the data\n");
                    scanf("%d",&e);
                    fprintf(fp2, "%d ", e);
                    enqueue(q,e);
                    break;
            case 2:E=dequeue(q);
                   fprintf(fp3, "%d ", E);
                   break;

            case 3:display(q);
                  break;

            case 4:exit(0);
        }
    }
}