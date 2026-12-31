```shell
# Docker
clear && docker build -t physx-dev .
clear && docker run -it --rm --name physx-dev-container --entrypoint /bin/bash -v ${PWD}:/src physx-dev

# Build twice, for browser and Node, by toggling `-sENVIRONMENT=` between `web,worker` and `node,worker`
# in `./PhysX/physx/source/compiler/cmake/emscripten/PhysXWasmBindings.cmake`
# Copy `./dist/physx-js-webidl.mjs` out after the 1st build, since the 2nd overwrites it
./generate.sh
./make.sh

# Generate types
npx --yes webidl-dts-gen -e -n PhysX -i PhysX/physx/source/webidlbindings/src/wasm/PhysXWasm.idl -o dist/index.d.ts
```
