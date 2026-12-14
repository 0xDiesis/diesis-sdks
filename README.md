<div align="center">

<img src="https://github.com/0xDiesis/diesis/raw/main/docs/diesis.png" alt="Diesis" width="120">

<pre>
 ___ ___ ___ ___ ___ ___
|   \_ _| __/ __|_ _/ __|
| |) | || _|\__ \| |\__ \
|___/___|___|___/___|___/
 -  -  -  -  -  -  -  -
</pre>

**Language SDKs for Diesis**

Build apps, services, trading bots, and smart contracts with Diesis chain
definitions, system contract addresses, and generated bindings in your language.

Native token **DS** · Ethereum-compatible contracts · Independent SDK repositories

_Greek δίεσις: the smallest interval in music.<br>Diesis aims for the smallest interval between blocks._

</div>

---

## Choose an SDK

| Language | Repository and guide | Integration | What you get |
|---|---|---|---|
| JavaScript and TypeScript | [diesis-js](diesis-js/README.md) | viem; generated viem, wagmi, ethers, and web3.js bindings | Native RPC actions, classical and post-quantum signing helpers (`@diesis/sdk/pqc` for ML-DSA `0x70` and SLH-DSA, X-Wing shielded notes), contract bindings, addresses, and chain definitions. Package `@diesis/sdk`. |
| Python | [diesis-py](diesis-py/README.md) | web3.py | A Diesis client, native RPC methods, classical and post-quantum signing helpers (`diesis.pqc` for ML-DSA `0x70`, hybrid key binding, and SLH-DSA), contract ABIs, addresses, and chain definitions. Distribution `diesis-sdk`, import `diesis`. |
| Rust | [diesis-rs](diesis-rs/README.md) | alloy | Typed contract calls, events, errors, and tuples, with addresses and chain definitions. Crate `diesis`. |
| Go | [diesis-go](diesis-go/README.md) | go-ethereum | Contract ABIs, typed parameters, selectors, event topics, addresses, and chain definitions. Module `github.com/0xDiesis/diesis-go`. |
| Swift | [diesis-swift](diesis-swift/README.md) | web3swift | Contract ABIs and typed parameters, events, errors, and tuples, with addresses and chain definitions. Product `Diesis`. |
| Kotlin and Java | [diesis-kotlin](diesis-kotlin/README.md) | web3j | JVM contract bindings, typed arguments, events, errors, and tuples, with addresses and chain definitions. |
| F# | [diesis-fsharp](diesis-fsharp/README.md) | Nethereum | Contract bindings with reads, writes, ABI codecs, events, errors, and canonical chain data. |
| OCaml | [diesis-ocaml](diesis-ocaml/README.md) | Zarith and abi-typegen-runtime | Contract bindings and ABI codecs through a C bridge, with exact integers and application-supplied transport. |
| q/kdb+ | [diesis-q](diesis-q/README.md) | abi-typegen-runtime | Event schemas, tables, and lossless log decoding for analytics. |
| Solidity | [diesis-sol](diesis-sol/README.md) | Foundry or Hardhat | Contract interfaces with structs, events, and errors, plus system address and chain ID constants. |

Use `git submodule update --init --recursive` for a new checkout. Install individual packages from reviewed releases. Local Names and error helpers require verified prebuilt packages until published. See the [route and action matrix](diesis-js/docs/route-action-matrix.md) before choosing a transport.

Use [canonical chain data](diesis-js/canonical.json). Check your deployment's chain ID before signing. A configured URL does not establish availability. Resolve dynamic addresses such as `IValidatorShare` per validator.

## Contract generation

See [contract provenance](contracts-provenance.json) for artifact identities and [preview generation](scripts/generate-preview-sdks.py) for the shared runtime languages.

The Rust, Go, Swift, Kotlin, F#, OCaml, q, and Solidity generators default to
`../../diesis-core/diesis/contracts` from the SDK root. For a standalone checkout,
set `DIESIS_CONTRACTS_DIR` to a contracts source checkout with compiled artifacts.
Build with that repository's compiler wrapper and instructions.

TypeScript and Python require independently qualified artifacts and an explicitly
verified generator executable. Follow their code generation guides for the
required absolute paths and provenance checks:
[TypeScript](diesis-js/scripts/CODEGEN.md) and [Python](diesis-py/scripts/CODEGEN.md).

Pin one exact abi-typegen release across generators and regenerate together.

When upgrading, keep the OCaml and q shared runtime libraries at the matching
abi-typegen-runtime release. Run each affected SDK's generation check, compilation,
codec tests, and consumer checks before recording new submodule pins.

## Development and pinning

Offline codec fixtures cannot establish deployed RPC, signing or receipt behavior.

For a coordinated update, validate and publish changed SDK commits first, then
record their gitlinks here. Verify every child commit is available from its
remote before publishing the parent pin. Applications that depend directly on an
SDK also need their own dependency pins and lockfiles updated and checked.

## Related repositories

- [Diesis Core](https://github.com/0xDiesis/diesis-core) coordinates the node,
  execution-client base, and benchmark harness.
- [Diesis contracts](https://github.com/0xDiesis/diesis-contracts) supplies the
  Solidity source and compiled artifacts used by SDK generation.
- [abi-typegen](https://github.com/doublesharp/abi-typegen) supplies the binding
  generators and shared native runtime.
