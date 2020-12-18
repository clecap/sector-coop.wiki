**Blind Signature**

A blind signature[[5]](https://github.com/clecap/sector-coop/wiki/reference/5) is a form of digital signature in which the content of a message is disguised(blinded) before it is signed. The resulting blind signature can be publicly verified against the original, unblinded message in the manner of a regular digital signature.<br>

**Functions**

The following three functions make up the blind signature cryptosystem:<br>
(a) A signing function s' Known only to the signer, and the corresponding publically known inverse s, such that s(s'(x))=x and s give no clue about s'.<br>
(b) A commuting function c and its inverse c', both known only to the provider, such that c'(s'(c(x)))=s'(x) and c(x) and s' give no clue about x.<br>
(c) A redundancy checking predicate r, that checks for sufficient redundancy to make the search for valid signatures impractical.<br>

**Protocol**

(a) Provider chooses x at random such that r(x), forms c(x), and supplies c(x) to signer.<br>
(b) Signer signs c(x) by applying s' and returns the signed matter s'(c(x)) to provider.<br>
(c) Provider strips signed matter by application of c', yielding c'(s'(c(x)))=s'(x).<br>
(d) Anyone can check that the stripped matter s'(x) was formed by the signer, by applying the signer's public key s and checking that r(s(s'(x))).<br>

**Properties**

(a) Digital signature: Anyone can check that a stripped signature s'(x) was formed using the signer's private key s'.<br>
(b) Blind signature: signer knows nothing about the correspondence between the elements of the set of stripped signed matter s'(xi) and the elements of the set of unstripped signed matter s'(c(xi)).<br>
(c) Conservation of signatures: provider can create at most one stripped signature for each thing signed by the signer ( i.e. even with s'(c(x1)) ... s'(c(xn)) and choice of c, c', and xi, it is impractical to produce s'(y), such that r(y) and y!=xi

