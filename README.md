### Hi, I'm Jeevanjot Singh Vital

Full-stack developer in Amritsar, India (IST, UTC+5:30). I build web apps and the back ends behind them (Node.js, PostgreSQL, ASP.NET Core, AWS Amplify), cross-platform desktop apps with Electron, and Apple-platform apps with Swift and SwiftUI. I have seven paid apps out: five on the Microsoft Store and two on the App Store. From 2018 to 2022 I built smart contracts, oracles and trading tools, including an Aeternity Crypto Foundation grant, contract work for Volmex Finance and two hackathon wins.

[Website](https://jeevanjotsinghvital.com) · [Crypto work](https://jeevanjotsinghvital.com/crypto/) · [LinkedIn](https://www.linkedin.com/in/jeevanjot-singh/) · [YouTube](https://www.youtube.com/@VitalJeevanjot) · [Medium](https://jeevanjotsinghvital.medium.com/) · [DEV](https://dev.to/genievot) · [Devpost](https://devpost.com/vitaljeevanjot)

#### Full stack and web

- **Fine Exchange AOM** (2022, [demo](https://www.youtube.com/watch?v=5utpoACchuE)): an order manager for market makers that I built in 2022 for Fine Exchange, my crypto exchange project. I built the whole stack: an Electron and Quasar client, an Express API on Node.js, BullMQ job queues with state in PostgreSQL, and exchange connections through CCXT. The source is public: [client](https://github.com/VitalJeevanjot/Fine-Exchange-AMM) (start here), [load balancer](https://github.com/VitalJeevanjot/fine-ex-amm-backend-load-balancer), [queue service](https://github.com/VitalJeevanjot/fine-ex-amm-backend-queue-jobs-1), [worker](https://github.com/VitalJeevanjot/fine-ex-amm-backend-worker-jobs-1), [database service](https://github.com/VitalJeevanjot/fine-ex-amm-backend), plus the [docs site](https://gallant-raman-c19d28.netlify.app/docs/aom_docs/introduction/).
- **[Time&Dime](https://github.com/VitalJeevanjot/time-and-dime)** (2026): a local-first, timed scenario calculator that browser agents can drive through 17 WebMCP tools. Vue 3, Decimal.js, tests and CI. [Live demo](https://time-and-dime.netlify.app)
- **Tutorial Maker** (2023): a platform for live, interactive website demos on ASP.NET Core Blazor Server, Entity Framework Core and SQL Server. The source is private.

#### Blockchain and crypto (2018 to 2022)

- **[Say Network Oracle 2.0](https://github.com/VitalJeevanjot/oracle-service)** (2021): URL oracles for Aeternity with TLSNotary proofs and encrypted queries, built under an Aeternity Crypto Foundation grant ([final report](https://forum.aeternity.com/t/final-report-say-network-oracle-2-0-for-aeternity-q3-final-report/10174)). It won Best ae oracles based project at Akshwani Haeck ([Devpost](https://devpost.com/software/oracle-2-0)), and an earlier version ran in Solidity on Kovan, Optimism, BNB Smart Chain and Moonbeam testnets ([contracts](https://github.com/VitalJeevanjot/provable_oracle_contracts)).
- **Volmex Finance** (2020, contract work): the volmex.finance web app, and a Python service that computed a 30-day ETH implied-volatility index from Deribit options ([index script](https://github.com/VitalJeevanjot/volmex-volatility-script-python)).
- **æternity token migration** (2021): for a bounty, I rewrote in Node.js the backend that lets holders of the old ERC-20 AE token claim native AE ([merged pull request](https://github.com/aeternity/aepp-token-migration-backend-nodejs/pull/2), [æternity blog](https://blog.aeternity.com/migrating-erc-20-ae-tokens-to-ae-mainnet)).
- **[MOMP](https://github.com/VitalJeevanjot/momp-network-smart_contract)** (2021): send Aeternity to an email address and let the owner claim it with a one-time code. It's the centrepiece of æternity's [In the Spotlight](https://blog.aeternity.com/in-the-spotlight-jeevanjot-singh) profile of my work.
- **[Decentralized Insurance](https://github.com/VitalJeevanjot/decentralized-Insurance)** (2020): winner of Best Superhero.com New DeFi feature at Human DeFi Haeck 2020, built alone.
- **[Sedo Network](https://github.com/VitalJeevanjot/sedo-network)** (2020): a domain escrow settled by Chainlink oracles, with a [subgraph](https://github.com/VitalJeevanjot/sedo-network-graph) on The Graph.
- **[Zero-knowledge private transactions](https://github.com/VitalJeevanjot/zk-ae-private-transactions)** (2022): Groth16 proofs from circom and snarkjs, checked in a generated Sophia contract, for æternity's privacy bounty. Unfinished.
- **[Blockin Random](https://github.com/VitalJeevanjot/random)** (2021): verifiable random values on a Cosmos SDK chain, served to other chains over IBC.
- **Trading tools** (2020, private source): a Binance spot-trading bot run from Discord, and a dYdX flash-loan arbitrage prototype across Uniswap V2, Kyber and Balancer.

The full write-up of each is on [my crypto work page](https://jeevanjotsinghvital.com/crypto/).

#### Desktop apps

- **[Image Search OCR](https://apps.microsoft.com/detail/9mx9wfk5gcf0)** on the Microsoft Store ([source](https://github.com/VitalJeevanjot/image-ocr-search)): finds images by the words inside them. OCR runs locally on a pool of Tesseract.js workers in the main process, behind a narrow IPC bridge, with search over IndexedDB.
- **[App Website Wrapper](https://apps.microsoft.com/detail/9phk8k3xgzhn)** on the Microsoft Store ([source](https://github.com/VitalJeevanjot/app-wrapper)): turns a website URL or a local HTML project into a signed Android APK. The app drives the build toolchain in child processes and streams their output to the UI.
- **[Colour Picker Manage](https://apps.microsoft.com/detail/9n8t8m67tr7w)** on the Microsoft Store ([source](https://github.com/VitalJeevanjot/colour-picker)): picks colours from anywhere on the screen with an eyedropper that goes full screen and on top of other windows, and keeps up to 1,200 named colours you can search.
- **[Screen Hide](https://apps.microsoft.com/detail/9ngb1h22n3hx)** on the Microsoft Store ([source](https://github.com/VitalJeevanjot/ScreenHider)): an always-on-top overlay, locked with a PIN, that covers part or all of the screen with a colour or an image.
- **[Countdown With Numbers](https://apps.microsoft.com/detail/9pnv35gpqmqd)** on the Microsoft Store: a numbers game inspired by a UK game show, built with .NET MAUI Blazor Hybrid in C#.
- **On-device image tools** (2023): find small images inside large ones (OpenCV.js), and search or classify images by their contents (TensorFlow.js and ml5).
- **Earlier Electron apps** (2018 to 2019): cross-platform crypto wallets ([P3C Wallet](https://github.com/VitalJeevanjot/p3cwallet), [Funcoin Wallet](https://github.com/VitalJeevanjot/Funcoin-Wallet)), a Steem client ([qSteem](https://github.com/VitalJeevanjot/qSteem)) and a Byteball voting app ([Bvoting](https://github.com/VitalJeevanjot/Bvoting)), all built with Quasar.

#### Native apps (Swift and SwiftUI)

- **[PicMik](https://apps.apple.com/app/id6504264044)** on the App Store ([source](https://github.com/VitalJeevanjot/ImageVoiceNotes)): pair photos with recorded audio and share them as a single `.picmik` file (iPhone and iPad).
- **[Splitty Image](https://apps.apple.com/app/id6748627509)** on the App Store: compare two images with a divider you drag, zoom and pan each one to line them up, and share the comparison (iPhone, iPad, Mac and Apple Vision).
- **BulBul SEQS** (2026, [app](https://github.com/VitalJeevanjot/BulBul-SEQS-SwiftUI-Frontend) and [back end](https://github.com/VitalJeevanjot/BulBul-SEQS-Amplify-Backend)): UK self-employment record keeping for HMRC's Making Tax Digital, from one SwiftUI codebase on iOS and macOS. The AWS Amplify Gen 2 back end handles Cognito sign-in with required TOTP, HMRC OAuth, and typed AppSync operations backed by Lambda. About 60 tests; built with AI coding agents.
- **Tutorials**: [WebKit Viewer](https://github.com/VitalJeevanjot/webkitViewer-tutorial) (WKWebView, a Swift and JavaScript bridge, SwiftData) and [Image Splitter](https://github.com/VitalJeevanjot/ImageSplitter-tut1) (a before-and-after slider for iOS, macOS and visionOS).
- **Virtualization prototypes** (in progress): a macOS VM manager, and a Linux VM runner that provisions Debian with cloud-init and talks to it over a virtio serial console. Both use Apple's Virtualization framework.

#### Merged open-source contributions

- **Quasar**: [quasar #5947](https://github.com/quasarframework/quasar/pull/5947), [quasar-awesome #83](https://github.com/quasarframework/quasar-awesome/pull/83)
- **Okteto**: Helm charts [#41](https://github.com/okteto/charts/pull/41), [#48](https://github.com/okteto/charts/pull/48), [#58](https://github.com/okteto/charts/pull/58), [#59](https://github.com/okteto/charts/pull/59), and node-openfaas [#2](https://github.com/okteto/node-openfaas/pull/2), [#3](https://github.com/okteto/node-openfaas/pull/3)
- **Aeternity**: aestudio [#47](https://github.com/aeternity/aestudio/pull/47) (copy-address feature) and the token migration backend [#2](https://github.com/aeternity/aepp-token-migration-backend-nodejs/pull/2)
- **Events and community**: Python Discord Code Jam 6 team project ([#16](https://github.com/python-discord/code-jam-6/pull/16)), Online MiniHack ([#43](https://github.com/OnlineMiniHack/minihack/pull/43)), Aragon hack docs ([#244](https://github.com/aragon/hack/pull/244)), Obyte oscript-editor ([#10](https://github.com/byteball/oscript-editor/pull/10)) and DevEdmonton ([#171](https://github.com/devedmonton/DES-Website/pull/171))

#### Writing

Tutorials on Aeternity oracles, Chainlink nodes and Okteto on [Medium](https://jeevanjotsinghvital.medium.com/), a five-part MOMP series on [DEV](https://dev.to/genievot), and developer docs for [Say Network's oracles](https://awesome-kare-dbf349.netlify.app/docs/prologue/introduction/).
