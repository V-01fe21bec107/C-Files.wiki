 Write a program to generate N random numbers between a given range
of numbers (P, Q) and write it to a file (Input.txt).


#include<stdio.h>

#include<stdlib.h>

void main()

{

    FILE *fp;

    int a;

    fp=fopen("array.txt","w");

    for(int i=0;i<100;i++)
    {
        a=rand();
        a=a%100;
        fprintf(fp,"%d ",a);
    }

    fclose(fp);
}

