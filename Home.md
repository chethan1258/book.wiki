Welcome to the book wiki!
#include <stdio.h>

int main() {
    char name[50];  // Assuming the name will not exceed 49 characters
    
    printf("Enter your name: ");
    scanf("%s", name);
    
    printf("Hello, %s! Welcome to C programming.\n", name);
    
    return 0;
}
