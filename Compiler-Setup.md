1. Download both repositories.

[Arc Mist Base](https://github.com/arcmist/arcmist)  
[Arc Mist Bitcoin](https://github.com/arcmist/bitcoin)

2. Download a repository containing secp256k1. I used Bitcoin ABC's repository. Pieter Wuille implemented the secp256k1 code.

[Bitcoin ABC secp256k1](https://github.com/Bitcoin-ABC/bitcoin-abc/tree/master/src/secp256k1)

3. Build the Arc Mist Base and secp256k1 libraries. Update the Arc Mist Bitcoin makefile to reference your locations for those libraries.

4. You should be ready to build from the makefile.
