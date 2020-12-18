**Blind DSA signatures** [[7]](https://github.com/clecap/sector-coop/wiki/reference/7)<br>
The system parameters consist of a prime p, a prime factor q of p - 1, and an element g ∈ Zp^* of order q. The signer's private key is a random element
 x ∈ Zq, while the corresponding public key is y = g^*(mod p). To sign a message m, which is an integer relatively prime to q, the signer selects randomly k ∈ Zq, and computes R, r, and s given by:
           
            R = g^k (mod p) 
            r = R (mod q)   
            s = km + rx (mod q) 
The pair (r, s) is the signature of the message m. To check its validity, the receiver computes <br>

           T = (g^s y^-r)^(m-1) (mod p) 

where m^-1 denotes the inverse of m modulo q, and verifies that the following equality holds: <br>

           r = T (mod q). 

