<div align="center">

<img src="./assets/header.svg" width="100%" alt="pwvux"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=3200&pause=900&color=B22222&center=true&vCenter=true&width=700&lines=Business-logic+%26+authorization+vulnerabilities;DeFi+accounting+%26+economic+invariant+breaks;Reverse+engineering+binaries%2C+apps+%26+protocols;Senior+backend+engineer+turned+security+researcher" alt="Focus areas" />

**Trust God. Fuzz Code.**

[![HackerOne](https://img.shields.io/badge/HackerOne-pwvuxsec-0D0D0D?style=flat-square&logo=hackerone&logoColor=B22222)](https://hackerone.com/pwvuxsec)
[![Sherlock](https://img.shields.io/badge/Sherlock-0x97-0D0D0D?style=flat-square&logoColor=B22222)](https://audits.sherlock.xyz/watson/0x97)
[![Code4rena](https://img.shields.io/badge/Code4rena-pwvux-0D0D0D?style=flat-square&logoColor=B22222)](https://code4rena.com/@pwvux)
[![X](https://img.shields.io/badge/X-@pwvuxsec-0D0D0D?style=flat-square&logo=x&logoColor=B22222)](https://x.com/pwvuxsec)
[![Site](https://img.shields.io/badge/chr0l.github.io-0D0D0D?style=flat-square&logo=githubpages&logoColor=B22222)](https://chr0l.github.io/)

</div>

---

### About

Security researcher specializing in **logic vulnerabilities**: the bugs that live in the gap between how a system is *designed* to behave and how it *actually* behaves. Scanners and AI tools catch the patterns; I focus on what they miss: broken invariants, flawed state transitions, and authorization that holds in the happy path but fails at the edges.

Background as a **senior backend engineer**: I have built the kind of systems I now break, which shapes how I read code and threat-model architecture.

---

### Track Record

<div align="center">

| **6** valid findings | **Top 5** contest finish | **Top 10** ×2 | **Top 25** ×5 |
|:---:|:---:|:---:|:---:|

</div>

#### Selected Findings

| Severity | Protocol | Finding | Class |
|:---:|---|---|---|
| ![M](https://img.shields.io/badge/Medium-8B0000?style=flat-square) | Summer.fi Governance v2 | [Unbacked xSUMR minting after token recall](https://audits.sherlock.xyz/contests/1176/voting/365) | Supply / accounting |
| ![M](https://img.shields.io/badge/Medium-8B0000?style=flat-square) | Monolith Stablecoin Factory | [Debt write-off deletion creates unbacked stablecoin supply](https://audits.sherlock.xyz/contests/1212/voting/363) | Solvency |
| ![M](https://img.shields.io/badge/Medium-8B0000?style=flat-square) | Index Fun Order Book | [Precision loss in payment calculations breaks economic invariants](https://audits.sherlock.xyz/contests/1197/voting/101) | Economic invariant |
| ![M](https://img.shields.io/badge/Medium-8B0000?style=flat-square) | stNXM by EaseDeFi | [Missing tranche tracking after `extendDeposit()` underreports assets](https://audits.sherlock.xyz/contests/1203/voting/212) | State accounting |
| ![V](https://img.shields.io/badge/Valid-4D4D4D?style=flat-square) ×2 | Fluid (Code4rena) | [2 valid findings · ranked #10](https://code4rena.com/audits/2025-08-fluid) | Lending protocol |

---

### Expertise

<table>
<tr>
<td width="33%" valign="top">

**🌐 Application & API Security**
- Broken object / function-level authz (BOLA · BFLA)
- Multi-tenant isolation & cross-org access
- Business-logic abuse: roles, invites, billing, workflows
- AI agent security: prompt injection → tool abuse

</td>
<td width="33%" valign="top">

**⛓️ Smart Contract Security**
- Accounting, solvency & supply integrity
- Economic & invariant violations in DeFi
- Precision and rounding exploitation
- Stateful fuzzing & invariant testing

</td>
<td width="33%" valign="top">

**🔬 Reverse Engineering**
- Static & dynamic binary analysis
- Mobile app reversing to expose hidden APIs
- Runtime instrumentation & hooking
- Network protocol & traffic analysis

</td>
</tr>
</table>

---

### Methodology

```
1. Model      →  map trust boundaries, roles, state and invariants
2. Question   →  list assumptions the system relies on, then attack each one
3. Reverse    →  binaries, apps and traffic to uncover hidden attack surface
4. Fuzz       →  invariant & stateful fuzzing to stress what reasoning flags
5. Prove      →  minimal, reproducible PoC with concrete impact
6. Report     →  clear root cause, impact and remediation
```

---

### Arsenal

| Domain | Tools |
|---|---|
| **Languages** | ![Solidity](https://img.shields.io/badge/Solidity-0D0D0D?style=flat-square&logo=solidity&logoColor=B22222) ![Rust](https://img.shields.io/badge/Rust-0D0D0D?style=flat-square&logo=rust&logoColor=B22222) ![Python](https://img.shields.io/badge/Python-0D0D0D?style=flat-square&logo=python&logoColor=B22222) ![Go](https://img.shields.io/badge/Go-0D0D0D?style=flat-square&logo=go&logoColor=B22222) ![JavaScript](https://img.shields.io/badge/JavaScript-0D0D0D?style=flat-square&logo=javascript&logoColor=B22222) ![PHP](https://img.shields.io/badge/PHP-0D0D0D?style=flat-square&logo=php&logoColor=B22222) ![C](https://img.shields.io/badge/C-0D0D0D?style=flat-square&logo=c&logoColor=B22222) ![C++](https://img.shields.io/badge/C%2B%2B-0D0D0D?style=flat-square&logo=cplusplus&logoColor=B22222) ![Assembly](https://img.shields.io/badge/Assembly-0D0D0D?style=flat-square&logoColor=B22222) |
| **Web & API** | ![Burp Suite](https://img.shields.io/badge/Burp%20Suite-0D0D0D?style=flat-square&logo=burpsuite&logoColor=B22222) ![Caido](https://img.shields.io/badge/Caido-0D0D0D?style=flat-square&logoColor=B22222) |
| **Smart Contracts** | ![Foundry](https://img.shields.io/badge/Foundry-0D0D0D?style=flat-square&logoColor=B22222) ![Echidna](https://img.shields.io/badge/Echidna-0D0D0D?style=flat-square&logoColor=B22222) ![Slither](https://img.shields.io/badge/Slither-0D0D0D?style=flat-square&logoColor=B22222) |
| **Reverse Engineering** | ![Ghidra](https://img.shields.io/badge/Ghidra-0D0D0D?style=flat-square&logoColor=B22222) ![IDA](https://img.shields.io/badge/IDA%20Free-0D0D0D?style=flat-square&logoColor=B22222) ![Frida](https://img.shields.io/badge/Frida-0D0D0D?style=flat-square&logoColor=B22222) |
| **Network** | ![Wireshark](https://img.shields.io/badge/Wireshark-0D0D0D?style=flat-square&logo=wireshark&logoColor=B22222) ![Nmap](https://img.shields.io/badge/Nmap-0D0D0D?style=flat-square&logoColor=B22222) ![Metasploit](https://img.shields.io/badge/Metasploit-0D0D0D?style=flat-square&logoColor=B22222) |
| **AI Red Teaming** | ![PyRIT](https://img.shields.io/badge/PyRIT-0D0D0D?style=flat-square&logoColor=B22222) ![garak](https://img.shields.io/badge/garak-0D0D0D?style=flat-square&logoColor=B22222) ![Promptfoo](https://img.shields.io/badge/Promptfoo-0D0D0D?style=flat-square&logoColor=B22222) |
| **Environment** | ![Linux](https://img.shields.io/badge/Linux-0D0D0D?style=flat-square&logo=linux&logoColor=B22222) ![Docker](https://img.shields.io/badge/Docker-0D0D0D?style=flat-square&logo=docker&logoColor=B22222) |

---

<div align="center">

**Open to private audits and security reviews.**
Reach out via [X](https://x.com/pwvuxsec) or `your-security-email@domain`

<img src="./assets/footer.svg" width="100%" alt=""/>

</div>
