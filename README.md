<h2>Hi, I'm Kaushal 👋</h2>

<p>
I contribute to <b>Bitcoin infrastructure in Rust</b>. I'm a final-year undergrad at <b>IIT Roorkee</b>.
</p>

- 🔧 Most of my recent work fixes things that broke with **Bitcoin Core 32**. I found that its wallet RPCs now return PSBTv2 and fixed it in rust-payjoin. I also started Core 32 support in `corepc` (the maintainer finished it in one PR and credited my initial work) and in `bitcoind-async-client`.
- 🕶️ I've been working through **Silent Payments (BIP-352)**. I wrote my own sender and scanner against the official test vectors and use them to test other people's BIP-352 work.
- 🌱 I'm working on **Floresta** (Utreexo node), cleaning up lints one crate at a time.
- 🧰 Background: backend and AI systems in Python/FastAPI, deployed with Docker.

📫 [X](https://x.com/kaushaladitya17) · [LinkedIn](https://www.linkedin.com/in/aditya-kaushal-931a78297/) · adityakaushal828@gmail.com

### Selected contributions

<table>
  <tr><th>Project</th><th>Contribution</th><th></th></tr>
  <tr>
    <td><a href="https://github.com/payjoin/rust-payjoin">rust-payjoin</a></td>
    <td><a href="https://github.com/payjoin/rust-payjoin/pull/2058">Request v0 PSBTs from Bitcoin Core 32</a> (fixes <a href="https://github.com/payjoin/rust-payjoin/issues/2054">#2054</a>, which I reported)</td>
    <td><code>merged</code></td>
  </tr>
  <tr>
    <td><a href="https://git.rust-bitcoin.org/rust-bitcoin/corepc">corepc</a></td>
    <td><a href="https://git.rust-bitcoin.org/rust-bitcoin/corepc/pulls/778">types: preserve v28 wallet mempool conflicts</a></td>
    <td><code>merged</code></td>
  </tr>
  <tr>
    <td><a href="https://git.rust-bitcoin.org/rust-bitcoin/corepc">corepc</a></td>
    <td><a href="https://git.rust-bitcoin.org/rust-bitcoin/corepc/pulls/784">Bitcoin Core 32.1 framework</a>, continued by the maintainer in <a href="https://git.rust-bitcoin.org/rust-bitcoin/corepc/pulls/794">#794</a> with credit</td>
    <td><code>credited</code></td>
  </tr>
  <tr>
    <td><a href="https://git.rust-bitcoin.org/rust-bitcoin/corepc">corepc</a></td>
    <td><a href="https://git.rust-bitcoin.org/rust-bitcoin/corepc/pulls/774">types: support Bitcoin Core 32 gettransaction responses</a></td>
    <td><code>open</code></td>
  </tr>
  <tr>
    <td><a href="https://github.com/alpenlabs/bitcoind-async-client">bitcoind-async-client</a></td>
    <td><a href="https://github.com/alpenlabs/bitcoind-async-client/pull/184">Support Core 32 wallet transaction responses</a> + regression tests</td>
    <td><code>open</code></td>
  </tr>
  <tr>
    <td><a href="https://github.com/getfloresta/Floresta">Floresta</a></td>
    <td><a href="https://github.com/getfloresta/Floresta/pull/1537">chore(mempool): deny <code>as_conversions</code> outside tests</a></td>
    <td><code>open</code></td>
  </tr>
</table>

### Reviews & testing

<table>
  <tr><th>Project</th><th>PR</th><th>What I did</th></tr>
  <tr>
    <td><a href="https://github.com/bitcoin/bips">bips</a></td>
    <td><a href="https://github.com/bitcoin/bips/pull/2323">BIP-352: test vectors for malleated p2pkh pubkey extraction</a></td>
    <td>tested against my own BIP-352 implementation · <code>merged</code></td>
  </tr>
  <tr>
    <td><a href="https://github.com/bitcoindevkit/bdk-sp">bdk-sp</a></td>
    <td><a href="https://github.com/bitcoindevkit/bdk-sp/pull/80">enforce BIP352 K_MAX per-scan-key recipient limit</a></td>
    <td>tested review, found a test-vector harness bug</td>
  </tr>
  <tr>
    <td><a href="https://github.com/payjoin/rust-payjoin">rust-payjoin</a></td>
    <td><a href="https://github.com/payjoin/rust-payjoin/pull/2091">Document and validate mailroom config precedence</a></td>
    <td>tACK · <code>merged</code></td>
  </tr>
  <tr>
    <td><a href="https://github.com/payjoin/rust-payjoin">rust-payjoin</a></td>
    <td><a href="https://github.com/payjoin/rust-payjoin/pull/2096">Time out and cap OHTTP relay responses</a></td>
    <td>review · <code>merged</code></td>
  </tr>
  <tr>
    <td><a href="https://github.com/getfloresta/Floresta">Floresta</a></td>
    <td><a href="https://github.com/getfloresta/Floresta/pull/1497">fix(rpc): return validated height in getblockcount</a></td>
    <td>reproduced a functional-test failure · Concept ACK</td>
  </tr>
</table>

<details>
<summary><b>Bugs I've reported</b></summary>
<br>

- [rust-payjoin#2061](https://github.com/payjoin/rust-payjoin/issues/2061) — `payjoin-cli receive` fails on Core 32: `gettransaction` no longer returns `bip125-replaceable`
- [rust-payjoin#2084](https://github.com/payjoin/rust-payjoin/issues/2084) — `payjoin-mailroom` silently ignores unknown config keys
- [Floresta#1538](https://github.com/getfloresta/Floresta/issues/1538) — build docs list an outdated minimum Rust version

</details>

### Projects

- **[PairClear](https://github.com/AdityaKaushal17/PairClear)**: built for ETHGlobal Agentic Markets. Agents reconcile, quote a Uniswap v3 pool, and settle onchain by themselves.
- **[tool-calling-agent](https://github.com/AdityaKaushal17/tool-calling-agent)**: FastAPI + LangGraph + Celery + Redis + Postgres agent with guardrails and an eval harness.

### Toolbox

![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
<br>
![Bitcoin](https://img.shields.io/badge/Bitcoin_Core-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=for-the-badge&logo=ethereum&logoColor=white)
![Foundry](https://img.shields.io/badge/Foundry-1C1C1C?style=for-the-badge)
![Hardhat](https://img.shields.io/badge/Hardhat-FFF100?style=for-the-badge&logoColor=black)
![ethers.js](https://img.shields.io/badge/ethers.js-2535A0?style=for-the-badge)
<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

<!--
Add an Ethereum row to "Selected contributions" once a Reth/Lighthouse PR is open:
  <tr><td><a href="https://github.com/paradigmxyz/reth">reth</a></td><td><a href="PR_URL">TITLE</a></td><td><code>open</code></td></tr>
-->
