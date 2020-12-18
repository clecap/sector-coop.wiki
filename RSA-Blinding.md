**Blind RSA Signatures** <br>

Chaum ([[5],[6]](https://github.com/clecap/sector-coop/wiki/reference/5)) proposed the first blind signature scheme, which was based on RSA and the hardness of the factoring problem.<br>
According to Chaum, a blind signature scheme consists of five steps: key generation, masking the original message, signing, unblinding, and verifying the result. Let Bob be the signer and Alice be the requester of the signature. <br>
The basic protocol of RSA signature:
1. To generate the RSA blind signature keys, Bob selects two random large primes p and q. He computes n=pq and φ(n) = (p−1)(q−1). Then he chooses an integer e such that gcd(e,φ(n)) = 1.  Let (e,n) be Bob’s public key.  The signer calculates his private key by the equation: ed ≡ 1[φ(n)]. As usual, he publishes (n,e) and a one-way hash function H like SHA_1. He destroys p,q and keeps d as his secret key.

2. Alice chooses r ∈ Zn^∗ and computes m′ ≡ r^e*H(m)[n],  where m is the message to be signed and m′is the blinded version of the message m. Alice submits m′ to Bob.

3. Bob computes s′ ≡ m′d[n].  Then he sends the signature s′ to Alice.

4. In order to obtain the signature of the original message m, Alice computes s ≡ s′r^−1 [n].

5. Then she verifies the legitimacy of the signatures by checking whether s^e ≡ H(m)[n] or not.