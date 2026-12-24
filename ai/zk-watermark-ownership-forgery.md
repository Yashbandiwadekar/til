# A Zero-Knowledge Proof Can Prove the Wrong Thing

**What:** A model owner can hide a watermark in a neural network's weights, then use a
zero-knowledge (ZK) proof to show "I know a secret key that extracts my signature" without
revealing the key. But if the key was never **committed in advance**, a thief can make up a
key that also works and prove that instead.

**Why it matters:** The proof is mathematically valid both times. ZK proves the *statement*,
and "I know a key that works" is weaker than "I am the owner". Because the key stays hidden,
nobody can see that it was invented afterwards.

## Details

**The forgery.** Extraction is roughly `signature = sign(key x weights)`. The weights are
fixed, so a thief can choose a signature and solve for a matching key. No training needed.

In my MNIST demo:
- The forged key extracted the thief's message with **zero bit errors**, even from a model
  that was never watermarked.
- The forged proof **verified under the owner's own verification key**.

**The fix: commit to a seed when embedding.**

```
at embedding:   publish H(seed || owner) with a timestamp
                key       = derive(seed, "key")
                signature = derive(seed, "signature")
at dispute:     prove the key and signature came from the committed seed
```

*Both* values must come from the seed. If the signature is left free, the thief picks any
seed, computes the key, and claims whatever signature falls out.

| Setup | Thief's success |
|---|---|
| Signature chosen freely | 1000 of 1000 |
| Key and signature both derived from the seed | 0 of 20,000 tries |

**Limits:**
- 0 of 20,000 isn't proof of security. At 64 bits with my error tolerance, brute force is
  only about 2^32 work, which a GPU can do. At 256 bits it is about 2^120.
- The **timestamp** still matters. It is what shows the owner committed first.
- Committing inside the proof was expensive: proving went from 0.63 s to about 36 s.
- Deriving the values from the seed *inside* the ZK circuit is still to do. So far the
  circuit only commits to the key and signature directly.

## Source

My final-year project on OWASP AI Model Watermarking (PyTorch and EZKL). The published scheme
I studied, ZKROWNN, assumes an honest-but-curious prover, so this attack is outside its stated
threat model. It is a limit of that assumption, not a bug in their work.
