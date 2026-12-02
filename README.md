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
#include <stdio.h>

typedef struct { long long x, y; } Point;

long long modInv(long long a, long long m) {
  long long m0 = m, x0 = 0, x1 = 1, q, t;
  while (a > 1) {
    q = a / m; t = m; m = a % m; a = t;
    t = x0; x0 = x1 - q * x0; x1 = t;
  }
  return x1 < 0 ? x1 + m0 : x1;
}

Point add(Point P, Point Q, long long a, long long p) {
  Point R; long long λ;
  if (P.x == Q.x && P.y == Q.y)
    λ = (3 * P.x * P.x + a) * modInv(2 * P.y, p) % p;
  else
    λ = (Q.y - P.y) * modInv(Q.x - P.x, p) % p;
  R.x = (λ * λ - P.x - Q.x + p) % p;
  R.y = (λ * (P.x - R.x) - P.y + p) % p;
  return R;
}

Point mul(Point P, long long k, long long a, long long p) {
  Point R = P; k--;
  while (k--) R = add(R, P, a, p);
  return R;
}

int main() {
  long long p, a, b, privA, privB;
  Point G, pubA, pubB, sharedA, sharedB;

  printf("Enter prime p, curve params a b, base point G (x y), keys a b:\n");
  scanf("%lld %lld %lld %lld %lld %lld %lld", &p, &a, &b, &G.x, &G.y, &privA, &privB);

  pubA = mul(G, privA, a, p);
  pubB = mul(G, privB, a, p);
  sharedA = mul(pubB, privA, a, p);
  sharedB = mul(pubA, privB, a, p);

  printf("Public A: (%lld, %lld)\n", pubA.x, pubA.y);
  printf("Public B: (%lld, %lld)\n", pubB.x, pubB.y);
  printf("Shared A: (%lld, %lld)\n", sharedA.x, sharedA.y);
  printf("Shared B: (%lld, %lld)\n", sharedB.x, sharedB.y);

  if (sharedA.x == sharedB.x && sharedA.y == sharedB.y)
    printf("Key exchange successful.\n");
  else
    printf("Key exchange failed.\n");

  return 0;
}


## Output:

<img width="902" height="372" alt="image" src="https://github.com/user-attachments/assets/c0778a82-5c8f-4afb-8e01-8564861eb5fe" />


## Result:
  The program is executed successfully

