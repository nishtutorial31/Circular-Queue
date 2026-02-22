#include <stdio.h>
#define MAX 5

int queue[MAX], front = -1, rear = -1;

int main() {
    int n, val;

    printf("Enter number of elements (max 5): ");
    scanf("%d", &n);

    for(int i = 0; i < n; i++) {
        printf("Enter value: ");
        scanf("%d", &val);

        if((rear + 1) % MAX == front) {
            printf("Queue Overflow\n");
            break;
        }

        if(front == -1)
            front = 0;

        rear = (rear + 1) % MAX;
        queue[rear] = val;
    }

    printf("Front element: %d", queue[front]);

    return 0;
}
