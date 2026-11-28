# Baldur's voice for MyVoice

This repo holds one encrypted file: Baldur's writing voice for
[MyVoice](https://github.com/baldur/MyVoice). `voice.age` is a MyVoice
profile sealed with an age post-quantum key (ML-KEM-768 + X25519). Only
the holder of the private key can open it. `voice.pub` is the public key
that seals it.

    myvoice unlock https://github.com/baldur/myvoice-baldur      # needs the key
