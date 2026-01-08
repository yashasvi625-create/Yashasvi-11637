#include <stdio.h>

int main() {
    int password = 1234;      // Fixed numeric password
    int input;
    int attempts = 3;         // Maximum login attempts

    for (int i = 1; i <= attempts; i++) {
        printf("Enter password (Attempt %d of %d): ", i, attempts);
        scanf("%d", &input);

        if (input == password) {
            printf("Access Granted. Login Successful!\n");
            break;
        } else {
            printf("Incorrect Password.\n");
        }

        if (i == attempts) {
            printf("Access Blocked. Too many failed attempts.\n");
        }
    }

    return 0;
}