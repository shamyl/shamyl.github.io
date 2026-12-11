---
title: "RISC-V Becomes an ISO/IEC International Standard: What It Means for Builders, Educators and Developing Markets"
date: 2026-12-12
description: "ISO/IEC has ratified the RISC-V ISA manuals as international standard ISO/IEC 26791, making RISC-V the only instruction set architecture with formal international standard status. Here is what this means for hardware builders, educators, procurement, and technology teams in developing countries."
tags: ["RISC-V", "open-source", "hardware", "ISA", "ISO", "processors", "developing-countries"]
featured: true
seoTitle: "RISC-V ISO/IEC 26791: What ISA International Standard Means"
seoDescription: "RISC-V ISA manuals ratified as ISO/IEC 26791 international standards. What it means for hardware builders, educators, procurement, and developing-country technology teams."
canonical: "https://shamylmansoor.com/blog/risc-v-isa-iso-iec-26791-international-standard-what-it-means/"
dateModified: "2026-12-12"
---

On December 11, 2026, RISC-V International announced that ISO/IEC JTC 1 — the joint technical committee responsible for foundational IT standards like JPEG, MPEG, C, and C++ — has ratified the RISC-V ISA manuals as international standards. They will be published as ISO/IEC 26791-1 (Unprivileged Architecture) and ISO/IEC 26791-2 (Privileged Architecture). Both ballots passed with 100% approval and no comments through the committee's "one country, one vote" process. This makes RISC-V the only instruction set architecture ratified as an international standard. For hardware engineers, educators, and technology teams in developing countries, the implications go well beyond ceremony.

## In Brief

- RISC-V ISA manuals have been ratified as ISO/IEC 26791 Parts 1 and 2, giving the open ISA formal international standard status
- RISC-V International was accepted as a Recognized Submitter by ISO/IEC JTC 1 in October 2025, enabling the submission
- The specifications remain freely accessible — the PAS adoption pathway preserves open access while adding institutional permanence
- Government agencies and regulated industries can now specify RISC-V in procurement tenders that require ISO/IEC standards
- The ratification creates a definitive reference against fragmentation, distinguishing compliant implementations from non-standard forks
- RISC-V International is working on official translations, starting with Chinese, and plans to bring future extensions into the ISO/IEC process

## What RISC-V Is, and Why the ISA Matters

RISC-V is an open instruction set architecture — the specification that defines the contract between hardware and software at the processor level. It originated as an academic project at UC Berkeley in 2010, led by Krste Asanović, David Patterson, and colleagues, and was released as a freely usable standard to encourage processor innovation without the licensing fees and restrictions associated with proprietary ISAs like ARM or x86.

The ISA defines the set of instructions a processor can execute, the registers it uses, the memory model, and the privileged operations available to operating systems and hypervisors. Volume I of the specification covers unprivileged architecture — the instructions available to user-level code and compilers. Volume II covers privileged architecture — the system-level features used by operating system kernels and virtualization layers.

Unlike proprietary ISAs, RISC-V is modular. A base integer instruction set (RV32I, RV64I, or RV128I) can be extended with optional extensions for floating-point, vector processing, cryptography, compressed instructions, and more. This modularity lets designers build minimal cores for embedded devices or feature-rich processors for data centers, all using the same foundational ISA.

## What Just Happened: From Open Specification to International Standard

RISC-V specifications have always been publicly available. What changed on December 11, 2026 is the formal status of those specifications within the international standards system.

In October 2025, RISC-V International was formally accepted as a Recognized Submitter by ISO/IEC JTC 1 — the same body that manages standards for JPEG, MPEG, C, and C++. This status, achieved through the Publicly Available Specification (PAS) adoption process, allowed RISC-V International to submit its existing specifications for ratification as ISO/IEC international standards without rewriting them or transferring copyright.

The ratification means the RISC-V ISA manuals will be published as ISO/IEC 26791-1 and ISO/IEC 26791-2. Crucially, the specifications remain freely downloadable. The PAS pathway preserves open access while adding the institutional weight of an ISO/IEC designation.

According to Lu Dai, Chair of RISC-V International, the ratification "reflects our commitment to open collaboration, customer-focused standards development, and international standardization." Andrea Gallo, CEO of RISC-V International, said the move "will further accelerate adoption and innovation, giving developers and enterprises around the world the certainty they need to build on an open foundation with long-term stability."

## Why International Standard Status Changes Things

Being an open specification and being an international standard are not the same. The distinction matters in several concrete ways.

### Government and Regulated Procurement

Government agencies, telecom operators, and sovereign infrastructure programs frequently require ISO/IEC standards in their technical tenders. This is not a preference — it is often a legal or regulatory requirement. Before this ratification, a government procurement officer who wanted to specify RISC-V in a tender could not point to an ISO/IEC standard number. Now they can. This opens the door for RISC-V to appear in public-sector RFQs, defense contracts, and regulated industry specifications where it previously could not.

For countries building sovereign semiconductor capability — including India, China, and several European nations — the ability to reference RISC-V as an ISO/IEC standard simplifies the policy and procurement justification. It removes the argument that RISC-V is merely an industry consortium specification rather than a recognized international standard.

### Long-Lifecycle Investment Security

Automotive, aerospace, medical, and industrial systems often have deployment lifecycles of 10 to 30 years. Engineers designing a chip for a medical device that will be in service through 2045 need assurance that the ISA will not change unpredictably or become subject to a single vendor's roadmap decisions. ISO/IEC ratification provides a stable, internationally governed reference point that is independent of any single company's commercial strategy.

### Preventing Fragmentation

Open ISAs carry a risk: anyone can fork them. Without a definitive reference, incompatible variations can emerge, fragmenting the ecosystem. The ISO/IEC ratification creates a clear boundary between the approved RISC-V ISA and non-compliant derivatives. This is not a legal prohibition against building non-standard extensions — RISC-V's design explicitly allows custom extensions — but it gives toolchain developers, software vendors, and procurement teams a definitive reference to test against.

### Supply Chain Resilience

An ISO/IEC standard is governed globally, not by a single company or jurisdiction. For technology teams concerned about export controls, licensing changes, or geopolitical supply chain disruption — concerns that have intensified around proprietary ISA licensing in recent years — an internationally standardized ISA offers structural protection. Multiple suppliers can implement the same standard without dependency on a single IP vendor.

## What This Means for Education and STEAM Programs

For educators teaching computer architecture, embedded systems, or hardware design, RISC-V's ISO/IEC status has practical implications.

RISC-V is already being adopted in university courses worldwide because students can study, simulate, and even implement the ISA without licensing barriers. The free RISC-V Fundamentals course and the Porting Software to RISC-V course (LFD114), both available through RISC-V International's training program, provide self-paced learning paths at no cost.

The ISO/IEC designation strengthens the case for universities — particularly in developing countries — to adopt RISC-V in their computer engineering curricula. A course teaching RISC-V is now teaching an internationally recognized standard, not just a community specification. That distinction matters for accreditation bodies, for employers evaluating graduates, and for institutions seeking alignment with international engineering standards.

For STEAM education platforms that introduce students to computing fundamentals, the concept of an open, internationally standardized processor architecture is itself a teaching opportunity. Understanding that the rules governing a processor are publicly defined, freely accessible, and internationally governed is a lesson in how open standards shape technology.

## What This Means for Developing Countries and Pakistan

The RISC-V ISO/IEC ratification is particularly significant for developing countries pursuing semiconductor capability or digital sovereignty.

Pakistan does not currently have a domestic semiconductor fabrication industry, but the country has growing expertise in chip design, embedded systems, and IoT — areas where RISC-V adoption is accelerating. Pakistani universities including NUST, LUMS, and FAST have active computer engineering programs whose graduates work in embedded systems, FPGA design, and processor verification. RISC-V provides a pathway for these institutions to engage with cutting-edge processor architecture without the licensing costs that have historically restricted such work to well-funded institutions.

For Pakistani technology companies building IoT devices, industrial controllers, or robotics platforms, RISC-V offers an alternative to licensing proprietary ISAs for custom silicon or FPGA-based designs. The ISO/IEC standard status makes it easier to justify RISC-V selection in projects that require regulatory compliance or government procurement alignment.

More broadly, the ratification matters for any country that wants to build domestic chip design capability without becoming dependent on a foreign proprietary ISA provider. India's semiconductor mission, China's domestic processor initiatives, and various European sovereign computing programs are all increasingly oriented around RISC-V. Pakistan's technology policy could similarly benefit from recognizing RISC-V as a strategically important open standard.

## Product Builder's Perspective

For product teams building hardware — whether educational robotics kits, IoT devices, or embedded controllers — the RISC-V ISO/IEC ratification reduces a specific category of risk.

When you build a product around a proprietary ISA, you accept that the ISA owner can change licensing terms, restrict exports, or discontinue product lines. These are not theoretical concerns; they are risks that hardware product teams have managed for decades. RISC-V's open standard already addressed the licensing cost issue. ISO/IEC ratification addresses the stability and institutional permanence issue.

For teams building [educational robotics platforms](/blog/choosing-educational-robotics-platform-schools-guide/) or [school robotics labs](/blog/school-robotics-lab-budget-setup-guide/), RISC-V is unlikely to replace microcontrollers like those from the Arduino ecosystem in the immediate term. But for teams designing custom boards, FPGA-based educational tools, or simulation environments that teach processor architecture, RISC-V is becoming the default starting point. The combination of open licensing, mature toolchain support, and now international standard status makes it a defensible architectural choice.

The [NASA HPSC processor project](/blog/nasa-hpsc-space-processor-risc-v-autonomous-spacecraft/), which uses RISC-V for autonomous spacecraft computing, demonstrates that the ISA is already being trusted in mission-critical environments. ISO/IEC ratification will expand that trust into automotive, medical, and industrial domains where formal standards compliance is a procurement requirement.

## What to Watch Next

Several developments will determine how much practical impact the ISO/IEC ratification has over the next 12–24 months:

- **Official translations.** RISC-V International is working on Chinese as the first official translation, with other languages likely to follow. This will broaden adoption in non-English-speaking markets.
- **Extension standardization.** RISC-V's technical working groups continue to develop new extensions (vector, cryptography, AI/ML accelerators). Bringing these into the ISO/IEC process will determine whether the international standard stays current with the ecosystem's evolution.
- **Procurement adoption.** Watch for government tenders and RFQs that reference ISO/IEC 26791. Early adopters will likely be in sovereign infrastructure, defense, and automotive sectors.
- **Toolchain and verification.** Expect RISC-V compliance testing and certification programs to reference the ISO/IEC standard, giving buyers a way to verify that chips meet the international standard.
- **University curriculum adoption.** Computer architecture courses that currently teach proprietary ISAs may increasingly include or switch to RISC-V, particularly in institutions where licensing proprietary ISA documentation has been a barrier.

## Sources

- [RISC-V ISA Manuals Ratified as ISO/IEC 26791 International Standards](https://riscv.org/blog/riscv-isa-iso-iec-26791-international-standard/) — RISC-V International, December 11, 2026
- [About RISC-V International](https://riscv.org/about/history/) — RISC-V International
- [RISC-V Ratified Specifications](https://riscv.org/specifications/) — RISC-V International
- [RISC-V Training and Certification](https://riscv.org/learn/) — RISC-V International
