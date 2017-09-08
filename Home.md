WebAssembly off-chain and on-chain interpreter

Installation of the off-chain interpreter

These instructions were tested on Ubuntu 17.04.

First install dependencies
```
apt-get install -y wget gcc ocaml opam libzarith-ocaml-dev m4 pkg-config zlib1g-dev
opam init -y
eval $(opam config env)
```

Then go to the `interpreter` directory of the repo
```
cd interpreter
make
```

This should generate the executable `wasm` in the `interpreter` directory.

Testing:
```
./wasm -m ../test/core/fac.wast
```
If there are no errors, it means that the tests were passed.

```
./wasm -t -m ../test/core/fac.wast
```

This command will print the trace messages, it will basically output every instruction that the interpreter runs.

Outputting proofs:
```
./wasm -step 4 -m ../test/core/fac.wast
```

