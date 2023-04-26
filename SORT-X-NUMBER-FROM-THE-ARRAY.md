Read the input file (Input.txt) and sort the X numbers from the array of
numbers and write it to a file (Output.txt).



#include<stdio.h>

void main()

{

    FILE *fp;

    int n,temp,a[100],r;

    fp=fopen("array.txt","w+");

    for(int i=0;i<100;i++)

    {

        r=rand();
        r=r%100;
        fprintf(fp,"%d ",r);
    }
    rewind(fp);
    fscanf(fp,"%d",&n);
    for(int i=0;i<n;i++)
    {
        fscanf(fp,"%d",&a[i]);
    }
    fclose(fp);
    fp=fopen("array1.txt","w");
    for(int i=0;i<n-1;i++)
    {
        for(int j=0;j<n-i-1;j++)
        {
            if(a[j]>a[j+1])
            {
                temp=a[j];
                a[j]=a[j+1];
                a[j+1]=temp;
            }
        }
    }
    for(int i=0;i<n;i++)
        fprintf(fp,"%d ",a[i]);
    fclose(fp);
}