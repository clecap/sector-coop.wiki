### Public key encryption [[12]](https://github.com/clecap/sector-coop/wiki/reference/12)
Public key encryption, or public-key cryptography, is a method of encrypting data with two different keys and making one of the keys, the public key, available for anyone to use. The other key is known as the private key. Data encrypted with the public key can only be decrypted with the private key, and data encrypted with the private key can only be decrypted with the public key.
### How does public-key encryption work?
**Case 1: Symmetric cryptography**

Imagine a trunk with a lock that two people, Bob and Alice, use to ship documents back and forth. A typical lock has only two states: locked and unlocked. Anyone with a copy of the key can unlock the trunk if it's locked, and vice versa. When Bob locks the trunk and sends it to Alice, he knows that Alice can use her copy of the key to unlock the trunk. This is essentially how what's known as **symmetric cryptography** works: one secret key is used for both encrypting and decrypting, and both sides of a conversation use the same key.

**Case 2: Public key encryption**

Imagine three states of the trunk lock :
* A. Locked, the key turned all the way to the left
* B. Unlocked, in the middle.
* C. Locked, the key turned all the way to the right.

![public key ](https://github.com/clecap/sector-coop/blob/main/identity-group/sequence-diagram/public%20key%20encrypt.png)

Instead of one key, two keys go with this lock:

* Key No. 1 can only turn to the left
* Key No. 2 can only turn to the right

This means that if the trunk is locked and the key is turned to position A, only key No. 2 can unlock it by turning right, to position B (unlocked). If the trunk is locked in position C, only key No. 1 can unlock it by turning the lock left, to position B.

In other words, either key can lock the trunk – but once it is locked, only the other key can unlock it.

Now let's say Bob makes a few dozen copies of key No. 2, the key that only turns right, and shares them with everyone he knows and anyone who wants a copy, making it his public key. He keeps key No. 1 for himself – it's his private key. What does this accomplish?

1.Alice can send Bob confidential data via the trunk and be confident that only Bob can unlock it. Once Alice has locked the trunk with the public key, which turns from left to right, only a key that can turn right to left can unlock it. That means only Bob's private key can unlock it.

2. Alice can be sure that the trunk is actually from Bob, and not an impersonator if it's locked with his private key. There's only one key that can lock the trunk so that the lock is in position A, or turned all the way to the left: Bob's private key. True, anyone can unlock it with the public key by turning the key to the right, but it's guaranteed that the trunk is from Bob.

Substitute plaintext data for the trunk and cryptographic keys for the physical keys from this analogy, and this is how public key cryptography works. Only the owner of the private key can encrypt data so that the public key decrypts it; meanwhile, anyone can encrypt data with the public key, but only the owner of the private key can decrypt it.


