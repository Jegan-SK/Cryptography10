# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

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

/* Check whether a number is prime */
int isPrime(long long num)
{
    long long i;

    if (num < 2) {
        return 0;
    }
    for (i = 2; i * i <= num; i++) {
        if (num % i == 0) {
            return 0;
        }
    }
    return 1;
}

/* Compute (base ^ exp) mod mod by repeated squaring */
long long modPow(long long base, long long exp, long long mod)
{
    long long result = 1;

    base = base % mod;
    while (exp > 0) {
        if (exp % 2 == 1) {
            result = (result * base) % mod;
        }
        base = (base * base) % mod;
        exp = exp / 2;
    }
    return result;
}

/* g is a primitive root modulo p if the smallest i with g^i = 1 (mod p) */
/* is i = p - 1 */
int isPrimitiveRoot(long long g, long long p)
{
    long long x = 1, i;

    for (i = 1; i <= p - 1; i++) {
        x = (x * g) % p;
        if (x == 1) {
            return i == p - 1;
        }
    }
    return 0;
}

int main(void)
{
    long long p = 23, g = 5;          /* public values */
    long long a = 6, b = 15;          /* private keys of Alice and Bob */
    long long A, B;                   /* public keys */
    long long secretAlice, secretBob; /* shared secret keys */

    if (!isPrime(p)) {
        printf("p must be a prime number\n");
        return 1;
    }
    if (!isPrimitiveRoot(g, p)) {
        printf("g must be a primitive root modulo p\n");
        return 1;
    }

    /* Public keys: g^private mod p */
    A = modPow(g, a, p);
    B = modPow(g, b, p);

    /* Shared secret: (other party's public key)^private mod p */
    secretAlice = modPow(B, a, p);
    secretBob = modPow(A, b, p);

    printf("DIFFIE-HELLMAN KEY EXCHANGE\n");
    printf("---------------------------\n");
    printf("Public values : p = %lld, g = %lld\n\n", p, g);

    printf("Alice's private key (a) = %lld\n", a);
    printf("Bob's private key   (b) = %lld\n\n", b);

    printf("Alice's public key A = g^a mod p = %lld\n", A);
    printf("Bob's public key   B = g^b mod p = %lld\n\n", B);

    printf("Secret key computed by Alice = B^a mod p = %lld\n",
           secretAlice);
    printf("Secret key computed by Bob   = A^b mod p = %lld\n\n",
           secretBob);

    if (secretAlice == secretBob) {
        printf("Both parties share the same secret key: %lld\n",
               secretAlice);
    } else {
        printf("Key exchange failed: the secret keys do not match\n");
    }
    return 0;
}

```


## Output:

<img width="910" height="482" alt="image" src="https://github.com/user-attachments/assets/0aaaa46f-8c29-4463-8013-9595c7264714" />


## Result:
  The program is executed successfully

