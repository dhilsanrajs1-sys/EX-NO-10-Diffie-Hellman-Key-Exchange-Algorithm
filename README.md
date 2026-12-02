# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## NAME: DHILSANRAJ S

## REG NO: 212225230058

## DATE: 1/12/2026

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 
## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```
#include <stdio.h>
#include <math.h>

int power(int base, int exp, int mod)
{
    int result = 1;
    for (int i = 0; i < exp; i++)
    {
        result = (result * base) % mod;
    }
    return result;
}

int main()
{
    int p, g, a, b;
    int A, B, key1, key2;

    printf("Enter prime number (p): ");
    scanf("%d", &p);

    printf("Enter primitive root (g): ");
    scanf("%d", &g);

    printf("Enter private key of Alice: ");
    scanf("%d", &a);

    printf("Enter private key of Bob: ");
    scanf("%d", &b);

    A = power(g, a, p);
    B = power(g, b, p);

    printf("\nAlice's Public Key: %d", A);
    printf("\nBob's Public Key: %d", B);

    key1 = power(B, a, p);
    key2 = power(A, b, p);

    printf("\n\nAlice's Shared Secret Key: %d", key1);
    printf("\nBob's Shared Secret Key: %d", key2);

    if (key1 == key2)
        printf("\n\nKey Exchange Successful!");
    else
        printf("\n\nKey Exchange Failed!");

    return 0;
}

```
## Output:
<img width="727" height="481" alt="image" src="https://github.com/user-attachments/assets/f64fb5ce-4648-4d64-aafb-4e718053352e" />



## Result:
  The program is executed successfully

