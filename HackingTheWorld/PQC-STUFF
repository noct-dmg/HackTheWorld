# NET-150 PQC Study Cheat Sheet

## Start here

**Main argument:** We already have standardized post-quantum algorithms. The hard part is moving real networks to them without breaking devices, applications, authentication, or communication between organizations.

Based on the latest supplied **Challenges of Global PQC Adoption-1.pdf**, including all five content pages and its seven references. Technical checks: **December 1, 2026**. This is a study companion, not a replacement paper or a deployment manual. It includes explanations and practice questions beyond the paper; those additions are identified by their purpose rather than presented as original research.

Public copy: student name, instructor name, class section, institutional details, private chat links, and local file paths are omitted. The source PDF is not bundled.

- **Five minutes:** read sections 1, 8, and 12.
- **Understand the mechanics:** read sections 3–7.
- **Practice answering questions:** use section 11, then the closed-book checks in section 13.
- **GitHub:** use this file as a repository README.
- **Apple Notes:** copy the companion `PQC-Study-Guide.txt` into a note. It contains the same study content, with tables converted into labeled entries and links written out. No special renderer is required.

## Contents

1. [Presentation quick reference](#1-presentation-quick-reference)
2. [Paper coverage map](#2-paper-coverage-map)
3. [Cryptography and the quantum threat](#3-cryptography-and-the-quantum-threat)
4. [ML-KEM and the first PQC standards](#4-ml-kem-and-the-first-pqc-standards)
5. [HTTPS and hybrid TLS](#5-https-and-hybrid-tls)
6. [Certificates, signatures, and PKI](#6-certificates-signatures-and-pki)
7. [Infrastructure and migration](#7-infrastructure-and-migration)
8. [Dates, statistics, and caveats](#8-dates-statistics-and-caveats)
9. [Acronyms](#9-acronyms)
10. [Definitions without jargon](#10-definitions-without-jargon)
11. [Hardball questions and answers](#11-hardball-questions-and-answers)
12. [Phrases to fix before presenting](#12-phrases-to-fix-before-presenting)
13. [Closed-book practice](#13-closed-book-practice)
14. [Sources and verification notes](#14-sources-and-verification-notes)

## 1. Presentation quick reference

### Thirty-second explanation

Post-quantum cryptography is cryptography designed to resist attacks from both ordinary computers and future quantum computers. It runs on ordinary hardware. My paper argues that having the algorithms is only the beginning. Organizations also need compatible software, certificates, equipment, vendors, and migration plans. HTTPS shows that deployment is possible, but upgrading one connection or one security function does not upgrade the entire system.

### The seven things to remember

1. **Shor threatens RSA and elliptic-curve cryptography.** It targets their underlying mathematics; it does not break every kind of encryption.
2. **Harvest now, decrypt later creates a reason to act early.** Data captured today may still be sensitive when quantum decryption becomes practical.
3. **ML-KEM establishes a shared secret.** Symmetric encryption protects the actual application data afterward.
4. **Signatures are a separate job.** ML-DSA supports signatures; ML-KEM alone does not identify the other party.
5. **Hybrid key agreement combines traditional and PQ methods.** It is not just a choice between them.
6. **Protection has boundaries.** Browser-to-proxy, proxy-to-origin, certificate authentication, and stored data are separate concerns.
7. **Migration is an operational project.** Inventory, prioritization, testing, vendor coordination, funding, and replacement all matter.

### Follow the presentation's argument

- **Threat:** explain RSA/ECC, Shor, and long-lived confidential information.
- **PQC in HTTPS/TLS:** explain ML-KEM and a hybrid exchange.
- **Certificates/PKI:** explain why encryption and authentication require separate work.
- **Infrastructure:** explain device limits, protocol messages, and dependencies.
- **Timeline/conclusion:** explain the UK milestones as planning targets and return to the thesis.

If stuck, use: **“That depends on which security function and which connection we mean.”** Then identify the algorithm, the protected hop, and the threat.

## 2. Paper coverage map

| Paper location | Major point | What to be ready to explain |
|---|---|---|
| Page 1 | Adoption is harder than algorithm availability | Interoperability and replacement across an installed base |
| Pages 1–2 | RSA/ECC and the quantum threat | Factoring, discrete logarithms, Shor, and sufficient quantum resources |
| Page 2 | Harvest now, decrypt later | Why information lifetime matters before an attack is practical |
| Page 2 | August 2024 standards; FIPS 203 | What ML-KEM does and why its assumptions differ |
| Page 2 | TLS and hybrid key agreement | ECDHE plus ML-KEM; RFC 10024's role |
| Page 3 | Cloudflare adoption gap | Two network hops and two different statistical denominators |
| Page 3 | Certificates and PKI | Identity, signatures, certificate validation, and ML-DSA |
| Page 3 | Larger keys/signatures | Bytes, encoding, bandwidth, memory, and handshake performance |
| Page 4 | Legacy equipment | Firmware/software upgrades versus device replacement |
| Page 4 | SSH, IPsec, DNSSEC | Different cryptographic roles and protocol constraints |
| Page 4 | Organizational dependencies | Discovery, third parties, compatibility, and service disruption |
| Page 4 | NIST IR 8547 | Transition report, finalized October 2026; not an algorithm specification |
| Page 5 | UK 2028/2031/2035 milestones | Discovery/planning, priority migration, then completion target |
| Page 5 | Global coordination and conclusion | Uneven capabilities, costs, and interdependent upgrades |
| Page 6 | Seven cited sources | Which source supports each kind of claim; see section 14 |

## 3. Cryptography and the quantum threat

### Four different jobs

| Job | Question it answers | Example |
|---|---|---|
| Encryption | Can outsiders read this? | AES encrypts data using a secret key |
| Integrity protection | Was this changed? | Authenticated encryption detects tampering |
| Key establishment | How do both sides obtain secret key material? | ECDHE or ML-KEM |
| Authentication | Who am I communicating with? | Certificate validation plus proof of private-key possession |

A hash produces a fixed-size digest. It is not reversible encryption. An unkeyed hash alone does not authenticate a message: an attacker who changes the message can also calculate a new hash.

**Symmetric cryptography:** the communicating parties use shared secret key material. It is efficient for bulk data.

**Asymmetric/public-key cryptography:** a public key and a related private key have different roles. Depending on the scheme, they support encryption, key establishment, or signatures. Do not assume every public-key scheme performs all three.

### What RSA and ECC rely on

RSA uses a modulus built from large primes; factoring that modulus permits recovery of the information needed to defeat RSA. This does not mean factoring is proven equivalent to every possible RSA attack.

ECC is a family, not one algorithm. ECDH/ECDHE establish secrets; ECDSA signs. In an elliptic-curve setting, calculating a public point from a private scalar is efficient. Recovering the scalar from the public point is the elliptic-curve discrete logarithm problem.

The relevant statement is **“no known efficient classical attack at appropriately chosen parameters,”** not “mathematically impossible to solve.”

### Shor versus Grover

Shor's algorithm gives polynomial-time quantum methods for factoring and discrete logarithms. That threatens RSA, finite-field Diffie–Hellman, and elliptic-curve systems on a sufficiently capable quantum computer. It is a targeted mathematical speedup, not a universal password-cracking button. [Shor's original research](https://arxiv.org/abs/quant-ph/9508027)

Grover's algorithm gives a quadratic speedup for unstructured search: roughly the square root of the classical search count. The simplified key-search model changes a 2^n search to about 2^(n/2) quantum queries. That is not a claim about actual attack time: circuit cost, error correction, and practical parallelism matter. AES is not vulnerable to Shor in the way RSA is. [Grover's original research](https://arxiv.org/abs/quant-ph/9605043)

**Qubit:** a quantum information unit. Useful quantum computation exploits controlled operations and interference; measuring a state does not reveal every possible answer. **Physical qubits** are hardware units; **logical qubits** are error-corrected units. A headline qubit count alone does not establish cryptanalytic capability.

### Harvest now, decrypt later

An adversary records encrypted traffic and the public handshake material, keeps it, and later attacks a vulnerable key-establishment method. If that reveals the session's key material, the adversary may decrypt the recording.

**Example:** a record must remain confidential for 15 years, replacement takes 5 years, and the organization considers a quantum threat within 10 years plausible. Waiting for an actual break leaves exposure. These numbers are a teaching scenario, not a forecast.

A useful planning relationship is: **confidentiality lifetime + migration time > time until the threat** means migration may already be urgent. Each input is uncertain.

**Forward secrecy caveat:** deleting ephemeral ECDHE secrets protects old sessions against later theft of a long-term authentication key. It does not prevent a future quantum attacker from solving the recorded ephemeral exchange itself. See the paper's threat discussion and [RFC 9958, section 7](https://www.rfc-editor.org/rfc/rfc9958.html#section-7).

## 4. ML-KEM and the first PQC standards

### Three standards, two kinds of work

| Standard | Algorithm | Purpose | Family / predecessor |
|---|---|---|---|
| FIPS 203 | ML-KEM | Establish shared secret key material | Module lattices; derived from CRYSTALS-Kyber |
| FIPS 204 | ML-DSA | Generate and verify signatures | Module lattices; derived from CRYSTALS-Dilithium |
| FIPS 205 | SLH-DSA | Generate and verify signatures | Stateless hash-based; derived from SPHINCS+ |

These first three standards were published August 13, 2024. “Three encryption algorithms” is imprecise: two are signature standards. Earlier submission names do not guarantee identical encodings or interoperability with the final standards. [NIST announcement](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards)

### KEM mechanics

1. **KeyGen:** one participant produces an encapsulation/public key and a decapsulation/private key.
2. **Encaps:** the other participant uses the public key and fresh randomness to produce a shared secret and a ciphertext.
3. **Decaps:** the private-key holder processes that ciphertext to obtain the same secret in a valid exchange.
4. A protocol derives usable traffic keys and applies symmetric encryption.

The ciphertext here is a KEM object, not the encrypted webpage. The shared secret is not transmitted in plaintext. KEM security alone does not tell you whose public key you received. [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)

### Lattices without pretending this is a math proof

A lattice can be pictured as a regular grid generated by basis vectors, generalized to many dimensions. ML-KEM's underlying assumption concerns **Module Learning with Errors (MLWE)**: recovering secret structure from noisy algebraic relationships is believed to be computationally difficult at the chosen parameters. “Many dimensions” is intuition, not a security argument; parameter choices and the exact construction matter.

In ML-KEM, **ML means module-lattice, not machine learning**. Quantum-resistant means designed and analyzed against quantum attacks under current assumptions; it does not mean proven immune to all future discoveries. [FIPS 203 specification](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf)

### Useful sizes

| ML-KEM parameter set | Public encapsulation key | Ciphertext | Shared secret | NIST category |
|---|---:|---:|---:|---:|
| ML-KEM-512 | 800 bytes | 768 bytes | 32 bytes | 1 |
| ML-KEM-768 | 1,184 bytes | 1,088 bytes | 32 bytes | 3 |
| ML-KEM-1024 | 1,568 bytes | 1,568 bytes | 32 bytes | 5 |

Source: [FIPS 203, parameter tables](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf). The numbers 512/768/1024 are parameter-set names, not shared-secret lengths or claims of that many security bits. Categories are attack-cost benchmarks, not interchangeable with key size. Avoid copying RFC 9958 Table 4's inconsistent ML-KEM-1024 ciphertext value; use FIPS 203's 1,568 bytes.

## 5. HTTPS and hybrid TLS

**HTTP** carries web requests and responses. **HTTPS** protects HTTP using TLS. TLS handles a secure channel, including negotiated algorithms, keys, and authentication. It does not make a malicious website trustworthy or protect plaintext after an endpoint is compromised.

The paper cites RFC 8446, the 2018 TLS 1.3 specification. **Verification update:** RFC 9846, published July 2026, obsoletes it. The protocol is still TLS 1.3; this is not “TLS 1.4.” [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846.html)

### Simplified certificate-authenticated handshake

This is a full handshake, omitting resumption, early data, retries, and optional client certificates.

1. **ClientHello:** the client offers capabilities and a key share.
2. **ServerHello:** the server chooses compatible parameters and returns its share.
3. Both sides compute secret material and derive handshake keys.
4. The server sends its certificate chain and **CertificateVerify**, a signature over handshake context.
5. The client validates the server's identity and proof of private-key possession.
6. **Finished** messages authenticate the handshake transcript using derived secrets.
7. Application data uses symmetric authenticated encryption with application traffic keys.

Most handshake messages after ServerHello are encrypted. A certificate is public information, although its transmission can occur inside encryption. [RFC 8446, sections 2 and 4](https://www.rfc-editor.org/rfc/rfc8446.html#section-2)

### What changes with hybrid key agreement?

The TLS exchange combines a traditional ECDHE contribution and an ML-KEM contribution. The design aims to retain key-establishment security if one component remains secure, subject to the combiner, authentication, implementation, and threat model. It does not protect a compromised endpoint or fix broken certificate validation. [RFC 9954](https://www.rfc-editor.org/rfc/rfc9954.html)

For **X25519MLKEM768**, the client sends an ML-KEM public key plus an ephemeral X25519 share. The server encapsulates to that ML-KEM key and supplies its own X25519 share. The client decapsulates. Both obtain the two contributions; the combined result feeds TLS key derivation.

| X25519MLKEM768 value | Size | What the number excludes |
|---|---:|---|
| Client key-exchange value | 1,216 bytes | TLS framing and other ClientHello fields |
| Server key-exchange value | 1,120 bytes | TLS framing and other ServerHello fields |
| Combined secret | 64 bytes | This is internal secret material, not a transmitted key share |

RFC 10024 defines X25519MLKEM768, SecP256r1MLKEM768, and SecP384r1MLKEM1024. It is a Standards Track document published in August 2026. [RFC 10024, section 4](https://www.rfc-editor.org/rfc/rfc10024.html#section-4)

**Negotiation matters:** both peers must support the selected group. Merely installing a library or enabling TLS 1.3 does not prove a connection actually negotiated PQC. A permitted fallback may preserve connectivity but remove quantum-resistant key establishment.

### The Cloudflare example

```text
Browser <-- TLS connection A --> Cloudflare <-- TLS connection B --> Origin
```

The paper uses this architecture to show incomplete coverage. A reverse proxy terminates one TLS session and creates another; each hop has its own algorithms and keys. Protecting A does not automatically protect B. Nor does protecting both hops mean the proxy cannot access plaintext: this is not browser-to-origin end-to-end encryption through an untrusted intermediary.

Keep **hop coverage** separate from **function coverage**: a hop may have PQ key establishment while retaining classical signatures. The paper's dated adoption figures appear in section 8.

## 6. Certificates, signatures, and PKI

A digital signature is created with a private signing key and checked with a public verification key. It supports origin/integrity verification; it does not conceal the signed data. ML-DSA serves this role, with its own parameter sets and security assumptions. [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)

A certificate binds a public key to identifying information under an issuer's signature. A client builds a valid chain to a trusted anchor and checks relevant constraints. Simply receiving a certificate is insufficient. The root's self-signature does not create trust by itself; the relying system must already trust the anchor. [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280.html)

In a normal TLS website connection, two signature roles are distinct:

- **Certificate signature:** the issuer signs the certificate's contents.
- **Handshake signature:** the server uses its private key to sign handshake context, proving possession.

A copied certificate does not give an attacker the private key. Key establishment alone also does not prove identity: an active attacker could otherwise substitute their own key.

### The paper's size comparison

**ML-DSA-65: 3,309-byte signature. ECDSA P-256: 64-byte raw signature.** The ML-DSA value is specified in [FIPS 204](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf); the paper's comparison appears in [RFC 9958, section 12](https://www.rfc-editor.org/rfc/rfc9958.html#section-12).

Caveats that matter:

- The raw ratio is about **51.7 times**. This is arithmetic about signature bytes, not a measured performance multiplier.
- TLS represents ECDSA signatures with DER encoding, so “64 bytes on the wire” is not generally correct. [RFC 8446, section 4.2.3](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.2.3)
- A certificate contains more than a signature. A handshake may contain a certificate chain and other messages.
- These parameter sets do not have identical security targets; P-256 is not quantum-resistant. This is an illustration of size, not a like-for-like security benchmark.
- Bandwidth, CPU work, memory, latency, and packet loss are different measurements. Larger signatures do not prove every operation is slower.

**Migration consequence:** signing services, issuing CAs, verification libraries, trust stores, hardware security modules, certificate automation, and relying applications may need coordinated changes. Algorithm availability alone does not make the whole PKI ready. This extends the paper's certificate-management argument into a practical checklist.

## 7. Infrastructure and migration

### Why “just update it” fails

The paper identifies several linked barriers: old devices, incompatible software, vendor dependencies, cost, discovery effort, and outages during change. A firmware update might be enough for one appliance; another may have inadequate memory, fixed crypto hardware, no supported update path, or an obsolete operating system.

A device that only forwards packets does not necessarily need to implement the endpoint's cryptography. A firewall that terminates TLS or a VPN gateway does. Devices that inspect or limit traffic can still interfere with larger messages even if they do not decrypt them.

### Protocols have different jobs

| Protocol | Role | Why PQC migration differs |
|---|---|---|
| TLS / HTTPS | Protect client-server traffic | Key establishment, signatures, libraries, certificates, and negotiation |
| SSH | Secure remote access and related services | Key exchange and host/user authentication are separate |
| IPsec with IKEv2 | Protect IP traffic; negotiate security associations | IKE handles key establishment/authentication; message transport matters |
| DNSSEC | Authenticate DNS data | Signature and key rollover changes; DNSSEC does not encrypt DNS queries |

**IPsec example:** IKEv2 commonly uses UDP. Larger key-exchange objects can encounter path-MTU and fragmentation problems. IKE-level fragmentation is not the same as IP fragmentation. RFC 7383's mechanism requires cryptographic protection already established, so it cannot fragment IKE_SA_INIT. Later intermediate exchanges provide a route for larger exchanges. [RFC 7383, section 2.2](https://www.rfc-editor.org/rfc/rfc7383.html#section-2.2) and [RFC 9958, section 12](https://www.rfc-editor.org/rfc/rfc9958.html#section-12)

**MTU caveat:** a 3,309-byte signature does not automatically become one oversized IP packet. Protocol messages can span transport segments. The problem is the interaction between message size, transport behavior, buffers, loss, filtering, and implementation limits.

### A practical migration sequence

The following is a study example applying the paper's argument, not a mandatory universal sequence.

1. **Inventory:** locate cryptography in applications, endpoints, appliances, libraries, certificates, backups, signing systems, and vendor services.
2. **Assign ownership:** identify who controls each component and who can update it.
3. **Classify risk:** consider confidentiality lifetime, exposure, authentication needs, service importance, and device replacement time.
4. **Ask vendors specific questions:** supported algorithms/versions, interoperability, firmware requirements, capacity, validation status, and upgrade dates.
5. **Pilot realistic workloads:** include slow links, packet loss, older clients, large chains, failover, and recovery.
6. **Measure actual use:** negotiated algorithms, failures, fallback, handshake time, resource use, and coverage of both external and internal links.
7. **Roll out in stages:** preserve service availability with monitored changes and explicit recovery plans.
8. **Retire vulnerable paths deliberately:** an unnoticed permanent fallback can defeat the migration's purpose.
9. **Keep the inventory current:** vendor updates and new applications change the dependency graph.

**Crypto agility** means being able to change cryptographic choices safely as requirements evolve. It requires maintained interfaces, configuration, testing, and deployment processes. It does not mean accepting arbitrary algorithms or switching without review.

### Why this becomes a global problem

A browser vendor may deploy quickly while a hospital appliance or industrial controller remains in service for years. Organizations have different budgets, expertise, procurement cycles, regulations, and supplier dependencies. A cross-border service must still communicate with peers that migrate at different times. These are implications of the paper's argument, not a quantified ranking of countries.

The paper supports the claim that infrastructure and coordination are major obstacles. It does **not** establish, through a global cost study, that they are always the largest obstacles in every sector.

## 8. Dates, statistics, and caveats

### Paper-specific dated facts

| Item | What the paper says | Verified interpretation |
|---|---|---|
| First three NIST PQC standards | August 2024 | FIPS 203/204/205 published August 13, 2024 |
| Hybrid TLS specification | RFC 10024, August 2026 | Verified; Standards Track |
| Cloudflare browser figure | Around 70% | September 29, 2026 article: browser-generated traffic reaching Cloudflare using hybrid ML-KEM |
| Cloudflare origin figure | Around 15% | Same article: origins Cloudflare connects to using hybrid ML-KEM |
| NIST transition report | IR 8547 finalized October 2026 | Final publication dated October 27, 2026 |
| UK milestone | 2028 | Discovery and migration planning target |
| UK milestone | 2031 | Highest-priority migration activities target |
| UK milestone | 2035 | Completion target across systems, services, and products |

**Cloudflare interpretation:** these are historical observations from one provider, not December 2026 live values or a census of the entire internet. Traffic share and origin share have different denominators. Do not subtract them to claim that 55% of end-to-end connections lack protection. [Original Cloudflare article](https://blog.cloudflare.com/post-quantum-visibility/)

**NIST interpretation:** IR 8547 is a transition report identifying vulnerable standards and PQ replacements. It is different from FIPS 203, which specifies an algorithm. The 2024 initial draft was superseded by the October 2026 final report. [NIST IR 8547 publication record](https://csrc.nist.gov/pubs/ir/8547/final)

**UK interpretation:** these are NCSC migration targets, not a global legal deadline or a prediction of quantum capability. The 2025–2035 roadmap spans roughly ten years; from the paper's late-2026 context, 2035 is roughly nine years away. Individual systems may need earlier action. [NCSC migration guidance](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines)

**TLS reference update:** the paper's RFC 8446 remains useful for explaining its cited material, but current reference work should account for its replacement, RFC 9846. See section 5.

## 9. Acronyms

| Acronym | Expansion / meaning | Why it matters here |
|---|---|---|
| PQC | Post-quantum cryptography | Cryptography intended to resist classical and quantum attacks |
| PQ/T | Post-quantum/traditional | Combination used in hybrid schemes |
| CRQC | Cryptographically relevant quantum computer | A machine capable of meaningful attacks on deployed cryptography |
| HNDL | Harvest now, decrypt later | Store vulnerable encrypted traffic for future decryption |
| RSA | Rivest–Shamir–Adleman | Public-key family threatened by quantum factoring |
| ECC | Elliptic-curve cryptography | Family including key exchange and signatures |
| DH | Diffie–Hellman | Shared-secret establishment method |
| ECDH | Elliptic Curve Diffie–Hellman | Elliptic-curve key agreement |
| ECDHE | Elliptic Curve Diffie–Hellman Ephemeral | Uses temporary exchange keys |
| ECDSA | Elliptic Curve Digital Signature Algorithm | Traditional signature algorithm |
| KEM | Key-encapsulation mechanism | Establishes a secret with encapsulation/decapsulation |
| ML-KEM | Module-Lattice-Based Key-Encapsulation Mechanism | FIPS 203 algorithm |
| MLWE | Module Learning with Errors | Hardness assumption relevant to ML-KEM |
| ML-DSA | Module-Lattice-Based Digital Signature Algorithm | FIPS 204 algorithm |
| SLH-DSA | Stateless Hash-Based Digital Signature Algorithm | FIPS 205 algorithm |
| AES | Advanced Encryption Standard | Symmetric encryption algorithm |
| AEAD | Authenticated Encryption with Associated Data | Encryption plus integrity; authenticates designated unencrypted metadata too |
| GCM | Galois/Counter Mode | An authenticated-encryption mode, often used with AES |
| SHA | Secure Hash Algorithm | Family of hash functions |
| HMAC | Keyed-Hash Message Authentication Code | Authentication using a hash and secret key |
| KDF | Key derivation function | Derives key material from input secrets |
| HKDF | HMAC-based Extract-and-Expand Key Derivation Function | Used in TLS 1.3's key schedule |
| HTTP | Hypertext Transfer Protocol | Web request/response protocol |
| HTTPS | HTTP secured with TLS | Secure web transport |
| TLS | Transport Layer Security | Secure-channel protocol |
| SSL | Secure Sockets Layer | Older predecessor name; “SSL certificate” often informally means a TLS certificate |
| PKI | Public key infrastructure | Systems for issuing, trusting, and managing certificates/keys |
| CA | Certificate authority | Certificate issuer |
| HSM | Hardware security module | Device that protects keys and performs cryptographic operations |
| DER | Distinguished Encoding Rules | Binary encoding used for structures including TLS ECDSA signatures |
| SSH | Secure Shell | Secure remote-access protocol family |
| VPN | Virtual private network | Protected logical connection across another network |
| IPsec | Internet Protocol Security | Security at the IP layer |
| IKEv2 | Internet Key Exchange version 2 | Negotiates IPsec security associations and keys |
| SA | Security association | Agreed security parameters and state |
| DNS | Domain Name System | Distributed naming system |
| DNSSEC | DNS Security Extensions | Authenticity/integrity for DNS data, not encryption |
| TCP | Transmission Control Protocol | Reliable byte-stream transport |
| UDP | User Datagram Protocol | Datagram transport without TCP's delivery guarantees |
| IP | Internet Protocol | Packet addressing and routing layer |
| MTU | Maximum transmission unit | Largest packet a link/path supports without relevant fragmentation |
| CDN | Content delivery network | Distributed delivery infrastructure, often with reverse proxies |
| IoT | Internet of Things | Connected devices, sometimes resource-constrained |
| CPU | Central processing unit | Computes cryptographic operations and other work |
| RAM | Random-access memory | Working memory that larger objects may consume |
| NIST | National Institute of Standards and Technology | Publishes the cited US cryptographic standards/report |
| FIPS | Federal Information Processing Standards | Standards publication series |
| IR | Interagency/Internal Report | NIST report series; distinct from a FIPS algorithm standard |
| IETF | Internet Engineering Task Force | Develops internet protocol specifications |
| RFC | Request for Comments | Publication series; not every RFC is a standard |
| NCSC | National Cyber Security Centre | UK organization behind the cited roadmap |

## 10. Definitions without jargon

- **Algorithm:** a specified procedure for doing a computation.
- **Protocol:** rules for how participants exchange messages and act on them; it can use several algorithms.
- **Plaintext / ciphertext:** readable input / encrypted output. A KEM ciphertext is specifically an encapsulation object.
- **Public key / private key:** shareable key / secret counterpart. Their role depends on the scheme.
- **Shared secret:** confidential material both parties obtain; often input to key derivation.
- **Session key:** key used for one communication context or period, rather than a permanent identity key.
- **Ephemeral:** generated for temporary use; secure deletion matters.
- **Handshake:** setup exchange that establishes communication parameters and security state.
- **Transcript:** the handshake messages or their cryptographic representation used to bind the exchange together.
- **Certificate chain:** certificates linking an endpoint's public key to a trusted issuer hierarchy.
- **Trust store:** the trusted anchors a system uses when validating certificates.
- **Authentication / authorization:** establishing identity / deciding what that identity may do.
- **Forward secrecy:** later compromise of a long-term key does not, by itself, reveal past session keys under the scheme's assumptions.
- **Origin server:** backend server serving content behind a proxy or CDN.
- **TLS termination:** ending a TLS session at an intermediary, where plaintext becomes available to that endpoint.
- **Interoperability:** independently implemented systems can communicate correctly.
- **Legacy:** older deployed technology with constraints such as support, compatibility, or replacement cost.
- **Firmware:** software controlling a device, often updated differently from ordinary applications.
- **Cryptographic inventory:** a maintained account of where cryptography is used and what depends on it.
- **Dependency:** a component, vendor, or service another system requires.
- **Downgrade:** selection or forced use of weaker/older protection. Legitimate fallback can also reduce protection.
- **Side channel:** information leaked through implementation behavior such as timing or power use.
- **Entropy:** unpredictability available to generate secrets; poor randomness can undermine good algorithms.
- **Latency / throughput:** time to complete an operation / amount completed per unit time.
- **Bandwidth:** data-carrying capacity, distinct from computational speed.
- **Fragmentation / segmentation:** splitting data at different networking layers; the terms are not interchangeable.
- **Security category:** a defined comparison target for attack cost, not a byte count.
- **Quantum-resistant:** designed to withstand quantum attacks under present analysis; not an absolute guarantee.
- **QKD:** quantum key distribution, a different approach involving quantum communication. It is not another name for software-based PQC.

## 11. Hardball questions and answers

These practice answers combine the paper's argument with the technical distinctions above. Give the short answer first; add the reason if challenged.

### 1. “What is your actual thesis?”

PQC adoption is a system-wide migration problem. Standardized algorithms help, but equipment, protocols, certificates, suppliers, and operations must work together before deployment is complete.

### 2. “If quantum computers cannot break this today, why spend money now?”

Because replacement takes time and confidential information can outlive the protection used today. HNDL makes the information's lifetime relevant before a practical attack exists. That supports prioritization, not panic-buying everything at once.

### 3. “What exact year will RSA become breakable?”

I cannot give a reliable exact year. Resource estimates depend on algorithmic advances and fault-tolerant hardware. A migration deadline is a risk-management target, not proof of when an attacker will succeed.

### 4. “Does Shor break AES too?”

No. Shor targets factoring and discrete logarithms. Symmetric key search has different quantum considerations, including Grover's quadratic speedup. Do not treat every cryptographic primitive as equally affected.

### 5. “Why not increase RSA's key size?”

That does not remove the factoring problem Shor exploits. Larger keys may change attack cost, but they are not a durable replacement for changing the vulnerable mathematical basis.

### 6. “Does PQC require a quantum computer?”

No. These algorithms run on classical computers. “Post-quantum” describes the adversary they are intended to resist.

### 7. “What does ML-KEM encrypt?”

It establishes shared secret material through an encapsulation ciphertext. It is not normally the bulk-data encryption algorithm for the webpage. Symmetric encryption handles the application traffic.

### 8. “Why not just use AES for everything?”

AES still requires appropriate secret keys. The hard network problem includes establishing those keys and authenticating peers at scale. Pre-shared keys can suit some systems, but provisioning and rotation remain operational work.

### 9. “Can you prove lattice cryptography cannot be broken?”

No. Its security depends on analyzed assumptions and parameters, not a proof that no future attack exists. Standardization and public analysis provide confidence; ongoing research and crypto agility remain necessary.

### 10. “Is the number 768 the security level in bits?”

No. ML-KEM-768 is a parameter-set name. It has a 32-byte shared secret and NIST category 3. Parameter names, output sizes, and security strength are different quantities.

### 11. “Why combine an old algorithm with a new one?”

To hedge against a failure in one component. Correct hybrid construction aims to keep key establishment secure while one component remains secure. It brings extra data and complexity, and it does not replace authentication.

### 12. “Does hybrid mean the server picks either ECDHE or ML-KEM?”

Not within a selected hybrid group. Both contribute. Negotiating a classical-only group instead would be fallback, not the same hybrid exchange.

### 13. “If TLS 1.3 is enabled, are we quantum-safe?”

Not necessarily. Check the actual negotiated key-exchange group, authentication algorithms, and all relevant hops. A protocol-version label alone is insufficient.

### 14. “How can the secret stay private when everything crosses the network?”

The parties send public values and a KEM ciphertext, not the secret itself. Private information lets each derive the secret. An observer's inability to do the same depends on the cryptographic assumptions.

### 15. “Does forward secrecy already solve harvest now, decrypt later?”

Not against quantum recovery of the recorded classical exchange. It addresses later compromise of long-term keys, which is a different path to compromise.

### 16. “How can a connection have PQ encryption but classical authentication?”

The key-exchange group and signature algorithms are separate choices. Hybrid ML-KEM can protect recorded traffic against a passive future attack while classical authentication still needs migration against active future impersonation.

### 17. “Could someone forge a certificate later and decrypt an old PQ session?”

Forging an authentication signature later does not by itself recover an already established PQ secret. It creates a serious impersonation risk for sessions attacked actively. Distinguish past passive recordings from future active attacks.

### 18. “Why doesn't Cloudflare protect the entire route automatically?”

A proxy terminates one TLS session and starts another. The origin-facing connection has its own negotiation and requirements. Updating one endpoint or hop does not update every dependent system.

### 19. “Does 70% minus 15% mean 55% of traffic is exposed?”

No. The paper's first statistic counts browser-generated traffic and the second counts origins. Different denominators cannot yield that end-to-end exposure percentage. Both are a dated provider snapshot.

### 20. “Can Cloudflare read the data if both links use PQC?”

In the reverse-proxy architecture described, TLS terminates there, so the proxy is a trusted endpoint for each session. PQ key establishment does not make that intermediary unable to access plaintext.

### 21. “Is an ML-DSA certificate exactly 3,309 bytes?”

No. That is the ML-DSA-65 signature length. A certificate also includes a public key, identifying fields, extensions, and encoding. A chain can include multiple certificates.

### 22. “Is ML-DSA about 52 times slower than ECDSA?”

That does not follow. About 51.7 is the ratio of the paper's raw signature byte counts. Signing speed, verification speed, handshake latency, and memory usage need separate measurements.

### 23. “Are the two signature algorithms equally secure?”

Not in the sense implied by a clean like-for-like comparison. They have different parameter targets, and P-256 is quantum-vulnerable. The paper uses them to illustrate size differences.

### 24. “Why can't the network just split larger messages?”

Sometimes it can. The obstacle is where splitting is supported, how fragments are handled, and what implementation limits exist. The IKE_SA_INIT limitation is a concrete example; TCP segmentation is a different mechanism.

### 25. “Does every router need a PQC replacement?”

No. Distinguish forwarding from terminating encrypted connections. Replacement depends on the device's role, support, resource limits, and behavior with new traffic patterns.

### 26. “Does DNSSEC keep DNS queries secret?”

No. DNSSEC authenticates DNS data. Query confidentiality is a separate problem. Its PQ migration is primarily a signature/key ecosystem issue.

### 27. “What should an organization do first?”

Find where cryptography is used and who owns it. Then prioritize long-lived confidential data, critical authentication, exposed services, and systems that take longest to replace. An inventory turns a vague upgrade goal into an accountable plan.

### 28. “How do you prove deployment worked?”

Verify negotiated algorithms and authentication behavior, test representative peers and failure paths, measure operational impact, and check every relevant hop. “The library supports PQC” is only one prerequisite.

### 29. “What if fallback is needed for old clients?”

Make the tradeoff explicit and measurable. Record what falls back, what protection is lost, who accepts the risk, and how the dependency will be retired. Silent permanent fallback can leave the migration unfinished.

### 30. “Are NIST and the IETF doing the same job?”

No. In this paper, NIST specifies algorithms and transition guidance; IETF documents explain protocol integration and engineering issues. A standardized primitive still needs a sound protocol and implementation.

### 31. “Are all RFCs binding standards?”

No. RFC 9958 and RFC 9954 are Informational; RFC 10024 is Standards Track. Always check the document's status rather than treating its RFC number as proof of standardization.

### 32. “Is 2035 a worldwide deadline?”

No. The cited dates are UK NCSC roadmap targets. Other jurisdictions, sectors, or organizations may impose different or earlier requirements. The paper is not a survey of every legal obligation.

### 33. “What evidence supports your claim that adoption is difficult?”

The paper connects a measured provider adoption gap, larger cryptographic objects, protocol constraints, legacy support, and a multiyear roadmap. Together they support the migration argument, although they do not calculate a universal cost or adoption rate.

### 34. “Is your paper globally representative?”

Its argument concerns globally interconnected infrastructure, but its concrete evidence is concentrated in internet standards, US/UK guidance, and Cloudflare. That is a limitation. A comparative country study would need broader regional evidence.

### 35. “What is the strongest objection to your thesis?”

Some well-maintained systems can adopt PQC through ordinary software updates, and cryptographic research still matters. My claim is about full ecosystem migration: easy upgrades in some components do not eliminate harder dependencies elsewhere.

### 36. “What still goes wrong after adopting PQC?”

Stolen keys, weak randomness, implementation leaks, compromised endpoints, bad certificate validation, configuration errors, and operational failures. PQC changes part of the cryptographic threat model; it does not replace the rest of security.

### 37. “What changed when you checked the references?”

The paper's main dates and Cloudflare snapshot checked out. The study guide adds denominator and encoding caveats, identifies RFC 9846 as the replacement TLS reference, and uses FIPS 203 for the authoritative ML-KEM sizes.

### 38. “What would you research next?”

Benchmark representative devices and network paths, measure actual negotiated protection across both hops and authentication, and compare migration constraints across more regions and sectors. That would test the paper's broad argument more directly.

## 12. Phrases to fix before presenting

| Avoid | Say instead |
|---|---|
| “Quantum computers break encryption.” | “A sufficiently capable quantum computer threatens specific public-key algorithms.” |
| “PQC is unbreakable.” | “PQC is designed to resist known classical and quantum attacks under its assumptions.” |
| “ML-KEM encrypts the website.” | “ML-KEM helps establish a secret; symmetric encryption protects the traffic.” |
| “ML-KEM authenticates the server.” | “Authentication needs a separate mechanism.” |
| “ECC is the encryption algorithm.” | “ECC is a family; name the exchange or signature scheme.” |
| “TLS means Transport Level Security.” | “Transport Layer Security.” |
| “TLS 1.3 automatically uses PQC.” | “Check the negotiated algorithms.” |
| “A PQ certificate is 3,309 bytes.” | “An ML-DSA-65 signature is 3,309 bytes.” |
| “ECDSA takes exactly 64 bytes on the wire.” | “The raw signature is 64 bytes; TLS adds DER encoding.” |
| “The internet is 70% quantum-safe.” | “The cited provider reported a specific traffic measure in September 2026.” |
| “All hardware must be replaced.” | “Some systems can be updated; others need replacement.” |
| “2035 is when quantum attacks start.” | “2035 is the cited UK migration completion target.” |
| “NIST IR 8547 is the ML-KEM standard.” | “IR 8547 addresses transition; FIPS 203 specifies ML-KEM.” |
| “The paper proves cost is always the biggest barrier.” | “The paper argues that infrastructure cost and coordination are major barriers.” |

## 13. Closed-book practice

Cover the answers and explain each aloud in two or three sentences.

1. Name three different cryptographic jobs in HTTPS.
2. Explain why long-term confidentiality changes migration urgency.
3. Describe KeyGen, Encaps, and Decaps without saying the secret is sent openly.
4. Explain why a hybrid exchange still needs authentication.
5. Draw browser → proxy → origin and mark where TLS ends.
6. Explain the denominator problem in the paper's adoption statistics.
7. Distinguish a signature, certificate, and certificate chain.
8. Give one concrete reason a PQ upgrade could fail on a working network.
9. State the three UK milestones and what they do not predict.
10. Give one limitation of the paper's evidence.

**Answer checks:** (1) key establishment, authentication, traffic protection; (2) recorded data may outlive today's protection; (3) public key/ciphertext cross the network, private key enables recovery; (4) secrets do not identify peers; (5) two separate sessions; (6) traffic versus origins; (7) cryptographic proof versus signed binding versus trust path; (8) unsupported algorithms, message limits, vendor gaps, or resource limits; (9) 2028 planning, 2031 priorities, 2035 completion target—not Q-day; (10) limited providers/regions, no global cost measurement, or snapshot statistics.

**Answer structure for an unfamiliar question:** define the term, identify the relevant security function, explain the mechanism you know, and state the boundary of your evidence. “I would need a benchmark for that hardware” is better than inventing a performance number.

## 14. Sources and verification notes

### The paper's seven references

1. [RFC 9958 — Post-Quantum Cryptography for Engineers](https://www.rfc-editor.org/rfc/rfc9958.html), Banerjee et al., June 2026. Informational. Relevant: section 7 for transition/HNDL; section 12 for size comparisons and protocol constraints. Its ML-KEM-1024 size tables are inconsistent; prefer FIPS 203 for algorithm sizes.
2. [Cloudflare — Is your domain using post-quantum encryption? Now you can see for yourself](https://blog.cloudflare.com/post-quantum-visibility/), Andrew Depke, Sophie Park, and Sharon Goldberg, September 29, 2026. Original provider report for the two adoption figures. It does not measure global end-to-end protection.
3. [RFC 10024 — Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024.html), Kwiatkowski et al., August 2026. Standards Track. Section 4 specifies groups and shares.
4. [NIST IR 8547 — Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final), Moody et al., October 27, 2026. Final transition report; distinguishes vulnerable standards and replacements.
5. [NCSC — Timelines for migration to post-quantum cryptography](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines), March 20, 2025. Source of the cited UK targets.
6. [FIPS 203 — Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final), August 13, 2024. Authoritative ML-KEM specification. Publication page also lists potential updates/errata.
7. [RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446.html), Eric Rescorla, August 2018. The paper's TLS reference; superseded by RFC 9846.

### Additional primary sources for study explanations

- [RFC 9846 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc9846.html), July 2026: replacement for RFC 8446.
- [RFC 9954 — Hybrid Key Exchange in TLS 1.3](https://www.rfc-editor.org/rfc/rfc9954.html), July 2026: Informational hybrid construction and security goal.
- [FIPS 204 — Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final): ML-DSA; use the linked specification for sizes.
- [FIPS 205 — Stateless Hash-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/205/final): SLH-DSA and its hash-based approach.
- [NIST's August 2024 announcement](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards): first three standards and predecessor names.
- [RFC 5280 — Internet X.509 PKI Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280.html): certificate fields and validation framework.
- [RFC 7383 — IKEv2 Message Fragmentation](https://www.rfc-editor.org/rfc/rfc7383.html): section 2.2 explains the initial-exchange limitation.
- [Peter Shor's factoring/discrete-logarithm research](https://arxiv.org/abs/quant-ph/9508027): theoretical quantum attack foundation.
- [Lov Grover's search research](https://arxiv.org/abs/quant-ph/9605043): quadratic search speedup.

**Verification scope:** checked the cited publication records, provider statistics, protocol distinctions, selected sizes, and roadmap milestones against primary sources. No independent hardware benchmarks, universal adoption survey, exhaustive cryptographic proof, or prediction of CRQC arrival is claimed. Teaching scenarios and migration examples are explanatory additions. The paper's dated observations are retained as dated observations rather than silently replaced with live statistics.
