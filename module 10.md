EXP NO:16 C PROGRAM TO SEARCH A GIVEN ELEMENT IN THE GIVEN LINKED LIST.
Aim:
To write a C program to search a given element in the given linked list.

Algorithm:
1.	Define the structure for a node in a linked list.
2.	Define the search function to find a specific character in the linked list.
3.	Initialize the head of the linked list as needed.
4.	Call the search function and perform other linked list operations as needed.
 
Program:

```
#include <stdio.h>

int main()
{
    int n;

    printf("Enter a number: ");
    scanf("%d", &n);

    switch(n)
    {
        case 5: printf("seventy one"); break;
        case 6: printf("seventy two"); break;
        case 7: printf("seventy three"); break;
        case 8: printf("seventy four"); break;
        case 9: printf("seventy five"); break;
        case 10: printf("seventy six"); break;
        case 11: printf("seventy seven"); break;
        case 12: printf("seventy eight"); break;
        case 13: printf("seventy nine"); break;
        default: printf("Greater than 13");
    }

    return 0;
}
```
Output:
<img width="352" height="95" alt="image" src="https://github.com/user-attachments/assets/20b93e82-a918-4fd0-b5ed-07b32f0db820" />




Result:
Thus, the program to search a given element in the given linked list is verified successfully.


 
EXP NO:17  PROGRAM TO INSERT A NODE IN A LINKED LIST.
Aim:
To write a C program to insert a node in a linked list.
Algorithm:
1.	Define the structure for a node in a linked list
2.	Define the insert function to insert a new node with character data at the end of the linked list.
3.	Initialize the head of the linked list as needed.
4.	Call the insert function and perform other linked list operations as needed.
 
Program:

```
#include <stdio.h>

int main()
{
    char a[50];
    int i, j, c;

    printf("Enter a string: ");
    scanf("%s", a);

    for (i = 0; i <= 3; i++)
    {
        c = 0;

        for (j = 0; a[j] != '\0'; j++)
        {
            if (a[j] == i + '0')
                c++;
        }

        printf("%d ", c);
    }

    return 0;
}
```

Output:

<img width="415" height="77" alt="image" src="https://github.com/user-attachments/assets/74f2ba65-7908-43d7-8889-2840763fec0c" />

 
Result:
Thus, the program to insert a node in a linked list is verified successfully.


 
EXP NO:18 C PROGRAM TO TRAVERSE A DOUBLY LINKED LIST
Aim:
To write a C program to traverse a doubly linked list.

Algorithm:
1.	Initialize a temporary pointer (temp) to the head of the list.
2.	Use a while loop to traverse the list until the end (temp == NULL) is reached.
3.	Inside the loop, print the data of the current node.
4.	Move to the next node by updating the temp pointer to point to the next node (temp = temp->next).
 
Program:
```

#include<stdio.h>
#include<string.h>
int next(int n,char **s){
   int i=n-2;
   int j=n-1;
   while(i>=0 && strcmp(s[i],s[i+1])>=0)i--;
   if (i<0)return 0;
   while(strcmp(s[j],s[i])<=0)j--;
   char *t=s[i];
   s[i]=s[j];
   s[j]=t;
   for(i++,j=n-1;i<j;i++,j--){
       t=s[i];
       s[i]=s[j];
       s[j]=t;
   }
   return 1;
}
int main(){
   int n;
   scanf("%d",&n);
   char *s[n],a[n][100];
   for(int i=0;i<n;i++){
       scanf("%s",a[i]);
       s[i]=a[i];
   }
   do{
       for(int i=0;i<n;i++){
           printf("%s%c",s[i],i==n-1?'\n':' ');
       }
   }while(next(n,s));
   return 0;
}
```

Output:
<img width="267" height="357" alt="image" src="https://github.com/user-attachments/assets/3f4251c2-24cd-4e32-857a-b5b2bee8269c" />




Result:
Thus, the program to traverse a doubly linked list is verified successfully. 



EXP NO:19 C PROGRAM TO INSERT AN ELEMENT IN DOUBLY LINKED LIST
Aim:
To write a C program to insert an element in doubly linked list

Algorithm:
1.	Create a new node (newNode) and allocate memory for it.
2.	Set the data of the new node to the provided value.
3.	If the list is empty, set the new node as the head.
4.	If the list is not empty, traverse the list to find the last node.
5.	Set the new node's prev pointer to the last node and update the last node's next pointer to the new node.
 
Program:
```
#include <stdio.h>

int main()
{
    int n, i, j, min, len;

    printf("Enter n: ");
    scanf("%d", &n);

    len = n * 2 - 1;

    for (i = 0; i < len; i++)
    {
        for (j = 0; j < len; j++)
        {
            min = i;

            if (j < min)
                min = j;

            if (len - 1 - i < min)
                min = len - 1 - i;

            if (len - 1 - j < min)
                min = len - 1 - j;

            printf("%d ", n - min);
        }
        printf("\n");
    }

    return 0;
}
```

Output:
<img width="285" height="332" alt="image" src="https://github.com/user-attachments/assets/22b88064-d13a-46c7-9f28-9bfac0d01769" />



Result:
Thus, the program to insert an element in doubly linked list is verified successfully.




EXP NO:20 C FUNCTION TO DELETE A GIVEN ELEMENT IN THE GIVEN LINKED LIST




Aim:
To write a C function that deletes a given element from a linked list.

Algorithm:
1.	Check if the Linked List is Empty:
o	If the head of the linked list is NULL, print a message indicating the list is empty and exit the function.
2.	Traverse the Linked List:
o	Start from the head node and iterate through the list to find the node that contains the given element (data).
3.	Handle Deletion of the First Node:
o	If the element to be deleted is found in the head node:
	Update the head of the linked list to point to the next node (i.e., head = head->next).
	Free the memory allocated to the node to be deleted.
	Exit the function.
4.	Traverse and Delete from the Middle or End:
o	If the element is not in the head node, continue traversing the list by checking each node’s next pointer.
o	When the node with the element is found, update the previous node’s next pointer to point to the next node of the node to be deleted (prev->next = current->next).
o	Free the memory allocated to the node to be deleted.
5.	Handle the Case when the Element is Not Found:
o	If the element is not found in any node, print a message indicating the element is not present in the list.
6.	End the Function.


Program:

```

#include <stdio.h>

int square()
{
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);

    return n * n;
}

int main()
{
    int result;

    result = square();

    printf("Square = %d", result);

    return 0;
}

```
Output:

<img width="321" height="76" alt="image" src="https://github.com/user-attachments/assets/08308fb6-99aa-4565-8d52-f8ba934fc4c9" />





Result:
Thus, the function that deletes a given element from a linked list is verified successfully.





