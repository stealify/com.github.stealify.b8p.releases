# Contents

# Build Artifacts all agains b8g_abi as *-b8g builds cross 5 os matrix 
- libb8g (designed to get integrated via cpp or the b8g_abi.h)
  - exposing only run with capability token generation postneumann turing implementation AwesomeOs Core! exposes b8g_abi.h
- node-b8g => fullfills: ECMAScript Compatible Winter Runtime Standard
  - combines libv8 + libuv + nodejs standard api + abi
- libv8 + backward compatible fast ffi (no trampoline)
  - exposing only ffi via b8g_abi framed as loadModule("specifier").call()
  - v8 gets used only as in memory linker for modules the other functionality is pure for legacy compat to old js based browsers eg chromium, google chrome, internet explorer.... 
- libuv
  - gives multi process/task async handlers and abstractions in a single io ring.
- stealify-oci
  - everything to build and run 
 
## Core Stack
- shell-b8g => a Shell implementation based on libb8g and b8g_abi allows you to create interactive and none interactive sessions
  - implements oci container management 
- shell-v8-b8g => a Successor to just-js/{just-js,smol,lo} implements a v8 based repl that is cross platform arch posix compatible.
- node-b8g => is 1:1 node but build for the b8g architecture and with code reuse in mind.
- b8g-node => the b8g.node module it allows to execute libb8g_loadmodule(specifier,cpabilityToken)
- shell-osmium => The Default Gui Graphical User Interface.
  - Osmium (symbol Os, atomic number 76) is a hard, brittle, bluish-white transition metal in the platinum group
  - the densest naturally occurring element on Earth, with a density of about 22.59 g/cm³
 
