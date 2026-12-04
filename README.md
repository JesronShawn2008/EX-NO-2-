<img width="500" height="435" alt="image" src="https://github.com/user-attachments/assets/451d57b0-9fea-4358-9cf0-ba407ffa0460" />## EX. NO:2 IMPLEMENTATION OF PLAYFAIR CIPHER

 

## AIM:

To write a C program to implement the Playfair Substitution technique.

## DESCRIPTION:

The Playfair cipher starts with creating a key table. The key table is a 5×5 grid of letters that will act as the key for encrypting your plaintext. Each of the 25 letters must be unique and one letter of the alphabet is omitted from the table (as there are 25 spots and 26 letters in the alphabet).

To encrypt a message, one would break the message into digrams (groups of 2 letters) such that, for example, "HelloWorld" becomes "HE LL OW OR LD", and map them out on the key table. The two letters of the diagram are considered as the opposite corners of a rectangle in the key table. Note the relative position of the corners of this rectangle. Then apply the following 4 rules, in order, to each pair of letters in the plaintext:
1.	If both letters are the same (or only one letter is left), add an "X" after the first letter
2.	If the letters appear on the same row of your table, replace them with the letters to their immediate right respectively
3.	If the letters appear on the same column of your table, replace them with the letters immediately below respectively
4.	If the letters are not on the same row or column, replace them with the letters on the same row respectively but at the other pair of corners of the rectangle defined by the original pair.
## EXAMPLE:
![image](https://github.com/Hemamanigandan/EX-NO-2-/assets/149653568/e6858d4f-b122-42ba-acdb-db18ec2e9675)

 

## ALGORITHM:

STEP-1: Read the plain text from the user.
STEP-2: Read the keyword from the user.
STEP-3: Arrange the keyword without duplicates in a 5*5 matrix in the row order and fill the remaining cells with missed out letters in alphabetical order. Note that ‘i’ and ‘j’ takes the same cell.
STEP-4: Group the plain text in pairs and match the corresponding corner letters by forming a rectangular grid.
STEP-5: Display the obtained cipher text.




Program:
```
#include <stdio.h>
#include <string.h>
#include <ctype.h>

// Function to remove spaces and convert text to uppercase
int prepareText(char *text, char *cleaned) {
    int j = 0;
    for (int i = 0; text[i] != '\0'; i++) {
        if (isalpha(text[i])) {
            cleaned[j++] = toupper(text[i]);
        }
    }
    cleaned[j] = '\0';
    return j;
}

// Function to generate the 5x5 key matrix
void generateKeyTable(char *keyword, char keyTable[5][5]) {
    int alphabet[26] = {0};
    int r = 0, c = 0;

    // Mark 'J' as used since 'I' and 'J' share the same cell
    alphabet['J' - 'A'] = 1;

    // Fill key matrix with keyword characters
    for (int i = 0; keyword[i] != '\0'; i++) {
        char ch = toupper(keyword[i]);
        if (ch == 'J') ch = 'I';
        
        if (alphabet[ch - 'A'] == 0) {
            keyTable[r][c] = ch;
            alphabet[ch - 'A'] = 1;
            c++;
            if (c == 5) {
                c = 0;
                r++;
            }
        }
    }

    // Fill the remaining cells with the rest of the alphabet
    for (char ch = 'A'; ch <= 'Z'; ch++) {
        if (ch == 'J') continue;
        
        if (alphabet[ch - 'A'] == 0) {
            keyTable[r][c] = ch;
            alphabet[ch - 'A'] = 1;
            c++;
            if (c == 5) {
                c = 0;
                r++;
            }
        }
    }
}

// Function to find the row and column of a character in the key table
void search(char keyTable[5][5], char a, char b, int *r1, int *c1, int *r2, int *c2) {
    if (a == 'J') a = 'I';
    if (b == 'J') b = 'I';

    for (int i = 0; i < 5; i++) {
        for (int j = 0; j < 5; j++) {
            if (keyTable[i][j] == a) {
                *r1 = i;
                *c1 = j;
            }
            if (keyTable[i][j] == b) {
                *r2 = i;
                *c2 = j;
            }
        }
    }
}

// Function to encrypt the plaintext using Playfair cipher rules
void encrypt(char *plaintext, char keyTable[5][5], char *ciphertext) {
    char processed[100];
    int len = prepareText(plaintext, processed);
    int idx = 0;

    // Format pairs (digrams) and handle duplicate letters with 'X'
    for (int i = 0; i < len; i += 2) {
        ciphertext[idx++] = processed[i];
        if (i + 1 < len) {
            if (processed[i] == processed[i + 1]) {
                ciphertext[idx++] = 'X';
                i--; // Step back to handle the duplicate in the next pair
            } else {
                ciphertext[idx++] = processed[i + 1];
            }
        } else {
            // If the length is odd, pad with 'X'
            ciphertext[idx++] = 'X';
        }
    }
    ciphertext[idx] = '\0';

    // Apply Playfair encryption rules on each pair
    int pairLen = strlen(ciphertext);
    for (int i = 0; i < pairLen; i += 2) {
        int r1, c1, r2, c2;
        search(keyTable, ciphertext[i], ciphertext[i + 1], &r1, &c1, &r2, &c2);

        if (r1 == r2) {
            // Rule 2: Same row, shift right (with wrap-around)
            ciphertext[i] = keyTable[r1][(c1 + 1) % 5];
            ciphertext[i + 1] = keyTable[r2][(c2 + 1) % 5];
        } else if (c1 == c2) {
            // Rule 3: Same column, shift down (with wrap-around)
            ciphertext[i] = keyTable[(r1 + 1) % 5][c1];
            ciphertext[i + 1] = keyTable[(r2 + 1) % 5][c2];
        } else {
            // Rule 4: Rectangle swap
            ciphertext[i] = keyTable[r1][c2];
            ciphertext[i + 1] = keyTable[r2][c1];
        }
    }
}

int main() {
    char keyword[50], plaintext[100], ciphertext[150];
    char keyTable[5][5];

    printf("--- Playfair Cipher Implementation ---\n");
    
    printf("Enter the keyword: ");
    fgets(keyword, sizeof(keyword), stdin);
    keyword[strcspn(keyword, "\n")] = 0; // Remove trailing newline

    printf("Enter the plaintext: ");
    fgets(plaintext, sizeof(plaintext), stdin);
    plaintext[strcspn(plaintext, "\n")] = 0; // Remove trailing newline

    // Generate the key matrix
    generateKeyTable(keyword, keyTable);

    // Display the generated 5x5 Key Table
    printf("\nGenerated 5x5 Key Matrix:\n");
    for (int i = 0; i < 5; i++) {
        for (int j = 0; j < 5; j++) {
            printf("%c ", keyTable[i][j]);
        }
        printf("\n");
    }

    // Encrypt the text
    encrypt(plaintext, keyTable, ciphertext);

    printf("\nCiphertext: %s\n", ciphertext);

    return 0;
}
```




Output:
<img width="500" height="435" alt="image" src="https://github.com/user-attachments/assets/e3e6c585-3da0-406b-a675-12323771ec0a" />

