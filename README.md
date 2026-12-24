# Hasan Karakra

I'm a senior software engineer at Farmacia Group, where I build the telehealth and store sites for six California pharmacies. I also founded [Dusklayer](https://dusklayer.com) and [DarkForge AI](https://darkforgeai.com), and I'm studying computer science at CSULB.

Outside of work I mostly write systems code: a Raft implementation, a storage engine, a small language model with its own inference engine. I like problems where you have to prove the thing works, so most of these repos are as much about the testing as the code.

I'm open to remote roles and project work. [hkforge.dev](https://hkforge.dev) · [LinkedIn](https://www.linkedin.com/in/hasan-karakra-ba94a440b/) · [info@darkforgeai.com](mailto:info@darkforgeai.com)

## Start with these

**[quorum](https://github.com/forgehk/quorum)** (Go). Raft consensus with no goroutines, clocks or sockets inside the node, so a whole cluster and its failures replay from one seed. A linearizability checker judges what the clients saw: 1,500 seeds, about 990,000 operations, no violations. The README also lists the bugs I put in on purpose that the simulator did not catch.

**[forge-db](https://github.com/forgehk/forge-db)** (Rust). An embedded key-value store on a log-structured merge tree. It runs on a simulated disk that can cut the power at any operation, including during recovery. Over 2,000 seeds and 535,000 acknowledged writes, it lost none.

**[forge-lm](https://github.com/forgehk/forge-lm)** (Python, Rust). A language model from scratch: tokenizer, transformer, trainer, then a second implementation of inference in Rust with no dependencies. The two agree on every logit to about 1e-5. It has 857,000 parameters and writes convincing nonsense Shakespeare.

**[anvil](https://github.com/forgehk/anvil)** (Python). A gateway that sits between an AI client and an MCP server and decides, call by call, what gets through: allow and deny rules, human approval, secret redaction, prompt injection scanning and an audit log you can verify.

**[Sentinel Vision](https://github.com/forgehk/sentinel-vision)** (Python, JavaScript). Camera analytics that turns footage into short timestamped events, like an empty desk or a queue over its limit. The same ONNX models run in the browser and in the Windows apps. [Demo](https://sentinelvision.dev) · [Windows build](https://github.com/forgehk/sentinel-vision/releases/latest)

## In production

At Farmacia Group:

- [FarmaciaRx](https://farmaciarx.com): the group's main site, in English and Spanish, with prescription transfers and refills
- [FarmaciaRx Care](https://farmaciarxcare.com): telehealth. There is no cart, because nothing can be ordered without a prescriber
- [Farmacia Dinuba](https://farmaciadinuba.com) and [Farmacia Anaheim](https://farmaciaanaheim.com): sites for individual stores, the second on a custom WordPress theme
- [Farmacia Wellness](https://farmaciasupplements.com): supplement store with checkout, wholesale and in-store pickup
- [HairRx Lab](https://hairrxlab.com): storefront for a compounded prescription, in Next.js

Elsewhere:

- [Dusklayer](https://dusklayer.com): a library of web scenes and sections sold as prompts you can rebuild in your own stack
- [AI security testing](https://darkforgeai.com/ai-security-consulting): penetration tests for AI agents, web apps and APIs through DarkForge AI, using open-weight models and checking every finding by hand
- [KeyKarams](https://keykarams.com): product page with a three.js viewer and a custom cart that hands off to Shopify
- [Nyko](https://nyko.app): a private AI assistant that installs as a web app

## In progress

Games:

- [Drain to Orbit](https://darkforgeai.com/work/drain-to-orbit): a storm flooded the launch pit with the rocket still in it. Scoop the water out by hand, then build the pumps, pipes and power to do it for you. Made in Unity, headed for Steam
- [Heavy Sleeper](https://darkforgeai.com/work/heavy-sleeper): steal a million gold coins from under a sleeping dragon. His breathing is the stealth meter

Everything else:

- **OBS receiver**: a two-PC streaming setup that shows OBS output on a second machine with as little delay as possible
- **Desktop AI assistant**: a Windows app that captures the screen and asks an AI model about it
- [Kormiia](https://kormiia.com): telehealth site for a compounded prescription

## Smaller projects

**Security**
- [darkforge-edr](https://github.com/forgehk/darkforge-edr): Linux endpoint detection agent in Go, with rules in YAML
- [honeytoken-sentinel](https://github.com/forgehk/honeytoken-sentinel): decoy credentials that alert when someone uses them
- [pipeline-armor](https://github.com/forgehk/pipeline-armor): CI gate for hardcoded secrets and risky code
- [secret-rotator](https://github.com/forgehk/secret-rotator): rotates API keys and rolls back if any step fails
- [dns-doctor](https://github.com/forgehk/dns-doctor): grades a domain's DNS, TLS and email setup
- [phish-forge](https://github.com/forgehk/phish-forge): scores an email file for phishing
- [nextjs-auth-armor](https://github.com/forgehk/nextjs-auth-armor): hardened Next.js and Supabase starter
- [ctf-toolkit](https://github.com/forgehk/ctf-toolkit), [steg-toolkit](https://github.com/forgehk/steg-toolkit): ciphers, RSA attacks and image steganography
- [darkforge-cli](https://github.com/forgehk/darkforge-cli): one command line over several of the tools above

**Compilers and systems**
- [tiny-compiler](https://github.com/forgehk/tiny-compiler): a Pascal-like language compiled to MIPS assembly
- [mips-emulator](https://github.com/forgehk/mips-emulator): the assembler and emulator to run it on, in C++
- [bigint-cpp](https://github.com/forgehk/bigint-cpp): arbitrary precision integers

**Data and images**
- [lead-foundry](https://github.com/forgehk/lead-foundry): cleans, dedupes and scores lead lists
- [pixel-forge](https://github.com/forgehk/pixel-forge): turns one product photo into color variants

**School, with teams**
- [CyberForge](https://cyberforge-cecs491a.netlify.app): web security training with labs graded on the server. Senior project, in progress
- [Distributed smart parking](https://github.com/forgehk/cecs327-smart-parking): TCP messaging, pub/sub and crash recovery without a framework. [Demo](https://cecs327-smart-parking.netlify.app)
