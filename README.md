#include <stdio.h>

int main() {
    FILE *fptr;
    char buffer[100];

    // 1. Write to a file
    fptr = fopen("example.txt", "w");
    if (fptr == NULL) {
        printf("Error opening file!\n");
        return 1;
    }
    fprintf(fptr, "Hello from C!\nSecond line of text.\n");
    fclose(fptr);

    // 2. Read from the file
    fptr = fopen("example.txt", "r");
    if (fptr == NULL) {
        printf("Error reading file!\n");
        return 1;
    }
    while (fgets(buffer, sizeof(buffer), fptr) != NULL) {
        printf("%s", buffer);
    }
    fclose(fptr);

    return 0;
}
