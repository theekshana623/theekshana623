<!-- ============ HEADER ============ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,100:76B900&height=200&section=header&text=Theekshana%20Kusal&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Offensive%20Security%20Researcher%20%C2%B7%20Exploit%20Developer&descAlignY=58&descSize=18" width="100%">
</p>

<p align="center">
  <a href="https://github.com/theekshana623">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=800&color=76B900&center=true&vCenter=true&width=600&lines=Memory-corruption+analysis+%26+fuzzing;Vulnerability+research+%26+coordinated+disclosure;Exploit+development+%26+reverse+engineering;I+prove+bugs%2C+I+don't+just+claim+them">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/focus-memory%20safety%20%26%20exploit%20dev-1f6feb?style=for-the-badge">
  <img src="https://img.shields.io/badge/method-fuzzing%20%2B%20ASan%2FUBSan-2da44e?style=for-the-badge">
  <img src="https://img.shields.io/badge/based%20in-Sri%20Lanka-dbab09?style=for-the-badge">
</p>

---

### 👋 About me

Offensive security researcher focused on **low-level system auditing** — finding and
**proving** memory-safety defects in real C / C++ / Go codebases through source review
and **coverage-guided fuzzing**, then driving each to a verified fix under **coordinated
disclosure**.

> My one rule: **evidence over hype.** Every finding I publish is reproduced under a
> sanitizer, traced to its real caller, and reported at the severity the proof supports —
> no inflated claims. That's what makes research trustworthy.

- 🔬 Vulnerability research & responsible disclosure
- 🧰 Exploit development & reverse engineering — Ghidra, IDA Pro, WinDbg, GDB, BinDiff
- 🧪 Custom fuzzing & crash-reproduction harnesses — libFuzzer, ASan/UBSan
- 🛡️ Red team & adversary simulation — Active Directory, EDR/AV evasion, cloud priv-esc
- 🎓 BSc Computer Systems Engineering & Robotics (in progress)

---

### 📌 Featured research

<table>
  <tr>
    <td width="50%" valign="top">

**[🟩 NVIDIA memory-safety research](https://github.com/theekshana623/Nvidia_)**

Source audit + ASan/UBSan fuzzing of `libnvidia-container`, `DCGM`, and
`nvidia-container-toolkit`. **5 confirmed defects** with verified fixes, honest
severities, and full trust-boundary analysis — under the NVIDIA VDP.

  </td>
    <td width="50%" valign="top">

**[🍎 Apple xar Mach-O research](https://github.com/theekshana623/Apple_)**

Integer-underflow → out-of-bounds read in the `xar` Mach-O parser (CWE-191→125).
Confirmed under AddressSanitizer, **with a working PoC**, reported to Apple Security
Research.

  </td>
  </tr>
  <tr>
    <td width="50%" valign="top">

**[🧪 GPU Container Escape & Linux Privesc Lab](https://github.com/theekshana623/gpu-container-escape-lab)**

Hands-on offensive lab: intentionally-vulnerable container-escape & Linux
privilege-escalation targets with working exploits (C/Python/Bash), modeling the
**NVIDIA Container Toolkit / CDI runtime-hook** attack surface (CVE-2024-0132 class).
Root-cause analysis + mitigations · **8/8 automated tests**.

  </td>
    <td width="50%" valign="top">

**🎯 Why it maps to NVIDIA data-center security**

Multi-tenant GPU clusters enforce the container↔host↔GPU boundary with Linux
namespaces, capabilities, and a privileged runtime hook. This lab drills exactly
those boundaries — the highest-value surface for GPU-infra offensive security.

  </td>
  </tr>
</table>

---

### 🧰 Tech stack

**Languages**
![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

**Reverse engineering & fuzzing**
![Ghidra](https://img.shields.io/badge/Ghidra-FF6B00?style=flat)
![IDA Pro](https://img.shields.io/badge/IDA%20Pro-191970?style=flat)
![GDB](https://img.shields.io/badge/GDB-A42E2B?style=flat&logo=gnu&logoColor=white)
![libFuzzer](https://img.shields.io/badge/libFuzzer-2da44e?style=flat)
![ASan/UBSan](https://img.shields.io/badge/ASan%2FUBSan-8957e5?style=flat)

**Offensive ops & infra**
![Kali](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat&logo=kalilinux&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp%20Suite-FF6633?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)

---

### 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=theekshana623&show_icons=true&theme=tokyonight&hide_border=true&count_private=true">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=theekshana623&layout=compact&theme=tokyonight&hide_border=true&langs_count=8">
</p>

<p align="center">
  <img height="165" src="https://streak-stats.demolab.com?user=theekshana623&theme=tokyonight&hide_border=true">
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=theekshana623&theme=tokyonight&no-frame=true&margin-w=8&column=7">
</p>

---

### 📫 Connect

<p align="center">
  <a href="mailto:theekshanakusal2004@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white">
  </a>
  <a href="https://github.com/theekshana623">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white">
  </a>
</p>

<p align="center">
  <sub>🔒 Research is for defensive, coordinated-disclosure purposes only. I test only systems I'm authorized to test.</sub>
</p>
