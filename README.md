# Awesome Jev [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![Entries](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FMrJev%2Fawesome-jev%2Fmain%2Fdata%2Fstats.json&query=%24.entries&label=entries&color=informational)](#contents)
[![Last reviewed](https://img.shields.io/github/last-commit/MrJev/awesome-jev?label=last%20reviewed)](https://github.com/MrJev/awesome-jev/commits/main)
[![Links](https://github.com/MrJev/awesome-jev/actions/workflows/links.yml/badge.svg)](https://github.com/MrJev/awesome-jev/actions/workflows/links.yml)
[![Project health](https://github.com/MrJev/awesome-jev/actions/workflows/health.yml/badge.svg)](https://github.com/MrJev/awesome-jev/actions/workflows/health.yml)

> A curated list of projects, integrations, and resources for Jev, TypeSafe AI's System One model: typed decisions with calibrated confidence instead of text.

Jev answers structured questions (**Choice**, **Score**, **Noul**) about program state in a single fast pass. The projects below use it for the questions that come up again and again in real software: *should we, which one, how much, what next?* Open-ended generation and deep reasoning still go to a conventional LLM.

<!-- stats:start -->
**762 entries · every one checked to actually call Jev · last reviewed 2026-12-28**
<!-- stats:end -->

There are over a thousand Jev repositories on GitHub, and most of them only mention it. This list is selective, and the bar is written down:

- **Jev is central.** Someone opened the code and confirmed the project calls Jev (or reproduces it), rather than naming it in a README.
- **10+ stars**, so a day-one burst of near-identical repositories does not fill the list. Official projects and notable teams can arrive earlier.
- **It runs.** A README that explains what it does and how to run it.
- **Numbers carry a source.** Speed, cost and accuracy figures come from the project itself and are marked as author-reported.

Listing is not endorsement, and a description is not a safety review. Several entries here send code, prompts or screen contents to a third party; some have no licence. Read what a tool sends before you install it — [what each tool sends](https://mrjev.com/best-jev-tools/#what-each-tool-sends-and-where) says so for every project we have run.

Browse and filter this list, and read guides on getting started and pricing, at **[mrjev.com](https://mrjev.com/projects/)**.

**This is an unofficial, community-maintained list. It is not affiliated with or endorsed by TypeSafe AI.** Performance numbers quoted here are reported by each project's author unless noted otherwise.


## Contents

- [Trending](#trending)
- [Recent Developments](#recent-developments)
- [What We Found Running These](#what-we-found-running-these)
- [Running Without Jev](#running-without-jev)
- [Official Resources](#official-resources)
- [Community SDKs](#community-sdks)
- [Libraries & Integrations](#libraries--integrations)
- [Agent Integrations (MCP & Skills)](#agent-integrations-mcp--skills)
- [Coding Agents & Developer Tools](#coding-agents--developer-tools)
- [Guardrails & Safety](#guardrails--safety)
- [Model Routing](#model-routing)
- [Command-Line Tools](#command-line-tools)
- [Browser & Computer Use](#browser--computer-use)
- [Data & Observability](#data--observability)
- [Search & Knowledge Graphs](#search--knowledge-graphs)
- [Apps & Browser Extensions](#apps--browser-extensions)
- [Evaluation & Benchmarks](#evaluation--benchmarks)
- [Open Models & Reproductions](#open-models--reproductions)
- [Games & Real-Time Demos](#games--real-time-demos)
- [Robotics & Embodied](#robotics--embodied)
- [Finance](#finance)
- [Articles & Analysis](#articles--analysis)

<!-- trending:start -->

## Trending

Stars gained in the last 7 days, from our own daily snapshots. Updated 2026-12-28.

| Project                               |  Stars | This week |
| ------------------------------------- | -----: | --------: |
| vercel-labs/agent-desktop             | 29,667 |      +289 |
| NandhaKishorM/laya                    | 36,554 |      +100 |
| jaredpalmer/kev                       | 11,007 |       +75 |
| browser-use/jev-ultrafast             | 25,149 |       +38 |
| jev-chat/jev-chat-jarvis              |  8,746 |       +32 |
| Dongbumlee/ontosmith                  |    354 |       +28 |
| jiwidi/jiwo                           |    338 |       +21 |
| StartLuxLabs/StartLux-Decision        |  1,834 |       +19 |
| shengjidaguai-china/goutoujunshi-chat |    822 |       +19 |
| mode-io/vllm-jev                      |    975 |       +18 |

**New to this list this week:** `monteduro/killmyidea`, `Ying-Kai-Liao/jev-browser`, `daseinlabs/open-jev`, `trungdq88/youtube-sponsor-detection`, `vinilana/jev-eval-agent` and 23 more.

Sortable, with hands-on reviews: [mrjev.com/projects](https://mrjev.com/projects/?sort=rising).

<!-- trending:end -->

## Recent Developments

The Jev ecosystem is days old and moving; these are the changes that affected the projects below.

| Date       | What changed                                                                                                                                               | Source                                                                                   |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| 2026-09-18 | Python SDK 0.7.0. Breaking: Pydantic replaces msgspec, and `system_one()` gains `response_model` to parse answers into your own model.                     | [Release notes](https://github.com/typesafe-ai/typesafe-sdk-python/releases/tag/v0.7.0)  |
| 2026-09-18 | Jev on OpenRouter: `typesafe/jev-1.13` plus a latest alias, at TypeSafe's own price.                                                                       | [Model page](https://openrouter.ai/typesafe/jev-1.13)                                    |
| 2026-09-16 | Jev on Vercel AI Gateway as `typesafe-ai/jev`, through AI SDK 7's experimental evaluate API, with zero-data-retention and no-training as provider options. | [Announcement](https://vercel.com/changelog/typesafe-ai-jev-now-available-on-ai-gateway) |
| 2026-09-15 | JavaScript SDK 0.6.0. Breaking: `Score` criteria became an ordered array.                                                                                  | [Release notes](https://github.com/typesafe-ai/typesafe-sdk-js/releases/tag/v0.6.0)      |

Dated timeline with sources: [mrjev.com/changelog](https://mrjev.com/changelog/).

## What We Found Running These

Every project we review is run in a container with a real Jev key. A sample of what that turned up, and what came of it.

| Project               | What running it turned up                                                                                                                        | Review                                                            |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| pi-warden             | Redaction missed the password in a `postgres://` URL, and the holds database failed on a fresh machine. Fixed by the maintainer the same day.    | [Read](https://mrjev.com/projects/devmortimer-pi-warden/)         |
| jev-router            | v0.3.0 left recent prompts in `/tmp` readable by other users on Linux. Fix merged upstream.                                                      | [Read](https://mrjev.com/projects/gargpratyush-jev-router/)       |
| jev-browser           | Every typing step presses Enter, so filling a contact form submits it.                                                                           | [Read](https://mrjev.com/projects/jkudish-jev-browser/)           |
| tax-doc-classifier    | Right on every IRS page we tried, but `result.form` still names a form for a page that is not a federal form at all; gate on `gated`.            | [Read](https://mrjev.com/projects/kyotofin-tax-doc-classifier/)   |
| abide                 | The README promised zero data retention on every call; on the direct-key path it was never requested, as we confirmed on the wire. README fixed. | [Read](https://mrjev.com/projects/coldteadotai-abide/)            |
| Jev-cu                | The policy gate matches a label already truncated to 120 characters, so a long label can hide the word 'delete'.                                 | [Read](https://mrjev.com/projects/sac-y-jev-cu/)                  |
| typesafe-computer-use | The README said no screenshot is sent; the final answer includes one.                                                                            | [Read](https://mrjev.com/projects/awlevin-typesafe-computer-use/) |
| Foreman               | Codex ran with the Jev key in its environment; since v0.3.0 the key is stripped first.                                                           | [Read](https://mrjev.com/projects/thruwire-foreman/)              |
| jeff                  | `jeff check .` sent a `.pem` private key and a config file with a password, whole. Fixed in v0.1.0; we re-ran the harness to confirm.            | [Read](https://mrjev.com/projects/alurith-jeff/)                  |
| Von                   | The published weights lost their classification head, so the default install answered at random. Restored by the author the same day.            | [Read](https://mrjev.com/projects/wfzyx-von/)                     |

All 143 reviews, with what each tool sends and where: [mrjev.com/best-jev-tools](https://mrjev.com/best-jev-tools/).

## Running Without Jev

Jev is a paid API, so a fair question is which of these still work if you would rather not pay for it ([#17](https://github.com/MrJev/awesome-jev/issues/17)). Two things get mixed up in that question, and they are worth separating.

Routing Jev through OpenRouter or Vercel's AI Gateway is **not** an alternative model. It is the same paid model with a different bill and an extra hop. Many entries offer it, and it changes nothing about cost per decision or licensing.

Pointing a tool at a *different* model is the question people are actually asking. The table below is only what we checked ourselves, by running each tool against a server of our own. A project missing from it means we have not checked, not that the answer is no.

| Tool                                                                                 | Points at a non-Jev endpoint?                                           | How we know                                                                       |
| ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| [Jevvy](https://mrjev.com/projects/panachy-jevvy/)                                   | Yes — `provider: "custom"`, any endpoint, optional key                  | We ran its Claude Code hook against a local server of ours                        |
| [jev-use](https://mrjev.com/projects/shitianfang-jev-use/)                           | Yes — `TYPESAFE_BASE_URL`, and `JEV_BACKEND=mock` for a keyless dry run | We ran its PreToolUse hook adapter against a local server of ours                 |
| [JCR](https://mrjev.com/projects/niazmorshed2007-jcr/)                               | Yes — the SDK's own `TYPESAFE_BASE_URL`                                 | We ran the resolver against a local server of ours                                |
| [hermes-jev-approvals](https://mrjev.com/projects/anpicasso-hermes-jev-approvals/)   | Yes — a custom `base_url` with an optional `key_env`                    | Read in its code and covered by its own boundary test; we did not drive that path |
| [Jev Skills](https://mrjev.com/projects/wuyoscar-jev-skill/)                         | No — an allow-list of exactly two endpoints, both Jev routes            | We tried a third and it was refused, by design                                    |
| [Jev Agent Skill Router](https://mrjev.com/projects/godsboy-jev-agent-skill-router/) | No — one hardcoded endpoint                                             | We had to patch the constant to test it                                           |
| [Jev DSH](https://mrjev.com/projects/devin-axis-jev-dsh-decision/)                   | No — endpoint constant, no override                                     | We injected a fetcher to test it                                                  |
| [jevscan-evm](https://mrjev.com/projects/devtooligan-jevscan-evm/)                   | No — endpoint constant, no override                                     | We patched the line, then reverted and diffed                                     |

For tools that need no Jev at all, the whole Open Models & Reproductions section below is that answer: those projects replace the model rather than the route. Two things to check before picking one. First, the weights' licence, not just the repository's — most are MIT or Apache-2.0 on the code, while the weights vary: OpenThai-SystemOne and PlayJev are Apache-2.0 on both with the base model credited, Von's published weights carry no licence tag at all, and NanoJev declares none on either the model or the dataset. Second, what shape it is: several are a library rather than an API, so choosekit reads probabilities out of a backend you already run and ships an MCP server rather than an HTTP one, while OpenThai-SystemOne and others speak `POST /v1/systemone`, which existing SDK code reaches with a base-URL change.

## Official Resources

- [TypeSafe AI](https://typesafe.ai) - Homepage and early-access waitlist.
- [Introducing System One Models & Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) - Launch post.
- [Documentation](https://docs.typesafe.ai/introduction) - Concepts, the three question primitives, patterns, and API reference.
- [Quick start](https://docs.typesafe.ai/introduction/quickstart) - First API call.
- [Python SDK](https://github.com/typesafe-ai/typesafe-sdk-python) - Official Python client (`pip install typesafe-sdk`).
- [JavaScript SDK](https://github.com/typesafe-ai/typesafe-sdk-js) - Official JavaScript and TypeScript client (`npm install @typesafe-ai/sdk`).
- [Cookbooks](https://docs.typesafe.ai/cookbooks/llm_guardrails) - Official recipes for guardrails, re-ranking, RAG passage classification, citation checks, and more.
- [Patterns](https://docs.typesafe.ai/patterns) - Confidence-gated routing, speculative fan-out, composite scoring, and intent routing.
- [Model changelog](https://docs.typesafe.ai/changelog) - The principal changes in each Jev release.
- [Model jaggedness](https://docs.typesafe.ai/model-jaggedness) - Where Jev is known to be weak, and what to do instead.
- [Evals](https://evals.typesafe.ai) - TypeSafe's published evaluations.
- [Jev on Vercel AI Gateway](https://vercel.com/ai-gateway/models/jev) - Access Jev through Vercel's AI Gateway.
- [n8n-nodes-typesafe-ai](https://github.com/typesafe-ai/n8n-nodes-typesafe-ai) - Official n8n community node: Evaluate adds typed answers to each item, Route sends each item to an output by one answer, and it works as an AI Agent tool.

## Community SDKs

- [jev-php](https://github.com/f-lombardo/jev-php) - PHP client for the System One API, extracted from LLPhant, returning Noul, Choice and Score answers as value objects with token usage.
- [Spring AI TypeSafe](https://github.com/spring-ai-community/spring-ai-typesafe) *(archived)* - Java client for the System One API on Spring `RestClient`, plus Spring AI integrations that use it as a judge, a guardrail, a RAG post-processor and a tool index.
- [typesafe_sdk](https://github.com/nshkrdotcom/typesafe_sdk) *(unmaintained)* - Elixir SDK for the System One API.
- [typesafe-sdk-java](https://github.com/kgonia/typesafe-sdk-java) - Zero-dependency Java client (Java 21+).
- [typesafe-go](https://github.com/Shubham510/typesafe-go) *(unmaintained)* - Go client.
- [kunobi-decision](https://github.com/kunobi-ninja/kunobi-decision) - Rust client, published on crates.io.
- [typesafeai-dotnet-sdk](https://github.com/saibimajdi/typesafeai-dotnet-sdk) - .NET SDK.
- [TypeSafe Swift SDK](https://github.com/krzyzanowskim/TypeSafe) *(unmaintained)* - SwiftPM client whose behaviour follows the official JavaScript SDK.
- [swift-typesafe](https://github.com/ainame/swift-typesafe) - Unofficial Swift SDK following the Python SDK's API, for Apple platforms and Linux.
- [go-jev](https://github.com/mattn/go-jev) - Go SDK with a `jev-cli` built on it, shaped for UNIX pipelines.
- [swift-jev](https://github.com/d-date/swift-jev) - Swift library and CLI for the three primitives.
- [PHP SDK for Jev](https://github.com/sanmai/typesafe-ai-php) *(unmaintained)* - PHP client for the three primitives.
- [AnyDecisionModel](https://github.com/mattt/AnyDecisionModel) - Swift package with one typed-decision protocol over two backends: Jev's `/v1/systemone`, or a small model running locally on Apple silicon through MLX.
- [laya-php](https://github.com/marcreichel/laya-php) - Laravel-ready PHP client for Laya, the open System One model, so a typed decision is a PHP enum rather than a parsed sentence. Self-hosted, no Jev key.
- [jev4k](https://github.com/pambrose/jev4k) - Kotlin Multiplatform DSL and client, published to Maven Central.
- [jev (Go client)](https://github.com/stefafafan/jev) - Provider-neutral Unix client: a question in, a typed answer out, for shells and scripts. `go install`.
- [ruby_decision_model](https://github.com/obie/ruby_decision_model) *(unmaintained)* - Ruby gem with one client for decision models behind several providers: TypeSafe's Jev, OpenRouter (the default), OpenAI, Cloudflare Clef, Perplexity and any `/v1/systemone` server.
- [scala-jev-sdk](https://github.com/ticofab/scala-jev-sdk) - Scala 3 client for `/v1/systemone` on sttp, with typed requests and answers and no effect system bundled. Apache-2.0.
- [typesafe-sdk-java (Premo-Cloud)](https://github.com/Premo-Cloud/typesafe-sdk-java) *(unmaintained)* - Java 17+ client with typed `Ask` declarations that read answers back as enums and records, plus a Spring Boot starter; Jackson is its only dependency.
- [SwiftJev](https://github.com/SoundBlaster/SwiftJev) *(unmaintained)* - Jev backend for the author's SwiftDecision framework: validates Noul, Choice and Score requests and responses on Apple platforms, with a configurable API root for compatible proxies.
- [kojev](https://github.com/ItisNoMatter/kojev) *(unmaintained)* - Kotlin Multiplatform client that takes questions defined as your own enums and sealed types and returns Jev's answers in those types rather than string keys.
- [system_one_client](https://github.com/schainks/system_one_client) - Elixir client for System One decision models across six providers, Jev by default, returning full probability distributions, with a test stub, retries and telemetry.
- [Jev for OTP](https://github.com/dannote/jev) *(unmaintained)* - Elixir client that treats Jev as a peer process: a GenServer replies to it with typed questions and pattern matches on the answer when it arrives. Also talks to self-hosted `/v1/systemone` servers.
- [typesafe-ai (Rust)](https://github.com/Twister915/typesafe-ai) *(unmaintained)* - Typed Rust client for the System One API, with async and blocking backends and retries you can observe.
- [jev-playground (MoonBit)](https://github.com/mizchi/jev-playground) - MoonBit client for the System One API with a one-shot CLI, plus the experiments built on it: Jev-against-Jev gomoku, a shell-command risk gate and runs of the documented decision patterns. Japanese.

## Libraries & Integrations

- [D-means](https://github.com/gogoymh/d-means) - Clustering library in which K-means or another backbone draws the groups and a decision model, such as Jev through OpenRouter, decides where the texts between them belong.
- [Laya for Home Assistant](https://github.com/allenporter/home-assistant-laya) - Home Assistant conversation agent that runs the open Laya decision model locally to pick intents and entities; sibling of a Jev version that uses the hosted API.
- [pijev](https://github.com/TypeLLM/pijev) *(unmaintained)* - Drop-in wrapper for the official Python SDK that asks each question in several option orders and averages the answers, so a decision does not move when the options are shuffled.
- [system-one](https://github.com/iamaamir/system-one) - Provider-neutral TypeScript runtime for typed decisions: the same call runs against Jev, a local implementation, or any `/v1/systemone` endpoint. No licence file.
- [Jev-Mem](https://github.com/libingzheren/Jev-Mem) *(unmaintained)* - Memory layer for long-running agents that routes the frequent memory-management decisions to Jev and leaves the deeper reasoning to the LLM. Comes with a paper.
- [typesafe.pro](https://github.com/chigwell/typesafe.pro) *(unmaintained)* - The full server behind `api.typesafe.pro`, a free anonymous front door that speaks Jev's request shape and forwards to TypeSafe on the operator's own key. AGPL-3.0, so you can run it yourself.
- [jev-cookbook](https://github.com/nexibeo/jev-cookbook) *(unmaintained)* - Fifteen runnable recipes calling Jev through OpenRouter - support triage, dedupe, PII column scanning, reranking, moderation and more - each shipping the output it produced beside it.
- [Advocaat](https://github.com/pithings/advocaat) *(unmaintained)* - Small type-safe TypeScript client for asking Jev about your data, with an agent skill for designing questions.
- [jev-harness](https://github.com/AntonioCoppe/jev-harness) *(unmaintained)* - TypeScript library that wraps Jev answers in policies, confidence gates, shadow mode, and reusable recipes.
- [zod-jev](https://github.com/jomatsu/zod-jev) *(unmaintained)* - Adds Jev semantic checks to Zod 4 schemas. Zod validates the shape; Jev validates the meaning.
- [ruby_llm-typesafe](https://github.com/kieranklaassen/ruby_llm-typesafe) *(unmaintained)* - TypeSafe provider for RubyLLM 2.
- [hono-jev-router](https://github.com/yusukebe/hono-jev-router) - Experimental Hono router that matches requests against plain-language descriptions instead of paths.
- [jev-tree](https://github.com/reachjalil/jev-tree) *(unmaintained)* - Recursive Choice over a taxonomy, for picking among more options than a single Choice question allows.
- [n8n-nodes-typesafe](https://github.com/zampierid4p/n8n-nodes-typesafe) *(unmaintained)* - Community node for n8n that asks typed questions inside workflows.
- [Jev for Home Assistant](https://github.com/AboveColin/HA-Jev) - Home Assistant integration that turns Jev's answers about your house into entities.
- [jevcache](https://github.com/hyperspaceai/jevcache) *(unmaintained)* - Local decision cache keyed on (model, schema, state), with redaction and canonicalisation before hashing, for cheaper repeats and deterministic replay in CI. No license file at the time of writing.
- [invalidate](https://github.com/chopratejas/invalidate) *(unmaintained)* - Gives every remembered fact a lease and asks Jev whether new evidence ends it, so an agent's memory can be made to go stale on purpose.
- [System One Harness](https://github.com/HarnessRouter/SystemOneHarness) *(unmaintained)* - Turns a decision model into an agent loop: it compiles the environment's finite action space into typed questions, gates each step by confidence, and records the trace.
- [Hunch](https://github.com/carldaws/hunch) *(unmaintained)* - Probabilistic control flow for Ruby and Rails, with predicates that read like ordinary conditionals.
- [Jevalyn](https://github.com/Ray-Hughes/jevalyn) *(unmaintained)* - Rails-native decision layer with typed results, guardrails, a router and test helpers.
- [feelings](https://github.com/BoundaryML/feelings) *(unmaintained)* - BAML language support for an AI if-statement: `.feels()` as a real, typed method backed by a decision model.
- [MetaCog](https://github.com/ItIsCuthNotCup/MetaCog) *(unmaintained)* - Wraps a language model in a metacognition loop where a System One judge, Jev or the open Reflex model, picks which branch of reasoning continues.
- [vibecheck](https://github.com/jlowin/vibecheck) *(unmaintained)* - Drops a decision model into ordinary Python code, so a judgement call is a function call rather than a prompt.
- [Discern](https://github.com/doeixd/discern) *(unmaintained)* - Semantic control flow for Effect: patterns, policies and routable procedures built on typed decisions, where an uncertain answer is a branch you must handle.
- [ALGAL](https://github.com/vaportown/algal) *(archived)* - A language and VM for agent programs that wait for approval, resume after a crash and replay what they did, with typed decisions at the branch points.
- [Truffler](https://github.com/kieranklaassen/truffler) *(unmaintained)* - Intent search for Rails: the typed questions you declare about a record are asked when it is saved and the answers stored, so the query at read time is ordinary SQL.
- [Gut](https://github.com/vinibrsl/gut) *(unmaintained)* - Elixir DSL that picks an Elixir value for a subject and a question, with a Jev backend among the LLM ones. On Hex.
- [jev-feels](https://github.com/Qew7/jev-feels) *(unmaintained)* - Ruby and Rails: `email.feels?(:urgent)` as a named question on a field, with `decide` and `score` beside it and validations that use them.
- [Jev Recipes](https://github.com/agencyenterprise/jev-recipes) - Two hundred small decisions as installable TypeScript, each a typed question with its options, for routing, grading, gating, comparing and labelling.
- [jev-demo](https://github.com/gopinav/jev-demo) *(unmaintained)* - Worked examples of every question type against the TypeScript SDK, written to be read in order.
- [MorrowCache](https://github.com/kushals256/jevcache) - OpenAI-compatible proxy that asks a System One model whether a new question is the same one it has already answered, and replays the cached reply when it is. Not the same project as the jevcache above.
- [J++](https://github.com/Towow-ai/jpp) - Experimental language in which a question is a value and methods compose them, with a Python foundation and a Rust runtime, both speaking `/v1/systemone`. Every demo replays a recorded run and says what is unsettled. Chinese and English.
- [Ten Levels of Jev](https://github.com/disler/ten-levels-of-jev) *(unmaintained)* - Thirty worked uses arranged in ten levels, from one `if` statement to an agent that reaches for Jev itself, with a video walkthrough.
- [TypeSafe Playground](https://github.com/TypeSafeAI/typesafe-playground) - Community playground with 110 use cases, A/B input comparison, editable prompts, and games built on typed answers. From the independent `TypeSafeAI` community organisation, not the official team.
- [JEV_sees](https://github.com/CharlesFeng0314/JEV_sees) *(unmaintained)* - Gives Jev eyes: turns an image, a video stream or an RGB-D camera into the structured state a typed question can be asked about, for risk and triage judgments over what a camera sees.
- [Jevstiller](https://github.com/tomerglick57/Jevstiller) - Sits in front of a repeated classification call, trains a local model on Jev's own answers and their distributions, checks the two agree within a budget you set, and then answers most requests itself.
- [DuoMind](https://github.com/j1s4nn/duomind) *(unmaintained)* - OpenAI-compatible local server that pairs a small llama.cpp model for generation with a decision model for the closed questions, so generation stays on your machine.
- [DSPy System One patterns](https://github.com/cmpnd-ai/dspy-system-one-agent-patterns) *(unmaintained)* - Six files, one coding agent, one pattern each, on a single rule: the signature states the question, Jev returns the probability, and plain Python owns the policy.
- [system-one-foundation-models](https://github.com/peterfriese/system-one-foundation-models) - Swift 6 bridge that puts Jev behind Apple's Foundation Models framework, with ticket- and mail-triage example apps.
- [agentrun](https://github.com/Parcha-ai/agentrun) - A workflow DSL for agents with a Jev package for the steps that are decisions rather than generation.
- [jevelry](https://github.com/backant-io/jevelry) - Puts Jev behind ordinary decisions across a codebase and keeps a record of each one it makes.
- [pydantic-ai-go](https://github.com/Kludex/pydantic-ai-go) - Go port of PydanticAI's agent loop, tools and structured output, with a TypeSafe Jev model provider and a generic System One provider alongside the LLM ones.
- [feelings](https://github.com/obie/feelings) *(unmaintained)* - Probabilistic conditionals for Ruby, `Feelings(message).like?("genuinely urgent")`, answered by a decision model through ruby_decision_model, with descriptions and label sets in YAML.
- [Jev Engineering cookbook](https://github.com/Jev-Engineering/cookbook) - Planned set of sixty notebook recipes for Choice, Noul and Score patterns, 33 published so far, each runnable offline on fixtures and labelled with the mode it ran in.
- [switch](https://github.com/osolmaz/switch) - TypeScript framework for decision-model harnesses: your program offers a short list of next steps and the model picks one at a time until it can answer, with chess, wikirace and rubric-judge examples run on Jev.
- [Jev-Interaction](https://github.com/native-bond-lab/Jev-Interaction) - Full-duplex voice agents built on a speech-to-text, LLM and TTS cascade, where each turn-taking moment (wait, yield, backchannel, carry on) is a plain-language question for Jev.
- [TypeSafe Conversation](https://github.com/the-sof/home-assistant-typesafe-conversation-agent) - Home Assistant conversation agent that resolves device commands and questions about the home from Jev's typed answers, or from an open decision model on Ollama; a language model, if you add one, only writes text.
- [dspy-side-questions](https://github.com/cmpnd-ai/dspy-side-questions) - DSPy optimizer for programs that call Jev: a reflection model reads the traces and proposes yes-or-no side questions to ask beside the core question.
- [Understudy](https://github.com/Endgame-Labs/understudy) - CPU-only proxy in front of Jev and other System One models that learns each repeated question from the lead's answers, then answers it locally when it can.
- [effect-questions](https://github.com/saiashirwad/effect-questions) *(unmaintained)* - Semantic judgment as an Effect primitive: yes/no checks, branches and scores over a value inside `Effect.gen`, answered through its Jev provider.
- [jev-resilience](https://github.com/Vicente-MD/jev-resilience) - Spring Boot WebFlux starter that asks Jev whether an HTTP 200 response is really a failure and raises exceptions Resilience4j can count. Jev is the default provider; it fails open without a key unless configured otherwise.

## Agent Integrations (MCP & Skills)

- [TypeSafe skill router](https://github.com/DECRUX9812/typesafe-skill-router) *(unmaintained)* - Hermes Agent plugin that names the one skill worth loading before the model call. Off by default, injects nothing when nothing fits, and does not spend its second request when the first gate is not cleared.
- [jev-mcp](https://github.com/jkudish/jev-mcp) - Proof-of-concept MCP server with ready-made tools for fact checking, prompt-injection detection, and semantic ranking.
- [askjev](https://github.com/pZacca/askjev) *(unmaintained)* - MCP server published on npm, with setup instructions for Claude Code, Claude Desktop, Cursor, and Codex.
- [jev-eval-mcp](https://github.com/BYK/jev-mcp) *(unmaintained)* - Eval-first MCP server that focuses on knowing whether Jev's answers can be trusted for your task.
- [Building with Jev](https://github.com/dbreunig/building-with-jev-skill) - Agent skill for writing programs that call Jev: question design, state structure, confidence thresholds, and diagnosing wrong answers.
- [Jev Sift](https://github.com/kbhuw/jev-sift) *(unmaintained)* - MCP plugin that asks Jev which files, web pages, or text snippets are relevant to a query, so the agent reads selectively.
- [Jevbridge](https://github.com/tacticodotsi/Jevbridge) *(unmaintained)* - ACP and MCP adapter that pairs Jev with any LLM agent, including Codex, Claude, Grok, and OpenCode, for typed decisions and computer use.
- [Hermes Jev Skills](https://github.com/kerpopule/hermes-jev-skills) - Bundle of skills that hand an agent's small decisions to Jev: model routing, skill selection, retrieval filtering, compaction, and computer use, with a routing dashboard. Works with Hermes, Claude Code, and Codex.
- [jev-mcp (burnigtm)](https://github.com/burnigtm/jev-mcp) *(unmaintained)* - MCP server whose tools route the next step and decide whether a partner model is needed, for Cursor, Codex, and any MCP client.
- [jevwire](https://github.com/Brainwires/jevwire) - An MCP server, an embeddable decision library, and an escalate-only Claude Code plugin in one repository.
- [pi-jev](https://github.com/TheoOliveira/pi-jev) - Semantic tool routing and skill discovery for the Pi coding agent: Jev picks which inactive tools to activate for the prompt at hand.
- [Awesome Jev Skills](https://github.com/wuyoscar/jev-skill) - Nine installable agent skills — triage, routing, code review, document and UI work — with a catalogue of scenarios to copy.
- [Jev DSH Decision Engine](https://github.com/Devin-AXIS/jev-dsh-decision) *(unmaintained)* - Decision plugin for agent harnesses: Jev picks the tool, skill or owner and scores the output, while the agent keeps planning and execution. Ships for DeepSeek Harness and iPolloWork.
- [Jevify](https://github.com/altryne/jevify) *(unmaintained)* - Agent skill for finding where Jev fits in an existing codebase, designing the typed questions, and measuring whether it helped.
- [lorenzini](https://github.com/Nanako0129/lorenzini) - Claude Code skills that wait for CodeRabbit, Copilot or Codex to finish reviewing a pull request, then judge whether the verdict actually permits a merge.
- [Jev Studio](https://github.com/utk2103/jev-studio) - One pip install for experimenting: MCP tools for Choice, Noul and Score, prompt libraries and a slash command per cookbook recipe.
- [jevvy](https://github.com/PanAchy/jevvy) - Plugins for coding agents, starting with one that auto-approves shell permission requests it judges harmless and passes everything uncertain to the normal flow.
- [JCR (Jev Capability Resolver)](https://github.com/NiazMorshed2007/jcr) *(unmaintained)* - One tool that searches a nested capability tree and hands the agent only the documented commands and context a task needs.
- [jev-use](https://github.com/shitianfang/jev-use) *(unmaintained)* - Claude Code, Codex and pi plugin that hands the agent steps needing no written output to Jev and leaves the prose to the LLM.
- [hermes-jev-approvals](https://github.com/anpicasso/hermes-jev-approvals) - Approvals provider for Hermes Agent: it judges shell commands and refuses every other task, registering no hooks.
- [jev-judge-mcp](https://github.com/PyModel/jev-judge-mcp) - MCP server that gives a coding agent eleven judgment tools backed by Jev, for the checks whose answers can be enumerated.
- [jevcore](https://github.com/PerryLink/jevcore) - Typed decisions for DeepSeek Harness and any other MCP host, also usable as a plain Node library.
- [system1-agents](https://github.com/ThinkFlowLab/system1-agents) - Prebuilt agents whose decisions come from a System One model, Jev or an open one, covering browser use, computer use, robotics and games, with a scaffold for building your own.
- [System One Connector](https://github.com/itsmostafa/system-one-connector) - MCP connector that gives Claude Code, Claude Desktop, Codex, Hermes and pi an `evaluate` tool, pointed at Jev or at an open System One model you host.
- [quicksilver](https://github.com/UditAkhourii/quicksilver) *(unmaintained)* - Claude Code skill for the bulk judgement calls — which of these files, which of these log lines, which of these tickets — that otherwise get read one by one.
- [dsh-jev-interceptor](https://github.com/AskTheWay/dsh-jev-interceptor) - Judges every tool call and recalled message inside DeepSeek Harness before it runs.
- [Gatekeeper](https://github.com/AgriciDaniel/gatekeeper) *(unmaintained)* - Decides which agent or skill should take a request before the agent picks for itself; tool-neutral rulebooks, installed today as a Claude Code hook.
- [jev-harness](https://github.com/TypeSafeAI/jev-harness) - Research-stage proposal-review contract: an LLM proposes one action, four narrow questions are answered, and code produces evidence for a host to judge — it applies nothing itself. From the independent `TypeSafeAI` community organisation, which its README distinguishes from the official team.
- [jev-code](https://github.com/FrancoisChastel/jev-code) - MCP server giving Claude Code, Codex, Pi and OpenCode five typed tools - classify, check, score, rank, ask - with one request per tool call and the hosts it talks to written down in `SECURITY.md`.
- [pi-jev-skill-picker](https://github.com/safzanpirani/pi-jev-skill-picker) *(unmaintained)* - Takes Pi's generated skill catalogue out of the system prompt and puts a ranking tool in its place, so skills are pulled in on demand instead of carried in every request.
- [Building with TypeSafe Jev](https://github.com/aaddrick/building-with-typesafe-jev) *(unmaintained)* - Agent skill with a code sketch per project shape, and an eval harness that runs the same task with and without the skill and keeps every run's output in the repository.
- [omo-jev-plugin](https://github.com/brianhong-dev/omo-jev-plugin) *(unmaintained)* - Rates how well the next skill or tool fits the work an OmO or senpi agent is doing and passes back a short suggestion. It runs no tool itself and replaces no permission check. Korean.
- [dsh-jev-plugin](https://github.com/luobosibing2/dsh-jev-plugin) - Eleven DeepSeek Harness judgments - skill and file selection, supervision, tool-output filtering, approval help - each configurable and all off by default. The main model still plans and answers.
- [jev-anything](https://github.com/grandamenium/jev-anything) *(unmaintained)* - Agent skill for designing, building, testing and tuning a bounded decision layer, with a client scaffold it writes for you.
- [ReelQL](https://github.com/tomascupr/reelql) *(unmaintained)* - Claude skill and API that turns a video link into one typed JSON document: chapters, scenes, key moments, on-screen text and transcript.
- [Harness Router](https://github.com/Protocol-Lattice/harness-router) *(unmaintained)* - Routes an agent's tool calls, as a hook on every call or a skill you invoke, with MCTS for multi-step decisions.
- [pi-heed](https://github.com/Nyarlathoteppppp/pi-heed) - Checks every side-effecting tool call the pi agent is about to make against what you actually asked for, before it runs.
- [dsh-jev-tools](https://github.com/HorusJiang/dsh-jev-tools) - DeepSeek Harness plugin that judges tool output before it enters the context, screens fetched pages for injected instructions, and gates completion claims. Chinese.
- [ego-jev](https://github.com/ZephyrDeng/ego-jev) - Agent skill that decides each DOM step from the page's candidate elements rather than spending an LLM turn on it.
- [jev-harness (Soilet)](https://github.com/ismaelsoilet/jev-harness) *(unmaintained)* - Five semantic gates in front of a frontier agent, for trivial errors and doom loops, with a dependency-free local deterministic mode. English and Portuguese. One of three projects on this list called jev-harness.
- [jev-permission-gate](https://github.com/madisonrickert/jev-permission-gate) *(unmaintained)* - Claude Code mod that answers auto mode's tool-call question with eight yes/no questions in one request, behind a shell-aware blocklist whose flags Jev can deny but never wave through.
- [dsh-engram](https://github.com/kenz1117/dsh-engram) - DeepSeek Harness memory plugin built on the memory-palace layout - fixed locations as the index, routes that only grow - with cue-only spaced recall. Chinese.
- [jev-for-all](https://github.com/emirbartu/jev-for-all) *(unmaintained)* - Connects Jev to the harnesses agents already code in, from OpenCode to Hermes, so they can ask which skill to load, which tools a step needs, and where to go next in a browser.
- [jev-skill-router](https://github.com/shimo4228/jev-skill-router) *(unmaintained)* - Claude Code hook that asks Jev which skill fits each prompt, in shadow or inject mode, published with the log of the week its author ran it and why they removed it. English and Japanese.
- [paseo-slp-plugin](https://github.com/duongvm57/paseo-slp-plugin) - Supervisor, Lead and Peer roles for a team of Paseo coding agents, with opt-in Jev routing that records a verifiable receipt in shadow mode and binds it when armed. English and Vietnamese.
- [dsh-plugin-jev](https://github.com/cyberofficial/dsh-plugin-jev) *(unmaintained)* - Gives the agent in DeepSeek Harness's web GUI a `jev_ask` tool, so the model calls Jev itself when a decision needs a calibrated answer, with a per-chat usage chip. No licence file.
- [jev-remix-cutter](https://github.com/gnipbao/jev-remix-cutter) *(unmaintained)* - Codex skill and Python CLI for local video remixes: shot and beat detection, Jev judgements on clips pinned to `jev-1.13.0`, and an originality and footage-licence report. Text goes to TypeSafe only after an explicit `--allow-text-upload`. Chinese docs.
- [jevreel](https://github.com/DeepAleph/jevreel) - MCP tools and a skill for searching video without embeddings: frames are tiled into labelled contact sheets, and Noul, Choice and Box questions on Jev 1.14 find, check and locate moments.
- [Jev Workflows](https://github.com/integrate-your-mind/jev-codex-plugin) - Codex and Claude Code plugin whose MCP tools and hooks ask Jev to choose tools or strategies, diagnose failed commands and check completion claims against evidence; automatic consultation is off until enabled.
- [claude-x-jev](https://github.com/charlesdove977/claude-x-jev) *(unmaintained)* - Claude Code skill and commands that hand sorting, checking, scoring and gating to Jev over OpenRouter, with presets for jobs such as email triage, plus an optional hook that, once switched on from shadow mode, lets Jev approve tool calls it is confident about.
- [jevfetch](https://github.com/a2sys-ai/jevfetch) - Web-page reader for coding agents, as a skill and CLI in place of WebFetch: it splits a page into blocks, asks Jev which ones answer the question, and returns those blocks verbatim with their heading paths.
- [Hermes Switchyard](https://github.com/bgrablin/hermes-switchyard) - Hermes Agent plugin that hands skill choice, reasoning effort, model recommendations and session re-ranking to Jev, through TypeSafe or OpenRouter.
- [TokenSlash](https://github.com/JessenReinhart/dsh-tokenslash) - DeepSeek Harness plugin that asks a System One decision model such as Jev which tool schemas and prompt sections a task needs, compacts tool output and routes subagents, with a way to unlock pruned tools. No licence yet.
- [Jev Internal Links](https://github.com/NicoSKOOL/jev-internal-links) - Claude Code skill that crawls your site, shortlists candidate pages locally, asks Jev which page each paragraph should link to, and produces a report for you to approve.
- [dsh-jev-plugin (jackie-cqz)](https://github.com/jackie-cqz/dsh-jev-plugin) *(unmaintained)* - DeepSeek Harness plugin that gives the agent Noul, Choice and Score as tools, with configurable guardrails and result cards in the web UI; a separate project from the plugin of the same name above.
- [Jev Skill Suggester](https://github.com/win4r/jev-skill-suggester) - Codex skill and standard-library Python CLI in which Jev recommends which installed skill fits the task, and can answer that none fits or that it is unsure; a local keyword mode works without a key. Chinese and English.
- [jev-mcp (blakestone-x)](https://github.com/blakestone-x/jev-mcp) - MCP server that gives any agent typed classify, score, check, match and screen tools backed by Jev. Ships offline demos that replay saved replies, so you can try it without a key.
- [pi-typesafe](https://github.com/DevMortimer/pi-typesafe) - Jev inside Pi: a batched evaluation tool for the agent, a terminal playground, and one client and key store that other extensions such as pi-warden share.
- [askjev](https://github.com/shantanugoel/ask-jev-skill) *(unmaintained)* - Hermes skill that calls Jev as a typed tiebreaker and returns Choice, Score or Noul answers with probabilities, so the agent can act or escalate.

## Coding Agents & Developer Tools

- [CodeOtter](https://github.com/dharmeshgurnani/codeotter) - Self-hosted pull request reviewer whose scored rubrics and yes-or-no merge gates come from a System One model, Jev or an open one on the same `/v1/systemone` contract.
- [jev-rules](https://github.com/EliaAlberti/jev-rules) *(unmaintained)* - Scores your standing Claude Code instructions against each prompt and delivers only the ones Jev picks, once per session rather than per message. Ships a pane that shows which rules were chosen.
- [Nerve](https://github.com/keeltrace/hermes-nerve) *(unmaintained)* - Supervisory layer for Hermes agents that adds typed decisions, ranking and verification asynchronously, with Jev authoritative and an open model shadowing it.
- [pi-jev](https://github.com/y0usaf/pi-jev) - Jev as a decision layer for the Pi coding agent in three places: a gate that judges `bash`, `write` and `edit` calls before they run, an output judge that reads what a `bash` call printed, and a tool the model can call directly.
- [matchcn](https://github.com/francesco0242/matchcn) - Semantic index across shadcn-format registries: components are tagged once across six dimensions and committed, and your brief is classified at query time to match against them. Ships as an MCP server.
- [fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction) *(unmaintained)* - Claude Code plugin that replaces the compaction summary with Jev decisions. Every tool call and result is scored; stale ones are dropped or truncated, and everything kept stays verbatim.
- [Jev Codex Router](https://github.com/0xNatoshi/jev-codex-router) *(archived)* - Picks the model, reasoning depth, and speed mode for every Codex turn based on how hard Jev judges it to be. The author reports about 60% lower cost when replaying 237 real turns.
- [Foreman](https://github.com/thruwire/foreman) *(unmaintained)* - Puts Jev as a fast supervisor above slower coding agents such as Codex, starting from a ticket, spec, or bug report.
- [Reflex](https://github.com/monotykamary/reflex) - Mac menu-bar app for the coding agents you run in herdr, where Jev routes what you ask to the right agent and gates permission requests.
- [stingray](https://github.com/Nanako0129/stingray) - Stop hook for Claude Code, Codex and Grok Build that asks Jev whether a turn ended half-done, such as an announced action never carried out, and sends the agent back to finish.
- [Winnow](https://github.com/GhalebDweikat/winnow) *(unmaintained)* - Context sieve for Claude Code. Jev judges each tool result (Read, Bash, Grep output) for relevance before it enters the context window.
- [Jev Review](https://github.com/devagrawal09/jev-review) *(unmaintained)* - Staged code-review workflow for JavaScript and TypeScript with a local dashboard. Jev screens correctness, security, reliability, compatibility, and test risk, then scores severity and suggests a reviewer, with no generative model involved.
- [Jev Review MCP](https://github.com/NiazMorshed2007/jev-review) *(unmaintained)* - Local-first MCP server for continuous software-quality review by coding agents.
- [Stanley Code](https://github.com/devagrawal09/stanley-code) - Bounded Jev workflows for coding agents (formerly jev-code).
- [SkillRanker](https://github.com/Dicklesworthstone/skillranker) - Rust CLI that ranks which agent skills fit the next step from live session context, with Claude Code hooks.
- [JevLint](https://github.com/iamtoomas/JevLint) *(unmaintained)* - Checks code against conventions written in plain English, in a write-check-fix loop with your coding agent.
- [compact-adviser](https://github.com/kunchenguid/compact-adviser) - Agent plugin that asks Jev whether the session is at a safe point to `/compact`, and can run it automatically on Pi and Claude Code.
- [jev-pruner](https://github.com/tamaratran/jev-pruner) *(unmaintained)* - Claude Code plugin that uses Jev to trim long Bash output before it reaches the model, leaving errors, source code, and structured output untouched.
- [perch](https://github.com/lakeday-org/perch) - Semantic linter that reads each method together with its callers and callees before asking about it. Rules are sentences in a YAML file.
- [jev-lint (mizchi)](https://github.com/mizchi/jev-lint) - Checks whether a function does what its name says, whether a comment is still true, and whether a test verifies what it claims, with a cutoff per rule.
- [patdown](https://github.com/tyler-dot-earth/patdown) *(unmaintained)* - Lints a tree against fuzzy rules kept in one markdown file, behind a provider-neutral interface so the judge can be swapped. Its LICENSE is not a recognised open-source license.
- [agent-dispatcher](https://github.com/nahid-sparktales/agent-dispatcher) *(unmaintained)* - Routes a Claude Code or Codex task to one of 27 specialist roles and defines what evidence will count as done.
- [Jot](https://github.com/runta-dev/jot) *(unmaintained)* - A general-purpose agent loop where Jev picks the next move and Jot runs it. No license file at the time of writing.
- [oxlint-plugin-jev](https://github.com/wobsoriano/oxlint-plugin-jev) *(unmaintained)* - Oxlint rules written as plain-English questions about a function, call, JSX element or file, reported when the yes-probability clears your cutoff.
- [Jev Agent Skill Router](https://github.com/GodsBoy/jev-agent-skill-router) *(unmaintained)* - Routes a request to the agent skills it needs, with a confidence floor below which it loads nothing.
- [yummy-pi-extensions](https://github.com/sugarforever/yummy-pi-extensions) *(unmaintained)* - Extensions for the Pi coding agent, each released separately, including a Jev-based model router.
- [JevLoop](https://github.com/zjunlp/JevLoop) *(unmaintained)* - An agent loop whose seven forks are typed decisions rather than LLM calls, keeping the model for writing. Zero runtime dependencies, and the demo runs offline with no key and no install.
- [jev-test-filter](https://github.com/mizchi/jev-test-filter) - Reads a Git diff, scores every test for whether the change can alter its outcome, and prints the arguments your runner already understands. Every failure path runs the whole suite instead, including a diff that did not fit the state budget.
- [jev-kit](https://github.com/jonathanavis96/jev-kit) - Claude Code bundle: a tool-call guard, sub-agent sizing, and Jev wired into search, browsing and review.
- [jev-blindspot](https://github.com/jsk4581/jev-blindspot) *(unmaintained)* - Side panel for Claude Code and Codex that asks what a prompt leaves unsaid before the agent acts on it.
- [claude-jev](https://github.com/0x7067/claude-jev) *(unmaintained)* - Claude Code plugin that sends the small judgements — what kind of prompt is this, does it need tools, does this edit break a rule — to a decision model instead of a frontier one.
- [Lintus](https://github.com/virolea/lintus) - A linter whose rules are sentences in a YAML file: each rule is a question asked of every file it applies to.
- [Keel](https://github.com/codejunkie99/keel) *(unmaintained)* - Local-first macOS workspace around the coding agents you already run: a local Laya selector, or an optional hosted one, proposes the route and the host checks it before Keel applies it.
- [mu](https://github.com/qybaihe/mu) - Coding agent built on pi with a judgement kernel deciding the routine calls. Five languages.
- [ESF](https://github.com/mitkox/esf) - Self-hosted software factory: coding agents in microVMs, changes verified, and the patch and execution evidence kept, with Temporal coordinating the workflow.
- [jevmem](https://github.com/Avinash-jetwani/jevmem) - Automatic project memory for Claude Code, Cursor and Codex, with typed decisions choosing what is worth remembering.
- [Jev Code Reviewer](https://github.com/egma-ai/jev-code-reviewer) *(unmaintained)* - Reviews your own agent's pull requests on your machine and posts nothing to GitHub, prioritising where a human should look rather than restating the diff.
- [KISS](https://github.com/racetozero/kiss) - Rust terminal coding agent with 44 providers that asks Jev for its own decisions; `kiss-coding` holds the client.
- [jev-spec](https://github.com/nozomi-koborinai/jev-spec) *(unmaintained)* - Checks each commit's code against the Markdown specs beside it and fails when they have drifted apart.
- [Software Factory](https://github.com/stratonext/software-factory) *(unmaintained)* - Local pipeline that puts a typed judge between stages, including a secret gate, published on PyPI.
- [Supercov](https://github.com/supercorp-ai/supercov) - Coverage, security and code quality for coding agents. Jev answers twelve quality and twelve security questions about each source file, and the CLI ranks the files so the agent knows what to fix first.
- [jevlint (Go)](https://github.com/codegirl-007/jevlint) - Extracts code units with Tree-sitter and asks whether each passes a rule written in plain language; prebuilt binaries. Unrelated to the JevLint above.
- [agent-stack](https://github.com/korallis/agent-stack) *(archived)* - Turns one Linux machine into a team of coding agents that plans, writes tests first, builds, uses the result and has a second model family review it, with Jev making the routing decisions.
- [dotpals](https://github.com/Rikinshah787/dotpals) - A desktop pal that watches Claude Code, Codex or any agent and says in plain words which files changed, which commands ran and what failed. Runs locally.
- [jev-compaction-plus](https://github.com/cth9191/jev-compaction-plus) *(unmaintained)* - Claude Code compaction that keeps what is still needed word for word and moves the rest to a draft, derived from fast-jev-compaction.
- [fast-jev-compaction for OpenCode](https://github.com/overbit/fast-jev-compaction-opencode) *(unmaintained)* - The fast-jev-compaction approach ported to OpenCode: stale tool history is pruned rather than rewritten by an LLM.
- [code-quality](https://github.com/smixs/code-quality) *(unmaintained)* - Deterministic quality gate for Claude Code, Codex and pi: Git hooks that block test tampering and secrets, with an optional Jev review that adds findings to the report.
- [Gobstopper](https://github.com/vaportown/gobstopper) *(archived)* - A local proxy that compacts long Claude Code and Codex sessions as they run. Jev was one of the scorers that decide what stays; the project is now retired, and asking for Jev falls back to its heuristic scorer.
- [Clean Code Review](https://github.com/frostney/clean-code-review) *(unmaintained)* - Reviews every code file in a pull request against a question set drawn from *Clean Code*: Jev answers, Luna writes the review. Runs on eve with Jev through Vercel's AI Gateway; a hosted version is live.
- [Deeds](https://github.com/danielmiessler/Deeds) *(unmaintained)* - CLI and Claude Code plugin that reads each commit's diff and counts capabilities gained, fixes and upkeep, ignoring commit messages. Needs only a Jev key; only diffs and file paths are sent.
- [jev-lint](https://github.com/ckorhonen/jev-lint) - Fuzzy linter for coding agents: a hook checks each file the agent writes against your team's rules in `.jev-lint/` with Jev and reports violations while the agent is still working.
- [jevmory](https://github.com/romiluz13/jevmory) *(unmaintained)* - Memory for coding agents where every fact is a verbatim quote, graded by Jev into keep, stale, wrong or unsupported, with local SQLite receipts and `jevmory audit` for existing memory files.
- [first-pass](https://github.com/joetawil7/first-pass) *(unmaintained)* - Claude Code plugin with rules and checks that make the agent look around a change before calling it done; an optional Jev judge decides whether a review finding is real harm and what proof a small fix needs.
- [BGTS Context Engine](https://github.com/bgts-ai-org/bgts-context-engine) - Deterministic code-graph context for coding agents on PostgreSQL, Apache AGE and pgvector, over MCP and REST; Jev or a local decider model can optionally re-select the ranked symbols, failing open to the plain ranking.
- [sieve](https://github.com/Sev7eEn7/dsh-sieve) - DeepSeek Harness plugin that filters tool output, prunes old context and discloses skills progressively, with Jev or Laya as the judge of what can go; it never uses the session's own model for that. English and Chinese.
- [Sedum](https://github.com/sedum-dev/sedum) - Plain-English browser end-to-end tests on Playwright, cheap enough to run on every pull request: Jev resolves what each sentence refers to and whether a claim holds on the page. TypeSafe, a compatible endpoint, or Cloudflare Clef.
- [Taste Lint](https://github.com/mblode/taste-lint) - Design review on every commit: 28 blocking checks and more advisory ones, with the fuzzy ones — vague errors, bare confirm labels, empty states — sent to Jev through Vercel's AI Gateway as review notes.
- [jev-code](https://github.com/rhighs/jev-code) - Interactive coding CLI and TypeScript SDK built on Jev typed decisions and constrained AST generation. No licence file.
- [jevlint](https://github.com/Ice-Hazymoon/jevlint) - Semantic lint rules for review questions syntax can't answer, such as a logged secret or an unbounded retry loop, asked of Jev alongside ESLint.
- [Yardsort](https://github.com/joaoh82/yardsort) - Desktop app for running coding agents in parallel, each in its own git worktree, with optional Jev judgements on each change. GPL-3.0.
- [omp-optchat](https://github.com/ericjuta/omp-optchat) - OMP plugin for one endless chat kept in a binary tree of summaries, with five Jev gates through OMP's `judge` role: standing rules, history prefetch, compression hints, tool-call screening and recall. The gates send judged text to the judge's provider. No licence file.
- [pi-jev-context](https://github.com/Nyarlathoteppppp/pi-jev-context) - Pi extension that collapses repeated file reads and, opt-in, has Jev mark the passing-test noise in long logs while code keeps every failure; a recall tool returns anything shortened verbatim.
- [JevHarness](https://github.com/TianyuCodings/JevHarness) - Claude Code and Codex skill in which an LLM writes a task-specific harness that turns observations into typed Jev questions, then revises it from rewards and full traces. No licence yet.
- [optim-jev](https://github.com/Oqura-ai/optim-jev) *(unmaintained)* - Claude Code plugin that uses Jev to drop stale tool output during compaction, route file edits to cheaper models and pick a short list of relevant skills per prompt.
- [jev-demo (SoyJorgePilo)](https://github.com/SoyJorgePilo/jev-demo) *(unmaintained)* - Three teaching demos where Jev answers and code acts on the probabilities: Jira ticket triage, flagging functions for Claude to review, and routing pull requests to rules, Haiku or Sonnet. Spanish.
- [jint](https://github.com/sedulustech/jint) - Semantic linter: rules written in TypeScript build state from Treesitter and ask Jev to classify it, and a callback per rule turns the answers into findings.
- [mergeone](https://github.com/haalp/mergeone) - Merge gateway for agent-written pull requests: a decision model, Jev by default, answers typed questions about each PR, and a policy file you own turns the probabilities into pass, hold or block.
- [adhere](https://github.com/darkmatter/adhere) - Linter for repository rules ordinary linters cannot express: each rule becomes System One questions about the files it covers, run from the CLI or in CI, with Jev as the default provider.
- [JevFlow](https://github.com/Parth1811/JevFlow) *(unmaintained)* - Claude Code plugin that has Claude plan work as phases with shell checks; when the agent tries to stop, it runs the checks and asks Jev whether the work is really done. A live viewer follows several agents on one plan.
- [omp-jev-compaction](https://github.com/jerryfane/omp-jev-compaction) - The fast-jev-compaction approach as a plugin for the omp coding agent: Jev scores every tool call and result, stale ones shrink to a recoverable note, and the rest passes through verbatim.
- [claude-referee](https://github.com/ismaildasci/claude-referee) - Unofficial Claude Code plugin and GitHub Action that sends checkable questions, such as whether a task is really done or which option fits your rules, to Jev and keeps a local log of every check.
- [Jevpact](https://github.com/transcendr/jevpact) - Codex desktop plugin and local service that asks Jev whether the current step has reached a usable conclusion, requests Codex's native compaction at that point, and resumes only the work that is still actionable. macOS development preview.
- [Shed](https://github.com/IAmUnbounded/shed) - Message the coding agents on your Mac from your phone, with a local Laya model choosing which installed harness and model handles each new task. No TypeSafe account or key.
- [judgelint](https://github.com/jpcamara/judgelint) - Linter for conventions written as plain-English bullets in a README: it asks a decision model, Jev by default in its guide, whether each file breaks each bullet and reports violations with line numbers and an exit code.
- [jevlint (INDXDev)](https://github.com/INDXDev/jevlint) - Scores every file in a repository against principles you choose with a decision model, Jev by default, and ranks what to refactor first, with a prompt for Claude Code or Codex to fix it. Unrelated to the other jevlint entries.
- [dalgona](https://github.com/gosuda/dalgona) - Go coding agent (`dal`) and daemon harness (`dalgona`) whose `auto` approval mode asks Jev, directly or through OpenRouter, about actions its static rules cannot settle. A small LLM answers when Jev cannot, and the action is declined if nothing does.
- [fast-compact](https://github.com/NodarDavituri/fast-compact) - Claude Code `/fc` command that trims old tool output and saves the full text to files, with Jev choosing which outputs stay whole; without a key it keeps the newest ones. Leaves `/compact` untouched.
- [Jevstice](https://github.com/veschin/jevstice) - Extension for oh-my-pi that sends an agent's requirements, plans, search candidates and acceptance claims to Jev and keeps each typed verdict as a diagnostic record, not a permission to run or stop.
- [freejarvis](https://github.com/riecodes/freejarvis) - Runs your Claude Code terminals by voice on Windows; with a TypeSafe key, Jev sorts what you say first and answers small talk without calling the model.
- [RayTrace](https://github.com/RayTrace-Inc/RayTrace) - Local sandbox that records what an agent touches, from files to network calls, with Jev ranking the likely causes of each tool call: your request, an earlier result, its plan or the project's instructions.
- [sem-jiff](https://github.com/plannotator/sem-jiff) - Semantic diffs for code review that find moved, renamed, reformatted, extracted and inlined code with tree-sitter. With your own key, Jev gives a second opinion on extracted or inlined helpers that the rules rejected.
- [pi-fast-jev-compaction](https://github.com/joelhooks/pi-fast-jev-compaction) - The fast-jev-compaction approach as an extension for the Pi coding agent: Jev decides for each tool call whether to keep it and its result, stale ones are dropped or cut short, and conversation text stays verbatim.
- [Yoshi](https://github.com/compozy/yoshi) *(unmaintained)* - Proof-of-concept local proxy for Claude Code and Codex: Jev, through Vercel AI Gateway, judges which history is still needed and the proxy omits the rest before forwarding. Its README says the work is moving into CompozyOS.
- [save-token-jev](https://github.com/IAmUnbounded/save-token-jev-clean) *(unmaintained)* - Context compaction for Codex, OpenCode and Claude Code that asks Jev which tool calls and results still matter, and keeps user and assistant text verbatim.

## Guardrails & Safety

- [agent-chaperone](https://github.com/agent-chaperone/agent-chaperone) *(unmaintained)* - MCP proxy that screens a tool call before it runs and the tool result before the agent reads it, combining rules in code with typed judgments. Starts in a shadow mode that blocks nothing.
- [tripwire](https://github.com/noelzappy/tripwire) *(unmaintained)* - Runs seven checks on every LLM response in one Jev call, as AI SDK middleware or an OpenAI-compatible proxy.
- [jev-gates](https://github.com/rashedInt32/jev-gates) *(unmaintained)* - Seven calibrated gates for Claude Code (rules, scope, intent, done, claims, proof, and commit honesty) that escalate but never approve.
- [pi-warden](https://github.com/DevMortimer/pi-warden) - Guardrails for the Pi coding agent. Jev judges every write and edit against the rules in `pi-warden.md`.
- [jev-belay](https://github.com/valentynkit/jev-belay) *(unmaintained)* - Claude Code Stop hook that checks the transcript for evidence before letting a "done" through, and spends one four-question Jev call only when files changed with no passing check since. Fails open on every error path.
- [Abide](https://github.com/coldteadotai/abide) *(unmaintained)* - Hooks into Claude Code, Codex, and OpenCode, and asks Jev one question per rule whether each edit breaks your AGENTS.md or CLAUDE.md rules.
- [jev-guard](https://github.com/leepokai/jev-guard) *(unmaintained)* - Risk-scores every tool call against session context into deny, ask, or allow, and flags prompt injection in tool results.
- [Pi Jev Guard](https://github.com/zszz3/Pi-Jev-Guide) *(unmaintained)* - Pi coding-agent plugin with rules configured by timing, plus risk checks, output redaction, and reminders on repeated failures. Chinese documentation.
- [is-malicious](https://github.com/luantak/is-malicious) *(unmaintained)* - Sends source, configuration, build, and CI files to Jev and points at the files and lines that look deceptive or data-stealing. Its README says a clean report is not proof a project is safe.
- [jevscan-evm](https://github.com/devtooligan/jevscan-evm) *(unmaintained)* - Produces a heat map of likely bugs in EVM code. The author's own warning: a proof of concept whose code they did not read.
- [Jevmind](https://github.com/dealerdefi/Jevmind) *(unmaintained)* - Nine skills over one brain: a shell-command gate, a diff triage, a router and more, each decision appended to a hash-chained ledger that names any record edited afterwards. Runs offline on local reflexes or against Jev.
- [Canny](https://github.com/qkal/Canny) - Stop hook for Claude Code and Codex CLI that refuses a "done" while no check has passed since the last edit. Jev can only relax that refusal and never cause one, and it still blocks with no API key at all.
- [dsh-jev](https://github.com/buberlo/dsh-jev) *(archived)* - Decision layer for DeepSeek Harness whose failure policy rejects the value `allow` at configuration time, from plain JavaScript as well as TypeScript. Its verify script installs the built tarballs into a fresh consumer before testing them.
- [jev-edge](https://github.com/kiwi0719/jev-edge) - Admission control at the traffic edge: an OpenResty module, with Lua and JavaScript packages, that screens requests for prompt injection before they reach the app.
- [Super Jev](https://github.com/Kevthetech143/super-jev) - Puts one judge between an agent and your data: it finds the file, checks the claim, and permits or refuses the action.
- [jev-safety-gateway](https://github.com/dark-hxx/jev-safety-gateway) *(unmaintained)* - Go reverse proxy that sits between nginx and a model backend, judges each request's user input, blocks the harmful ones and passes the rest through untouched. Chinese.
- [sensored](https://github.com/atomicpages/sensored) *(unmaintained)* - Streaming PII redaction for TypeScript with regex and NER detectors, and an opt-in step where Jev confirms a detection before it is redacted.
- [jes](https://github.com/everafterlabs/jes) - Open-source guardrails for AI agents that check prompts, skills, retrieved content, tool calls and responses for prompt injection with a decision model such as Jev or Laya, with thresholds you set; LangChain integration and lessons. Apache-2.0.
- [toolgate](https://github.com/RiskAverseTech/toolgate) - A calibrated tool-call firewall for agents, as a Claude Code mod or `PreToolUse` hook or as an MCP proxy in front of any MCP server: Jev checks each call for being off-task, breaking an explicit constraint or making a choice reserved for you.
- [Jev IDS](https://github.com/jev-sec/jev-ids) - Intrusion detection that shows Jev one network flow and five labelled examples, benchmarked against LLM and classical baselines.
- [guardrails-md](https://github.com/berget-ai/guardrails-md) *(unmaintained)* - Gate for opencode, pi and Claude Code that scores every bash command for destruction, secret leaks and breaches of your `GUARDRAILS.md`, and blocks it above a threshold with a reason the agent can act on.
- [jev-engineering](https://github.com/eugeniughelbur/jev-engineering) *(unmaintained)* - Two coding-agent tools on Jev with benchmarks you can rerun: jev-gate judges each shell command an agent is about to run, and review-router, a GitHub Action, decides from a diff whether an AI reviewer must read the whole pull request.
- [jev-enforce](https://github.com/erkamyaman/jev-enforce) - Claude Code plugin whose Stop and PostToolUse hooks ask Jev one question per rule in your CLAUDE.md or AGENTS.md and send broken rules back to Claude to fix in the same turn.
- [Jev Security Scan](https://github.com/win4r/jev-security-scan) - Reviews Agent Skills, MCP configs and MCP source before install with local static checks and, when enabled, Jev judgments on redacted snippets, reporting file, line, category and what was not scanned. Chinese and English.
- [SLOPGAP](https://github.com/OptikToolsGit/SLOPGAP) - Agent skill that runs Jev checks on an agent's live thinking, chat and tool calls, reports drift to a monitor chat and nudges the agent back on track.
- [WithHuman](https://github.com/BobWithHuman/withhuman-core) - Runtime guard for autonomous coding agents that asks Jev what caused each action and whether it goes against what you asked, before it runs. A local Jev-compatible server can stand in.
- [Suporte Ampère](https://github.com/anwarhermuche/suporte-ampere) - Workshop support chatbot on LangGraph where Jev runs the input and output guardrails, routes each message and gates actions that need approval, while an LLM writes the replies. Also needs OpenAI and Groq keys, or runs a keyless demo mode. Portuguese.
- [jev-sentinel](https://github.com/harshwasan/jev-sentinel) - Checks a coding agent's tool calls before they run, its tool outputs before it reads them and its replies afterwards, with secret scrubbing and optional task pinning; a Pi extension and a Claude Code and Codex plugin. Not the listed jev-guard.
- [pi-jev-auto-mode](https://github.com/jomatsu/pi-jev-auto-mode) *(unmaintained)* - Auto mode for the Pi coding agent that judges `bash`, `write` and `edit` calls with a decision model, Jev by default, and fails closed when no decision can be made.
- [Context Shield](https://github.com/bojieli/context-shield) - Go hook for Claude Code and Codex CLI that asks Jev whether tool output or a subagent reply matches your policy before it reaches the main agent, and can replace it with a notice or ask for a revision.

## Model Routing

- [Astra-Ares](https://github.com/miuuyy/Astra-Ares) - Adjusts a Codex task's reasoning effort mid-run by asking Jev how hard the next step looks. Runs a patched Codex CLI and says it is a reference implementation rather than an app.
- [Agent Orchestration SDK](https://github.com/masonlee39/orchvia) *(unmaintained)* - Orchestration engine for multi-agent work with durable mailboxes and warm sessions, routing each task with a typed decision instead of a manager LLM.
- [jev-router](https://github.com/gargpratyush/jev-router) *(unmaintained)* - Per-turn model routing for Claude Code and Codex. Simple work goes to the fast tier and difficult work to the strong tier.
- [tiershift](https://github.com/iamvatsalpatel/tiershift) - Sends each LLM request to the cheapest model tier that can handle it and escalates on evidence.
- [safer-with-jev](https://github.com/andrelandgraf/safer-with-jev) *(unmaintained)* - Neon Function proxy for the Neon AI Gateway. Jev classifies each request and routes it to the right downstream model.
- [jev-gateway](https://github.com/vinilana/jev-gateway) - Local gateway for Codex and Claude Code that asks Jev which tool to call next and passes everything else to your usual model.
- [JevRouter](https://github.com/BillionsBobby/JevRouter) - Routes each agent step to a model, subagent, Skill, MCP tool, or CLI with one Jev Choice, requiring confirmation for risky capabilities and keeping decision receipts.
- [pi-jev-router](https://github.com/philippdubach/pi-jev-router) *(unmaintained)* - Ranks the OpenRouter catalogue per task, takes the Pareto frontier over quality, cost and latency, and routes pi to the knee point.
- [Helm](https://github.com/Jimuelle07/Helm) *(unmaintained)* - Picks which of the coding agents on your machine should take a task, from an answer set a probe builds, so an agent you have not installed cannot be recommended. Installs as a Claude Code plugin, a Gemini CLI extension, or an Agent Skill.
- [HiRoute](https://github.com/higress-group/HiRoute) - Local-first routing and coordination engine for long-running agent work, with a `jev-decider` extension that routes on typed decisions.
- [stuntd](https://github.com/bladedevoff/stuntd) *(unmaintained)* - Local proxy that speaks the System One protocol, records the typed decisions an app already makes, and learns to answer them itself.
- [BrighTO Router](https://github.com/thusinh1969/BrighTO_Router) - Self-hosted Rust gateway that fronts OpenAI-, Anthropic- and `/v1/systemone`-shaped backends behind one endpoint, with weighted model groups and usage recorded in PostgreSQL.
- [Jevonian](https://github.com/xinyao27/jevonian) *(unmaintained)* - Sits between a coding agent and its providers, picks a model for each turn against quota and cache economics, and records the decision locally.
- [Switchboard](https://github.com/ruban-24/switchboard) *(archived)* - Model and reasoning-effort routing for Claude Code and Codex, model-agnostic and self-hosted.
- [auto-model-router](https://github.com/fstandhartinger/auto-model-router) *(unmaintained)* - Picks a model per turn across any number of OpenAI-compatible providers against cost, cache and quota, with a Claude Code shim.
- [Jevia](https://github.com/assistant-ui/jevia) - Local-first, outcome-based router for coding harnesses: it picks a capability tier per task, applies your safety policy, and learns from recorded execution history.
- [TriRouter](https://github.com/hajdu-patrik/trirouter) - Routes each request across Claude, Codex and other agents, and queues a prompt sent while an earlier one is still running instead of overwriting it.
- [pi-jev-model-router](https://github.com/da-vinci-noob/pi-jev-model-router) - Reads each pi prompt with four typed questions before the turn starts and picks a model tier, with a budget and an automatic fallback.
- [jev-router](https://github.com/dirien/jev-router) - Local pass-through proxy for Claude Code and the Codex CLI that asks Jev which model tier each human turn needs and only moves up within a session, so prompt caches survive. No runtime dependencies.
- [Claude Model Router](https://github.com/alexei-led/claude-router) - Claude Code mod that sets the model and effort for each main-conversation turn from a prompt classifier: Jev by default, or Cloudflare Clef, OpenAI or a local Ollama model. It does not proxy Anthropic traffic.
- [reasoning-router](https://github.com/robertn702/reasoning-router) - Asks a classifier, Jev by default, how much reasoning each step of a coding session needs, so one model handles quick edits and hard debugging; an OpenCode plugin, a Pi extension and a local proxy for Codex CLI. Successor to opencode-jev-router.
- [jev-pilot](https://github.com/Akramovic1/jev-pilot) *(unmaintained)* - Claude Code plugin that asks Jev before each turn for the reasoning effort, subagent model and skill to use, with a decision log, tuning suggestions and an animated pet that says what Jev decided.
- [effortless](https://github.com/HeyCubit/effortless) *(unmaintained)* - Claude Code mod that picks the reasoning effort for every prompt, shows prompt-cache and context state, and hands off or compacts in one click; Haiku by default, Jev with a TypeSafe key.
- [jev-opus](https://github.com/WXK-AI/jev-opus) *(unmaintained)* - Runs Claude Opus 5.5 with the effort level re-decided by Jev at every step, without breaking the prompt cache; CLI plus Claude Code integration.
- [Jev Codex Harness](https://github.com/teo-nex/jev-codex-harness) - Installer and local router that adds a `jev/auto` model to Codex, with Jev picking the model and reasoning effort for each task. Public alpha, for fresh Codex profiles.
- [jev-router (dominicrico)](https://github.com/dominicrico/jev-router) - Claude Code plugin that asks Jev before each prompt, step and subagent which Claude model and reasoning effort to use, with an effort cap and a live status line. A self-hosted System One router can stand in for Jev.
- [jev-router (hyspacex)](https://github.com/hyspacex/jev-router) - Self-hosted router for coding agents and OpenAI-compatible clients that asks Jev about each new task, applies YAML rules to pick a model and reasoning effort, and keeps that choice for the whole session.
- [pi-jev-router (win4r)](https://github.com/win4r/pi-jev-router) - Pi extension that asks Jev to classify a task at task boundaries and picks a model from those Pi has by capability, context size, price and recent failures; it starts in a mode that only suggests. Chinese and English.
- [codex-sift](https://github.com/romanmeclazcke/codex-sift) - Model routing for the Codex CLI: Jev rates how hard each turn is, and a YAML policy turns that into a model.
- [Herdr-Jev](https://github.com/flaviomartil/herdr-jev) - Plugin for the Herdr pane manager that asks Jev to triage each coding-agent turn into a tier and reasoning effort, then hands it to Claude Code, Codex, Antigravity, Kimi or OpenCode, with a local heuristic when there is no key. Workers it starts skip permission prompts unless you set `HERDR_JEV_BYPASS=0`.
- [JAO](https://github.com/ysu7120-lab/Jev-Agent-auto-Orchestration) - Claude Code plugin that asks Jev where each request should run, on which model tier and at what effort, with Korean-first intent definitions; without a key it falls back to Claude Code's own classifier and only advises. PolyForm Noncommercial licence.
- [pi-jev-router](https://github.com/mejiasd3v/pi-jev-router) *(unmaintained)* - Has Jev choose the model and reasoning effort for a Pi session. Reaches Jev through Vercel AI Gateway and needs a gateway key.
- [pi-jewter](https://github.com/bobuk/pi-jewter) - Pi extension that asks Jev before each agent step what kind of task it is and picks one of your configured models and a thinking level for it.
- [jev-effort-router](https://github.com/AlphaPerseii3000/jev-effort-router) - Hermes Agent plugin that asks Jev on each turn which model and reasoning effort to use, through Requesty or OpenRouter; Jev only steers and the chosen model does the work.

## Command-Line Tools

- [jsort](https://github.com/keltokhy/jsort) - Sorts lines along a plain-English dimension by judging them in pairs, so the sort key is a description rather than a field.
- [jev (shaharia-lab)](https://github.com/shaharia-lab/jev-cli) - Rust CLI whose exit codes separate a false gate from an answer inside your abstain band, so a script can take a third branch and ask a person. Lints the request before it spends anything.
- [SemDecide](https://github.com/sharziki/semdecide) - Unix-style CLI for typed semantic decisions: classify, score, filter, and guard inside shell scripts, CI, and data pipelines.
- [jev-repl](https://github.com/aoprisan/jev-ts-repl) *(unmaintained)* - Terminal REPL for shaping System One requests before writing code. Simulates answers when no API key is set.
- [triagedy](https://github.com/m0rphtail/triagedy) - Security alert triage as a Unix filter: JSONL alerts in, typed decisions out.
- [jev-shell-history](https://github.com/mrnugget/jev-shell-history) *(unmaintained)* - Fish-style zsh autosuggestions, ranked by Jev from your recent history.
- [commit-miner](https://github.com/devanshbatham/commit-miner) *(unmaintained)* - Classifies Git commits into bug fixes, security fixes with CWEs, and change types.
- [TypeSafe AI Playground](https://github.com/markjaquith/typesafe-ai-playground) *(unmaintained)* - Rust CLI of Jev experiments, including PHI detection, code-comment review, live tone analysis, and occupation and industry classification.
- [jev-commit](https://github.com/valentynkit/jev-commit) *(unmaintained)* - Pre-commit hook where one Jev call checks whether the commit message matches the staged diff, flags debug leftovers and unmentioned work, and blocks only when it finds a credential.
- [jeff (Alurith)](https://github.com/Alurith/jeff) *(unmaintained)* - Read-only Go CLI that checks files against rules such as unclear responsibility or weak error handling with Jev, locally or in CI.
- [jegrep](https://github.com/can1357/jegrep) *(unmaintained)* - Semantic grep with no embeddings, index, or daemon: it searches the live tree on every run and matches concepts rather than strings.
- [jgrep](https://github.com/keltokhy/jgrep) - Like grep, but the pattern is a description: it filters piped output as well as files and prints a probability per line.
- [jev-cli](https://github.com/Nasrallah-AL/jev-cli) - Typed judgments from the command line, published to npm as `jevctl`.
- [Sniff Test](https://github.com/DanRWilloughby/snifftest) - Prose linter for AI writing tells: countable regex rules run locally, and one judgment question covers the rest.
- [JevGrep (Arifette)](https://github.com/nassim-arifette/jevgrep) - Semantic code search for agents, as a CLI or MCP server: ask what the code does and get source excerpts with paths and line numbers.
- [evoke](https://github.com/evoke-build/evoke) *(unmaintained)* - Turns a sentence into a call of a small program you installed from Git, run only when the confidence gate allows. A CLI, a package manager for those recipes, and a TypeScript SDK over the same core; your overlay may tighten a reflex's effect but never loosen it.
- [slop-grader](https://github.com/lukstei/slop-grader) - Grades prose against twenty-one named writing tics, asking every rule about every line, and writes its findings as a brief for a coding agent to act on.
- [jgrep (kyu1204)](https://github.com/kyu1204/jgrep) *(unmaintained)* - Semantic grep that packs sixteen chunks and sixteen questions per request, with grep's exit codes and a `--diff` mode for linting a change against a rule written in English.
- [webctl](https://github.com/dorkitude/webctl) - Search CLI for agents: results from up to three backends are scored by Jev against your query and an explicit `--goal`, and only the relevant ones reach the agent's context. Its benchmark excludes an arm it could not observe.
- [jev-cli (tumf)](https://github.com/tumf/jev-cli) - CLI and stdio MCP server for the three Jev primitives, with `--value` for shell scripts and structured stderr errors. `auth set` refuses a key as an argument, keeping it out of shell history.
- [jevyoumean](https://github.com/syumai/jevyoumean) - Semantic "did you mean?" for any command: wraps a CLI and proposes the correction a typo was reaching for. Experimental, by its author's own note.
- [jevgrep (dzhng)](https://github.com/dzhng/jevgrep) - Finds code by what it does rather than what it matches: a CLI for coding agents that asks which files and which regions are relevant to a description. Unrelated to the JevGrep above, which has the same name.
- [grev](https://github.com/aurorainfra/grev) *(unmaintained)* - Unix filters that ask a question instead of matching a pattern, so a pipe can select its lines by meaning.
- [sys1grep](https://github.com/uehaj/sys1grep) - Greps by meaning rather than pattern, scoring every line against a description and combining meanings with AND, OR and NOT; a single dependency-free Node file. Japanese and English. Formerly jev-semgrep.
- [jeq](https://github.com/cristianoliveira/jeq) *(unmaintained)* - Typed questions in a shell pipeline, for scripts and agents that want an answer without the boilerplate.
- [NucleiSniper](https://github.com/MorDavid/NucleiSniper) *(unmaintained)* - Runs every Nuclei template in order of relevance to a fingerprinted target, with Jev scoring which findings are likely to matter.
- [tisco](https://github.com/ailiahq/tisco) - Terminal tool that transcribes a folder of video clips, has Jev judge the transcripts against a plain-language request, and previews every move or rename for approval before anything changes, with undo.
- [Nouli](https://github.com/nouli-ai/nouli) - Terminal app, CLI and Rust library that keeps a ledger of decisions and the facts behind them, so later questions to Jev or another System One service can reuse earlier answers.
- [jev-seo](https://github.com/AkashPriyadarshii/jev-seo) - Rust CLI and MCP server for SEO and answer-engine audits of local content and live sites, with Jev scoring pages under a per-run spend cap and a rules-only mode without a key.
- [jevcut](https://github.com/VBS2004/jevcut) - Cuts long videos such as podcasts and talks into standalone short clips: code transcribes the video and enumerates possible cut points, and Jev judges which moments are worth clipping and where each one starts and ends, without ever naming a timestamp itself.
- [riff](https://github.com/scale-venture-partners/riff) - Prose linter with ruff-style rule codes: static rules run locally, and the semantic rules and the document-type check are questions for Jev.
- [jev-axi](https://github.com/shiftynick/jev-axi) - CLI that hands coding agents quick typed judgments from Jev (pick, rate, check, rank, triage, guard), including a guard that judges a command before it runs, plus a GitHub Action.

## Browser & Computer Use

- [jev-browser-skill](https://github.com/hqman/jev-browser-skill) *(unmaintained)* - Agent skill that drives an isolated Playwright Chromium: the agent sets a narrow goal and Jev chooses the in-page actions. Vercel AI Gateway by default, TypeSafe optional.
- [Jev Voice](https://github.com/ronadin2002/jev-cua) *(unmaintained)* - Floating bar for macOS that takes a voice or text command and picks the next action from the Mac's live accessibility controls, looping until the goal is met.
- [Jev Browser Use](https://github.com/wy-coliney/jev-browser-use) *(unmaintained)* - Browser skill that splits the work: Jev handles navigation, clicks, toggles and scrolling while the coding agent thinks and verifies. Uses your existing browser connection, with no extra driver.
- [jev-ultrafast](https://github.com/browser-use/jev-ultrafast) - Fast browser agent from Browser Use. Jev decides each step and which element to act on; a small model is called only when text needs to be typed. The authors report a full Google Flights search in about 7.1 seconds.
- [typesafe-computer-use](https://github.com/awlevin/typesafe-computer-use) *(unmaintained)* - Computer use on macOS without sending screenshots to a large model. The screen is read deterministically and Jev picks the next action.
- [Jev Browser](https://github.com/jkudish/jev-browser) - Headless browser automation through an MCP server, CLI, or library. Jev picks one action per step.
- [Mobilerun Agents](https://github.com/droidrun/mobilerun-agents) - Local agent runtime from DroidRun (formerly Mobile Jev) for Android and iOS phones, where Jev is one of the models that can choose each operation and target, beside planner/executor LLM setups and macro replay.
- [agent-desktop](https://github.com/vercel-labs/agent-desktop) - macOS desktop automation over accessibility trees. Since v0.9.2, its jev-desktop scripts let Jev choose which control to operate and which action to take.
- [Jev-cu](https://github.com/Sac-Y/Jev-cu) *(unmaintained)* - Codex computer-use skill where Jev picks the next element and action from on-screen text, with a local policy gate for sensitive steps. README in Chinese.
- [voice-browser](https://github.com/moritzkremb/jev-voice-browser) *(unmaintained)* - Voice-controlled Chromium: on each partial transcript, one Jev request judges intent, target element, and whether the command is complete or destructive.
- [JevScout](https://github.com/hqman/JevScout) *(unmaintained)* - Coding-agent skill that drives Chrome over CDP to look for jobs on company sites, with Jev scoring pages and links.
- [macbrow](https://github.com/timpratim/macbrow) *(unmaintained)* - Say a command and it runs as AppleScript, or say a web task and it drives Chrome. Its README opens with a warning about an early version tidying a Desktop rather thoroughly.
- [jev-use](https://github.com/savka777/jev-use) *(unmaintained)* - Computer use on macOS, by voice or typing, that reads the screen through the Accessibility tree rather than screenshots. Key stored in the Keychain.
- [Jev Voice](https://github.com/kevinbadi/jev-voice) *(unmaintained)* - Local whisper.cpp for the transcript, then one Jev request picks the action and its typed arguments; code owns execution.
- [Jev macOS Loop](https://github.com/jcpsimmons/jev-macos-loop) *(unmaintained)* - Native macOS GUI automation on Apple silicon: OmniParser CoreML and Apple Vision OCR identify controls locally, Jev selects the action. AGPL-3.0.
- [Jev Desktop](https://github.com/yikangy873-gif/jev-desktop) *(unmaintained)* - Adds a bounded decision loop to Codex Computer Use for browser tabs and native macOS apps.
- [fastbrowse](https://github.com/agent-labs-dev/fastbrowse) - Browser agent that indexes the page into candidates for Jev to pick from, leaves planning and reading to an LLM, and cites a quote from the page for every claim.
- [Jev Social](https://github.com/socai-io/jev-social) - Instagram, TikTok and LinkedIn research where Jev chooses each next operation and a real Chrome session executes it, with the evidence kept.
- [Jev for Chrome](https://github.com/chy4pro/jev-for-chrome) *(unmaintained)* - Manifest V3 port of jev-ultrafast that drives the tab you are already looking at, keeping the same observation format and execution rules.
- [CodexQA Jev Browser](https://github.com/openqa-cn/jev-browser) *(unmaintained)* - Browser automation that indexes the controls inside the page and has Jev choose one, instead of sending a screenshot to a vision model on every step.
- [jev-ultrafast-mcp](https://github.com/jiawei686/jev-ultrafast-mcp) *(unmaintained)* - MCP server that takes a whole browser task in one call and drives the page itself, so the agent never opens a browser.
- [Jevry](https://github.com/michaelswissa/jevry) *(unmaintained)* - Desktop browser agent where a language model plans, a decision model picks the action, and Chromium carries it out.
- [Jev GUI Delegate](https://github.com/YUTA-fywoo/jev-gui-delegate) *(unmaintained)* - Windows and Chrome GUI delegation for Codex: the model hands over a task contract, a local controller runs deterministic steps, and low confidence stops for a person. Chinese.
- [Flick](https://github.com/bgivenb/flick-computer-use) *(unmaintained)* - Local stdio MCP server that executes a whole browser or macOS goal from the agent's goal, values and completion condition.
- [dejevu](https://github.com/idovmamane/dejevu) *(unmaintained)* - Browser agents that act on one look at the page; the default backend is any open model, and `--backend typesafe` makes Jev the chooser instead.
- [BrowserPaw](https://github.com/GoldenLoaf24h/browserpaw) - Drives your everyday Chrome from an agent across fifty MCP tools, with each step decided by Jev or by a decider model it downloads and runs on your own machine.
- [playjev](https://github.com/filedcom/playjev) - Natural-language browser automation for Playwright, in the shape of Stagehand. Not the same project as the PlayJev decision model below.
- [jev-browser](https://github.com/polku-learning/jev-browser) - One core behind a typed SDK, a persistent CLI and an MCP server: native Playwright operations and assertions need no key, and only the natural-language paths call Jev. Japanese.
- [laya-browser-agent](https://github.com/ChenneyZhuang/laya-browser-agent) *(unmaintained)* - Browser agent whose next action is decided by Laya on your own machine, with no cloud and no API key. Japanese.
- [jev-ui-test](https://github.com/buer2233/jev-ui-test) - UI test framework where cases are written as sentences and each step is scored against the page's candidate elements rather than generated, run by pytest with Allure reports. Chinese.
- [jev-sim-use](https://github.com/Ryu0118/jev-sim-use) *(unmaintained)* - Drives an iOS Simulator or Android device without spending a frontier reasoning turn on every tap.
- [arc-cua](https://github.com/shhivv/arc-cua) *(unmaintained)* - Lets a planner hand bounded desktop subtasks to a decision model that runs the UI loop, with a lean macOS driver usable on its own.
- [jevwright](https://github.com/Ice-Hazymoon/jevwright) - Browser tests for business flows written as the steps a user takes: the model finds each control once, and the recording replays without it.
- [jev-agent-browser](https://github.com/forvela/jev-agent-browser) *(unmaintained)* - Bounded browser tasks for a parent agent: Jev picks the next typed action, agent-browser runs it, and ambiguity or a stuck state comes back as a structured handoff.
- [IronBee Express](https://github.com/ironbee-ai/ironbee-express) *(unmaintained)* - Browser agent for checking that a web app really did what the page says: each step is one Jev choice over the page's controls, a text model is optional, and a recorded run replays with no step decisions. Elastic-2.0.
- [Mobile Agent](https://github.com/KYRIE66nb/mobile-agent) - On-device Android agent that reads and taps any app through accessibility and vision; its allow / confirm / block safety gate can be handed to Jev or a self-hosted Laya over `/v1/systemone`, off by default. In Chinese.
- [OpenComputerUse](https://github.com/IAmJSD/OpenComputerUse) *(unmaintained)* - Background computer use for agents as an MCP server, written in Rust: sessions drive an app behind your other windows, and plain-English recipe steps are placed by one Jev (or Clef) choice over the window's interactive elements, stopping when it is not confident.
- [GhostHand](https://github.com/dushyantzz/Ghosthand) - Windows desktop assistant: focus an app, press Ctrl+Win and describe the task; it reads UI Automation controls and has Jev choose each action through Vercel's AI Gateway, with human-in-the-loop checks.
- [Chrome Relay](https://github.com/aindeev/agent-chrome-relay) - Lets coding agents use your signed-in Chrome on macOS in background tabs, carrying out a whole goal per command with Jev (or Claude Haiku through Claude Code) choosing only the steps it cannot fill or replay. With Jev on, page text of agent tabs goes to TypeSafe.
- [Midscene JEV Runner](https://github.com/KiritoKing/midscene-jev-runner) - Community runner for Midscene Test that adds `jevAct`, `jevAssert` and `jevWaitFor` nodes over a Playwright page, with a bounded non-text action space: click, select, scroll, wait, dismiss.
- [ego-decision-layer](https://github.com/jiangkoumo/ego-decision-layer) - Replaces the per-step LLM turn in the ego lite browser with one Jev call that picks both the action and the target element, while code observes, executes and fails closed. The installer takes over the official ego-browser skill entry unless you pass `--no-wire`.
- [System One Computer Use](https://github.com/brainstormity/System-One-Computer-Use) *(unmaintained)* - Prototype screenshot loop that asks Jev for the next click, keystroke, scroll or site to open and carries it out with pyautogui or on an Android phone over adb, with a local dashboard that records each run. It controls the real mouse and keyboard.
- [Jev Mobile](https://github.com/xinwang-nwpu/jev-mobile) - Operates an Android phone from one sentence: Jev picks one action per step from the accessibility tree, executed over ADB, with a local or vision model available to take over. Chinese and English.
- [jev-browse](https://github.com/danielnc/jev-browse) - Helpers for browser-harness that let Claude Code or Codex hand off a whole website sub-task in one call, with Jev deciding each step and returning the outcome or a typed reason it stopped. A port of jev-ultrafast.
- [Jev Desktop (Windows)](https://github.com/jacks3tr/Jev-Desktop) - Lets an agent hand off a Windows desktop task through MCP or the command line: Jev observes windows, chooses controls and types supplied text, and the agent gets the result or a request for help. Alpha.
- [CUA-JEV](https://github.com/ZJU-REAL/CUA-JEV) - Computer-use agent framework for Windows: a text model proposes typed actions, Jev picks the action and the route that runs it (GUI, DOM, UIA, COM, CLI, MCP or file API), and a guard and a separate verifier check each step.
- [karpo-browser](https://github.com/machinepulse-ai/karpo-browser) - Browser for AI agents, as an MCP server and Claude Code plugin, in which your agent's model plans and reads while a decision model picks each click, keystroke and scroll from the page's own options. Jev through OpenRouter by default, or any System One endpoint you host.
- [jev-mcp](https://github.com/legostin/jev-mcp) - MCP server that lets Claude Code, Codex and other agents drive a real Chrome browser. The agent plans, and Jev makes the small calls: which element, which suggestion, whether to dismiss a banner. Works through TypeSafe or OpenRouter.
- [jev-ego](https://github.com/romaluev/jev-ego) - TypeScript browser agent for the ego lite browser on macOS that uses jev-ultrafast's indexed actions and asks Jev for the next move, one request per step.
- [Doppio](https://github.com/bigai-nlco/Doppio) - Full-duplex voice agent for macOS from BIGAI that keeps listening while it speaks and works in your apps, with Jev choosing controls and simple edits and a reasoning model handling the rest. Also needs a reasoning-model key and local speech servers.
- [jevdrive](https://github.com/awesamarth/jevdrive) - Computer use for coding agents on macOS: the agent hands over a goal through MCP, the CLI or a library, and Jev picks each click and keystroke through Cua Driver. Alpha.
- [jev-browser (Ying-Kai-Liao)](https://github.com/Ying-Kai-Liao/jev-browser) - Browser automation as a library, CLI and MCP server. The calling LLM names one outcome per step; a single Jev request picks the element, action and value and says whether the step is done, blocked or irreversible, and Playwright performs it.
- [Versailles](https://github.com/graseeel/Versailles) - Voice-driven desktop computer-use agent for macOS, Windows and Linux. Jev is one of two built-in decision providers for choosing the next action, next to a text model you bring for multi-step requests.

## Data & Observability

- [pg-jev](https://github.com/realZachi/pg-jev) *(unmaintained)* - PostgreSQL extension to filter, rank, and classify rows with plain-language conditions.
- [jevql](https://github.com/kylemclaren/jevql) *(unmaintained)* - A psql-shaped CLI and Go/TypeScript/Python SDKs that add `jev()`, `jev_prob`, `jev_choice`, and `jev_score` to queries against a vanilla Postgres with no extension. The SQL runs on the server and Jev judges the surviving rows in batches.
- [duckdb-jev](https://github.com/colliber/duckdb-jev) *(unmaintained)* - DuckDB extension that returns Jev's answers as real SQL types.
- [Jev Logs](https://github.com/reachjalil/jevlogs) *(unmaintained)* - Scores OpenTelemetry logs for diagnostic value, priority, and routing before expensive LLM analysis.
- [pg_typesafe](https://github.com/giuliosmall/pg_typesafe) *(unmaintained)* - Pre-alpha PostgreSQL extension that calls Jev from SQL for Choice, Noul, and Score, with `EXECUTE` revoked from `PUBLIC` by default.
- [tax-doc-classifier](https://github.com/kyotofin/tax-doc-classifier) *(unmaintained)* - Classifies tax-document pages into IRS forms and page kinds with one Jev request per page, driven by a JSON file of form descriptions.
- [doc-router](https://github.com/misbahsy/doc-router) *(unmaintained)* - Rust tool that asks Jev which PDF pages actually need OCR, extracting text pages locally and sending only the rest to your OCR provider.
- [DocJev](https://github.com/jerryjliu/docjev) *(unmaintained)* - Classifies and splits PDF, DOCX and PPTX with Jev and local OCR, asking one typed question per page and per boundary in a single request. Ships the manifest, per-call records and error analysis behind its benchmark.
- [Jeview](https://github.com/andududu/jeview) *(unmaintained)* - Local gateway and live map of every Jev call your code makes, in one dependency-free file. It holds the key itself: a caller's own bearer token is dropped rather than forwarded, and with no key set it will not proxy at all.
- [jev-ultralightspeed](https://github.com/collapseindex/jev-ultralightspeed) *(unmaintained)* - Packs many items into one Jev request for bulk classification. If any item in a pack comes back unanswered it raises and names the item rather than returning a partial result.
- [jevframe](https://github.com/ktaletsk/jevframe) *(unmaintained)* - A `.jev` accessor for pandas and Polars: the request is built from the columns you name and nothing else in the row, and a failed row raises naming the row instead of becoming a null.
- [JEV DataOps](https://github.com/RenaGao/jev-dataops) *(unmaintained)* - Traceable pipeline for training data: upload, screen with Jev, evaluate, fine-tune your own model, then evaluate the result, through a browser workbench or a CLI.
- [Reflex](https://github.com/datadog-labs/reflex) - Rust library for control loops over observability data: metrics and forecasts become typed state, a model recommends an action, and it is committed only if the guards and invariants you declared hold. Not the same project as the open model of the same name.
- [Jevflake](https://github.com/KranzL/Jevflake) *(unmaintained)* - A dbt package and Terraform module that let Snowflake ask a typed question about a row, so the answer comes back as a column you can filter, join and test.
- [jevernetes](https://github.com/sunil-sadasivan/jevernetes) - Reads Kubernetes logs, decides which lines matter and what to investigate next, and hands off to an agent. Rust, with an offline mode.
- [jev4pg](https://github.com/Sheltercosmo/jev4pg) *(unmaintained)* - A self-developing SQL database with semantic operators and natural-language queries backed by Jev.
- [Jevaro](https://github.com/columnar-tech/jevaro) *(unmaintained)* - Python batching proxy that asks the same Jev questions about many states and streams the answers back as Apache Arrow, one row per state and one column per question, with Python and JavaScript readers.
- [Jevline](https://github.com/tsale/jevline) - Starts from one confirmed-malicious process, account or host in a telemetry export and asks Jev, round by round, which linked activity belongs to the same incident; returns a timeline and evidence table for analyst review. Experimental.
- [SOLO](https://github.com/0814wdwd/solo_jev) *(unmaintained)* - Reorders rows and fields so a prefix-caching backend reuses more work when a decision model judges every record in a large table; ships a vLLM backend for the open AutoTrust JEV-9B model and works with your own.
- [jevotron](https://github.com/ai4curation/jevotron) *(unmaintained)* - CLI for field-level anomaly detection in tabular, structured and text files, SQLite and DuckDB, flagging the fields worth a second look with Jev. BSD-3-Clause.
- [JEVDB](https://github.com/PDAIS/JEVDB) - DuckDB extension for semantic queries that batches row-level decisions on Jev in one stage, with an OpenAI-compatible LLM backend as the alternative and a Colab notebook.
- [neatroots](https://github.com/neatlogs/neatroots) - Local-first viewer that records, checks and replays an agent's runs; its yes/no checks go to a Jev-compatible decision model, local Laya by default or Jev when you opt in.
- [duckdb-jev (prasanthj)](https://github.com/prasanthj/duckdb-jev) *(unmaintained)* - Native C++ DuckDB extension that runs Noul predicates, Choice classification and Score rubrics on Jev from SQL, batching and streaming requests across rows with retries, caching and per-query budgets.
- [jev-curate](https://github.com/AkashPriyadarshii/jev-curate) - Rust tool with Python bindings that streams Parquet and JSONL datasets through Jev rubric questions per row and keeps or drops each record verbatim, for curating synthetic and pretraining data.
- [jev-bigquery-cloudrun](https://github.com/jeffonelson/jev-bigquery-cloudrun) - Classifies support tickets in BigQuery by calling Jev from Cloud Run.

## Search & Knowledge Graphs

- [Factoid](https://github.com/Endgame-Labs/factoid) - Turns documents into short cited facts, each tied to its place in the source, with Jev as the default decision model for classifying, linking and settling contradictions.
- [Jev Search](https://github.com/superagents-lab/jev-search) - Search the web in plain language: Jev answers typed questions about your request, and the app uses those judgments to pick the query, the sources and the time range before ranking what comes back. Installable from the browser as an app.
- [Blink](https://github.com/ellipsis-dev/blink) *(unmaintained)* - Semantic codebase search. At each directory level Jev ranks which files and folders are most likely relevant and sends more walkers there.
- [neo4jev](https://github.com/jexp/neo4jev) *(unmaintained)* - Navigates a Neo4j graph by having Jev score neighbouring relationships, then beam-searching for the most probable path.
- [jev.nvim](https://github.com/valentynkit/jev.nvim) *(unmaintained)* - Neovim plugin that splits the buffer into functions with Treesitter, has Jev score each one against a plain-language question, and lists the answers in the quickfix window ranked by probability.
- [ConsciousDB](https://github.com/bodepudimuneendra-netizen/ConsciousDB) - Agentic GraphRAG with a swappable decision model, either the Jev API or a local Laya checkpoint, for Neo4j and other graph databases.
- [jev-doc-search](https://github.com/VectifyAI/jev-doc-search) *(unmaintained)* - Long-document search that walks a PageIndex tree and asks Jev which branches to open.
- [jev-graph-search](https://github.com/Emlembow/jev-graph-search) *(unmaintained)* - Jev-assisted retrieval over local Markdown, Obsidian vaults and Logseq, keeping the evidence it used inspectable.
- [Jev RAG](https://github.com/aifabrice/jev-rag) - Local knowledge search with seven selectable pipelines, BM25 plus Jev reranking by default, streaming cited answers over your own document folder.
- [dsh-paper-reader](https://github.com/GGboya/dsh-paper-reader) - DeepSeek Harness plugin that turns the workspace into a paper-reading bench: PDF transcription and search, with keyword candidates reranked by Jev and a fallback to keyword order without a key. Chinese and English; no licence file.
- [LLM Wiki v2](https://github.com/crow-hq/llm-wiki-v2) - An LLM-maintained wiki on Google's Open Knowledge Format with librarian and researcher agents, where a System One classifier (Jev via OpenRouter or TypeSafe, or a local server) routes each question to the right note. AGPL-3.0.
- [jevcrawl](https://github.com/RayenMlayeh/jevcrawl) *(unmaintained)* - MCP server and CLI that crawls a site for an agent's question, with Jev scoring pages and links to decide what to follow and which passages to return verbatim with sources.
- [jev-linkmap](https://github.com/stas4000/jev-linkmap) *(unmaintained)* - Rebuilds a site's internal links: code crawls pages and shortlists targets and anchor phrases already in the copy, and Jev decides which links to place. An optional deep model rewrites the rubric.
- [Oko](https://github.com/bartlomein/oko) - Local code search for coding agents over MCP: candidates from keywords, symbols and file structure, then Jev picks the excerpts that answer the question. Selected snippets are sent to TypeSafe; `--no-jev` keeps keyword ranking only.
- [JevGPT](https://github.com/sunyasheng/JevGPT) - Research code for a paper in which Jev inspects sources in parallel while a language model plans the research, with frozen configs, per-item records and a script that rebuilds the paper's tables.
- [JevGraph](https://github.com/chenmingtang830/jevgraph) - Builds candidate knowledge graphs from PDF, DOCX, PPTX or text: entity pairs are found locally, Jev picks each relation from a fixed schema, and every edge keeps its source text span. Exports to CSV and Neo4j; calls Jev through Vercel AI Gateway.
- [OntoSmith](https://github.com/Dongbumlee/ontosmith) - Builds a Neo4j knowledge graph under an ontology you approve first: models propose candidate facts and Jev judges each one against its evidence before anything is written, with search, an API, an app and MCP on top.
- [jev-reranker](https://github.com/hotchpotch/jev-reranker) - Python library for RAG in which Jev judges which retrieved passages are useful evidence for a query, to filter them out or rerank them.
- [hev reranker](https://github.com/hev/reranker) - Python library that uses a decision model as a reranker in three request shapes (per pair, a batch, or one choice), Jev by default and other vendors or open models with one argument, with notebooks from a talk.
- [jev-retrieval](https://github.com/romeromarcelo/jev-retrieval) - Code and document search CLI in Rust: BM25 finds candidates and Jev decides which ones answer the query.

## Apps & Browser Extensions

- [Ask Jev](https://github.com/kuhung/ask-jev) - Retro web app that answers everyday dilemmas with one Jev Noul, Choice or Score, with a built-in fallback when no key is set.
- [Fleo](https://github.com/openairlabs/fleo-by-flyweel) - SEO and answer-engine content writer and TUI that uses Jev, through OpenRouter, for its typed audit decisions.
- [Jev × WebMCP](https://github.com/sdras/jev-webmcp-extension) *(unmaintained)* - Chrome extension that discovers the WebMCP tools a page exposes and has Jev choose which one a sentence means, then fills in its arguments.
- [JevIntent](https://github.com/Nisaka520/JevIntent) *(unmaintained)* - WeChat plugin that reads intent, tone and reply posture from a long-pressed message and shows the verdict locally. Sends nothing and changes no chat history. Chinese.
- [jev-哑巴微信](https://github.com/wuxie888/jev-yaba-wechat) *(unmaintained)* - Helper beside the WeChat window on macOS: an LLM drafts several possible replies and Jev scores them, leaving you to press send. Chinese.
- [Jev demos](https://github.com/mayank953/Jev) *(unmaintained)* - Seven side-by-side demos that run with no keys and label themselves simulated. Each visitor's key gets its own budget by fingerprint, and any key is redacted out of upstream errors.
- [Marmalade](https://github.com/AlexjComeau/marmalade) - Asks AI engines the questions your buyers ask and has Jev grade every answer: which brands it really means, which it recommends and whether it gets your facts right.
- [Passage (Working Memory Jev)](https://github.com/AustinAWay/Working-Memory-Jev) *(unmaintained)* - Localhost tool for educators that flags where instructional text may ask a reader to hold too many ideas at once. Its evaluation opens by naming the two tests its own model fails. Custom licence, not open source.
- [RikkaHub Plus](https://github.com/MiaoWuNYA/rikkahub-sillytavern-android) - Android chat client with a built-in Jev client: it scores stored memories for relevance in batches before retrieval, and exposes Jev to the model as a callable judgment tool. Endpoint and key are set in its settings. Chinese documentation.
- [unclutter](https://github.com/kitze/unclutter) - Browser extension that removes page clutter using Jev and reusable template rules.
- [TypeSafe AdBlock](https://github.com/realZachi/typesafe-adblock) *(unmaintained)* - Chrome extension that asks Jev whether each DOM element is an ad and removes the ones that are.
- [Jev Moderation Bot](https://github.com/brainstormity/S1-Discord-Moderator) - Discord bot that filters spam and scam links in real time and escalates repeat offenses.
- [jevmeter](https://github.com/ChetasLua/jevmeter) *(unmaintained)* - Scores every sentence in a video and renders a live Jev meter as a 16:9 edit.
- [jev-skip](https://github.com/valentynkit/jev-skip) *(unmaintained)* - Browser extension that reads the caption track and paints a sponsor-probability overlay on the YouTube seek bar before the intro ends, with no crowd database. The author reports catching 77% of SponsorBlock's sponsor seconds across 23 videos at $0.0008 per video.
- [Jev Chat](https://github.com/w3cj/jev-chat) *(unmaintained)* - Chat-style command bar where Jev picks the tool, arguments, and reply type, and code builds every reply from tool data.
- [Sharp](https://github.com/tshmieldev/sharp) - Browser extension that filters your X timeline by plain-language rules, with Jev as the default classifier.
- [lurk](https://github.com/getanyapi-com/lurk) - Self-hostable Reddit buyer-intent finder that uses Jev to judge every post and comment a scan reads.
- [jev-paint](https://github.com/achimala/jev-paint) *(unmaintained)* - Local app that turns Jev's per-pixel probability distributions into paintings.
- [Live Jev](https://github.com/okinaaudio/live-jev) *(unmaintained)* - Control Ableton Live with one sentence, in Japanese or English, from a bar that appears over the session and gets out of the way.
- [x-scanner](https://github.com/oso95/x-scanner) *(unmaintained)* - Chrome extension that labels every post you scroll past on X with six typed questions per post, and counts what it costs in the corner.
- [RefGarden](https://github.com/AlbionaHoti/refgarden) *(unmaintained)* - A three-dimensional reference gallery over The Met, NASA, Cosmos, and the Prelinger Archives, with Jev choosing the search phrases.
- [Cheshi](https://github.com/CheshiAI/Cheshi) *(archived)* - A macOS workspace for Codex where Jev finds past sessions and the decisions made in them. Apple silicon only.
- [dasheng](https://github.com/wquguru/dasheng) *(unmaintained)* - Read English aloud and see which words were wrong: streaming speech recognition transcribes, Jev judges word by word, and both models can run on your own GPU.
- [Vibe Check for X](https://github.com/RafalWilinski/vibecheck) *(unmaintained)* - Chrome and Firefox extension that scores a draft X post on a dozen dimensions and gives a send-or-don't verdict before you publish.
- [Crush Monitor](https://github.com/FerryCorleone/crush-monitor) - Reads a WeChat conversation and labels each message with emotion and intent, rating how your own replies landed. Local, with your own key.
- [Jevmail](https://github.com/fazlerocks/jevmail) *(unmaintained)* - Read-only Gmail triage that sorts an inbox into five trays with an urgency score, running locally through a gateway key.
- [Call Coach](https://github.com/ZeroGold/call-coach-ai) *(unmaintained)* - Listens to a live sales call and, after each sentence, tells the rep what to do next with a confidence score.
- [Jev Explained](https://github.com/davila7/jev-explained) *(unmaintained)* - Interactive playground that walks through a typed request and its probabilities, with your own key.
- [jev-mail-classifier](https://github.com/parth-kp/jev-mail-classifier) *(unmaintained)* - Config-driven inbox classifier that tags, moves, flags and notifies from typed answers.
- [Jeved](https://github.com/mossyfield/ST-jeved) *(unmaintained)* - SillyTavern extension that asks your own questions about each reply and, when a rule matches, adds a line to the prompt, rerolls, or runs a script.
- [Shapeshift](https://github.com/anishfn/shapeshift) *(unmaintained)* - One text box that turns what you type into the right small interface, an event card or a checklist or a bill split, with Jev choosing which; falls back to rules when no key is set.
- [Book of Answers](https://github.com/csskrtao/jev-to-answer) *(unmaintained)* - An LLM lays out the options for an everyday dilemma and Jev picks one, with a page for keeping and re-reading past answers. Chinese.
- [Yanwai](https://github.com/YIRC99/yanwai) - Android accessibility app that reads the visible WeChat conversation and shows emotion probabilities, possible subtext and a suggested reply beside a message. Chinese.
- [QuantStudio](https://github.com/quantskills/QuantStudio) - Local research and trading workbench with a Jev module that watches positions and grades trade plans. Chinese. GPL-3.0.
- [狗头军师 Chat](https://github.com/shengjidaguai-china/goutoujunshi-chat) - Reads the chat window on a Mac, analyses the relationship and drafts a reply. Chinese.
- [jevclip](https://github.com/cclank/jevclip) *(unmaintained)* - Judges a video's transcript segment by segment and cuts two versions, a short highlight reel and a full one with the filler removed, writing down why each cut was dropped. Chinese.
- [WeChat Jev Assistant](https://github.com/yushen100/wechat-jev-assistant) *(unmaintained)* - Windows desktop tool that reads the local WeChat transcript, redacts it, and returns the stage of the conversation and what it needs. Chinese.
- [jev-chat jarvis](https://github.com/jev-chat/jev-chat-jarvis-ios) - iOS custom keyboard that shows a message's intent, its risk and candidate replies inside whichever chat app you are already in. Chinese.
- [Jev Chat Assistant](https://github.com/jev-chat/jev-chat-jarvis) - Android chat assistant that reads the conversation on screen through the accessibility service, has Jev judge the other person's intent and the risk, and fills in a drafted reply that you send yourself. Chinese and English editions.
- [JevChat-Windows](https://github.com/jev-chat/jev-chat-windows) *(unmaintained)* - Windows companion that reads chat windows, WeChat among them, by screenshot and offline OCR, has Jev judge intent and offers three replies to fill in. Sending stays manual. Chinese.
- [jev-chat jarvis for Mac](https://github.com/jev-chat/jev-chat-jarvis-mac) *(unmaintained)* - Read-only floating panel for chat apps on Apple Silicon Macs: reads the window through accessibility or OCR, judges intent and risk with Jev in the cloud or the open decider-2b model offline, and drafts replies in several styles. Chinese.
- [slop-filter](https://github.com/adamnroman/slop-filter) *(unmaintained)* - Chrome and Firefox extension that hides AI-generated posts and comments on X, LinkedIn and Reddit.
- [JevBystander](https://github.com/Nisaka520/JevBystander) *(unmaintained)* - Android accessibility reader for WeChat that judges the other person's message and shows three short prompts: it writes no replies and modifies nothing. Chinese.
- [Paper Radar](https://github.com/Eliot5566/paper-radar) - Reads the morning's new arXiv papers against interests you write in plain English and surfaces the few worth opening.
- [sift](https://github.com/bohutang/sift) *(unmaintained)* - Chrome extension that labels every post on X - substance, humor, chit-chat, promo, junk - flags the AI-written and off-topic ones, and hides whichever categories you turn off. The author reports about $0.00003 per post.
- [jev_antispam_bot](https://github.com/backmeupplz/jev_antispam_bot) - Telegram bot that asks whether each group message is spam and deletes only high-confidence matches. Administrators are exempt, and a channel identity only when a fresh lookup proves it is the group's own linked channel.
- [hey-jev](https://github.com/henryklunaris/hey-jev) - Mac voice assistant that maps what you said onto an action - apps, windows, volume, Spotify, dark mode - and handles two instructions in one sentence.
- [txt](https://github.com/421news/txt) - Text-only pseudonymous forum whose moderation is a typed judgment per post. Spanish.
- [BridgeClip](https://github.com/bridge-mind/bridgeclip) *(unmaintained)* - Desktop app that cuts long videos into short clips, asking which moments are strongest and whether a cut still makes sense on its own.
- [Jadense in Zotero](https://github.com/jadense-ai/jadense-in-zotero) - Zotero reading assistant that classifies your library with typed questions. Chinese.
- [OmniStudio](https://github.com/kunpengtalk/OmniStudio) - Local-first desktop workbench for llama.cpp, vLLM and SGLang that also serves `/v1/systemone` through its own gateway, with the contract written down field by field. Chinese.
- [emotion-system](https://github.com/bvsden/emotion-system) *(unmaintained)* - Reads an AI companion's emotion out of what it wrote itself rather than assigning one, through OpenRouter. Chinese.
- [osso](https://github.com/Fars29/osso) *(unmaintained)* - Chrome extension that strikes the filler out of a page and leaves the substance.
- [Touxian](https://github.com/sssssjw11/touxian) *(unmaintained)* - Desktop and Android attention workbench: reads your notifications, checks what they rest on, and tracks the deadline rather than the fact that you saw them. Chinese.
- [Kibu](https://github.com/madhurjyadc/kibu) *(unmaintained)* - A desktop pet for the Mac that takes an instruction, does the work across files, apps and websites, and shows its evidence.
- [spinlens](https://github.com/Aolibibi/spinlens) *(unmaintained)* - Scans a Bilibili video's comments for rhetorical moves rather than arguments - false balance, labelling, muddying - and quotes the evidence for each of eight labels. Chinese.
- [ldraw-nova](https://github.com/anteloc/ldraw-nova) - Agent tooling for building LEGO models, where Jev judges part and model descriptions during search.
- [jevbox](https://github.com/extend-hq/jevbox) - Permission-aware document library: browse document trees and parsed output, search the hierarchy with Jev, and ask source-grounded questions.
- [Jevboard](https://github.com/AsheeHuang/Jevboard) *(unmaintained)* - Proof of concept for ranking Bopomofo input-method candidates with Jev.
- [quietly](https://github.com/joeydash/quietly) *(unmaintained)* - Chrome extension that drafts replies on WhatsApp Web and Gmail and quiets the YouTube feed; the YouTube sorting is a yes/no question per video, on Jev by default.
- [xscout-jev](https://github.com/ethan-ab/xscout-jev) - Watches X for news that matters to you, judged by Jev, and alerts you in Slack.
- [OpenFuse](https://github.com/CopilotKit/openfuse) - CopilotKit's self-hosted personal agent with its own browser, terminal and files; Jev decides whether a reply becomes a clarification panel, a comparison of options or plain prose, and overrides the agent only when confident. Alpha.
- [Varina](https://github.com/deillusion/Varina) - Multi-seat exploration engine for game mechanics and rule systems that diverges, fact-checks and repeats; Jev decides whether an answer deserves deeper exploration and whether a new idea is already on the board. Business Source License, in Chinese.
- [JevGuide](https://github.com/Nisaka520/JevGuide) - Android accessibility app from the JevIntent author that reads a WeChat chat, has Jev judge it and score how the relationship is going, and has a chat model draft three replies. Sends no messages and modifies nothing. In Chinese.
- [MultiTool Office Next](https://github.com/d8349565/MultiTool-Office-Next) - Windows file manager and office workbench with local search, OCR, translation and to-dos; Jev helps pick extracted contract fields, with amounts and long numbers filtered out first. Optional, in Chinese.
- [Bops](https://github.com/OrgoAI/bops) - A team of AI bots that run business operations on their own computers, each with email and a phone number; Jev handles the small yes/no calls, such as whether a request is risky and which bot should take it. Functional Source License.
- [Tomarigi](https://github.com/mohhh-ok/tomarigi-desktop) - macOS app that shows each Claude Code or Codex session as a bird in an always-on-top window; with a TypeSafe key, Jev flags messages you send that are abusive toward the agent. In Japanese.
- [Jev Showcase](https://github.com/cobusgreyling/Jev) - Offline-first FastAPI lab for learning Jev: operator cards, a cost lab, a primitives playground and pattern pages, with an optional live judge against TypeSafe.
- [Hermes Agent Archive](https://github.com/BkashJEE/hermes-agent-archive) - Static, source-attributed archive of Hermes Agent workflows and skills whose harvest job uses Jev to route new entries to shelves and rank them by usefulness, labelled as automated judgements.
- [Feed Gardener](https://github.com/GradibelPitt/feed-gardener) - Combines results from public sources into one feed with explicit topic and source controls, plus optional Jev title-relevance scores with a minimum score and confidence before an item appears.
- [Boson-Video](https://github.com/linboxin/Boson-Video) *(unmaintained)* - Summarises a video with every line tied to the second it came from; Jev checks each summary sentence against what was said, with numbers compared in code.
- [Citation Verifier](https://github.com/MarissaFamularo/citation-verifier) - Checks whether each cited paper supports the sentence citing it: Claude finds the quote, Jev judges support with a probability you can read as a reliability mark. Hosted version available.
- [LiquidType](https://github.com/LuliYanng/LiquidType) - Liquid Glass style voice typing for macOS 26 with an optional Jev fast path that types clean short sentences immediately instead of waiting for LLM cleanup.
- [patrol-jev](https://github.com/patrol-jev/patrol-jev) - Turns patrol photos into Korean patrol-log entries: an LLM reads each photo, Jev sorts it into one of four categories and checks whether consecutive shots show the same spot, and code writes the text and a .hwpx file. Korean.
- [CallSitter](https://github.com/szerintedmi/callsitter) - Answers your phone with a voice agent while Jev classifies the growing transcript as scam, sales or a genuine caller, and a fixed call flow decides whether to stall, decline or take a message. Needs Telnyx and OpenAI realtime accounts.
- [netizen](https://github.com/Seheta/netizen) - Simulates how Indonesian netizen personas would react to a post before it goes out, with Jev judging who stops scrolling, what they do and their stance, checked against real comments from past cases. Indonesian.
- [Jev Subtitle Translator](https://github.com/GeekLinkDev/jev-subtitle-translator) - Translates SRT subtitles with an LLM of your choice through OpenRouter, keeping every cue and timestamp, then has Jev check each source and translation pair and flag lines for human review; it can also check an existing translation on its own.
- [Practical Data](https://github.com/philrenaud/practical-data) - Chrome extension that shades the comparable columns of any web table, with a decision model choosing which columns to shade and which end is better while code does the parsing and colour. Free through the author's proxy, or with your own TypeSafe or Cloudflare key.
- [Forma](https://github.com/GPTchatly/Forma) - Local-first website builder in which Jev picks the design settings, component variants, fields and section order for a page you describe, which you then edit and export as standalone HTML.
- [Good Papers](https://github.com/LzyFischer/good-papers) - Paper-rating site where readers vote on ML papers and Jev answers typed questions for a panel of twenty reviewer personas, so each paper has a score before anyone votes.
- [OS1](https://github.com/nickvasilescu/os1-her) - Voice-first personal assistant inspired by the film Her, in which Jev decides when a card appears on screen, how urgent an incoming item is and how to rank the inbox, while an LLM talks and a Hermes agent runs longer tasks. Built on LiveKit, Fish Audio and Composio.
- [Kill My Idea](https://github.com/monteduro/killmyidea) - Describe a startup idea and one Jev request scores it on eight questions; code turns the weighted average into kill it, fix it or ship it. No generative LLM.
- [Sponsor Skip](https://github.com/trungdq88/youtube-sponsor-detection) *(unmaintained)* - Chrome extension and small web app that skip sponsor reads on YouTube. Jev only names a transcript line or answers yes or no about what it heard, and code owns every timestamp. Two of its modes also need a Deepgram key.
- [FocusOn](https://github.com/What-a-move/FocusOn) - Study-focus app for macOS with a Chrome extension: a local classifier decides whether the screen is study, and Jev matches the page's title and text against your to-do so the app can tell you when you drift. Runs against its own Spring Boot and FastAPI servers. Korean.
- [jev-seo](https://github.com/AgriciDaniel/jev-seo) - Crawls a site from its homepage URL, checks it against a fixed set of SEO rules and asks Jev typed questions about each page, then ranks the fixes into PDF, spreadsheet and Markdown reports.
- [classify](https://github.com/chaeyn/classify) - Self-hosted group chat for a team of AI bots in which Jev decides which bots should answer each post, falling back to the team's leader bot and then to fixed rules when there is no key or Jev is unsure.
- [Jev Web Analyzer](https://github.com/replynodes/jev-web-analyzer) - Next.js app that fetches a SaaS homepage and asks Jev a set of founder-style questions about it through the Vercel AI Gateway, showing the answers with their probabilities.

## Evaluation & Benchmarks

- [PZ_Optimization](https://github.com/xD3I/PZ_Optimization) - Performance work on a game, notable here for the harness: the arithmetic and the noise floors are computed in code, and Jev is asked only for the verdict on what the numbers mean. No licence file.
- [jevcal](https://github.com/abhixhek/jevcal) *(unmaintained)* - Picks the confidence threshold that meets your accuracy target on your own data, and fails CI when a model update breaks it.
- [Janus](https://github.com/FirasSX914/Janus) *(unmaintained)* - Measures Jev's calibration and confidence-based routing on Banking77 and Web of Science.
- [jev-benchmarks](https://github.com/AbdelStark/jev-benchmarks) *(unmaintained)* - Probability-aware evaluation: calibration, and how much work can be automated at a fixed error budget.
- [inference-benchmarks](https://github.com/iammrduncan/inference-benchmarks) *(unmaintained)* - Compares LLM structured output with Jev on latency, cost, and judgment quality.
- [Jev Capability Atlas](https://github.com/Zaious/jev-capability-atlas) *(unmaintained)* - A bilingual map of where Jev holds up and where it breaks, built from recorded API calls rather than a leaderboard. Its LICENSE is not a recognised open-source license.
- [jev-align](https://github.com/sutro-sh/jev-align) - CLI from Sutro that finds the examples a Jev function is least sure about, asks you to label them, and uses GEPA to improve the question.
- [JevBench](https://github.com/fstandhartinger/jevbench) *(unmaintained)* - Benchmark for typed decision models across several suites, with confidence cascades and committees reported separately.
- [jev-rag-benchmark](https://github.com/erendikmenn/jev-rag-benchmark) - Reproducible experiments on whether reranking with Jev improves a small RAG system, on a locked Turkish dataset, with quality, latency and cost reported together.
- [Jev vs. ML](https://github.com/QuicqDev/Jev-vs-ML) *(unmaintained)* - Compares a typed decision model with classical classification pipelines across eight datasets, with a published protocol and an interactive report.
- [jevals](https://github.com/openlayer-ai/jevals) - Agent evals and guardrails as typed questions instead of an LLM judge, packing every eval for a trace into one request. From Openlayer, with a mock backend so the whole library runs without a key.
- [jev-calibrate](https://github.com/smkrv/jev-calibrate) - Checks a Jev question against your own labelled examples and grades it: act on it, only sort by it, or rewrite it. Refuses to grade a question whose classes have too few examples, however good the numbers look.
- [jev-as-a-judge](https://github.com/danielgshea/jev-as-a-judge) *(unmaintained)* - Uses Jev through `langchain-typesafe` as the judge in an eval suite, asking typed quality questions instead of asking a larger model to grade. No licence file.
- [Eval Genius](https://github.com/alexgreensh/eval-genius) - Skill that tells a coding agent when a question needs an eval rather than a vibe, with an opt-in lane that routes the closed-label residue to a decision model and scripts for the cost and confidence arithmetic.
- [jeval](https://github.com/rlaope/jeval) - Measures how well a classifier's confidence matches reality and turns the cost of a mistake into the threshold where a human should take over.
- [Typed Evals](https://github.com/TrustifAI/typed_evals) - Python toolkit that puts evaluation of LLM, RAG and agent output as typed questions, with optional calibration against human labels.
- [judge-audit](https://github.com/kunko-ai-labs/judge-audit) - Pre-registered calibration audits of AI judges, comparing Jev's native probabilities with LLMs' verbalised confidence and vote shares, caveats stated beside every result.
- [JevBench (metamorphic)](https://github.com/JevBench/jevbench) *(unmaintained)* - Tests whether a decision model's probabilities fit together, using 50 laws of probability and choice and no gold labels. Unrelated to the JevBench above.
- [Decision Index](https://github.com/apolinario/decision-index) *(unmaintained)* - Reproduction kit for a public leaderboard of typed decision engines: runs the public text suite against any `/v1/systemone` endpoint, locally or as one Hugging Face Job. Not affiliated with TypeSafe.
- [jev playground](https://github.com/deepdave98/jev-playground) - Weekly go-to-market workflows built on Jev, such as lead triage and deal risk, each tested against Claude with its harness published. No licence file.
- [ProbabilityBench](https://github.com/ishida-lab/ProbabilityBench) *(unmaintained)* - Synthetic text worlds with exact ground-truth probabilities, for scoring how well decision models such as Jev are calibrated, through OpenRouter. With a paper.
- [what-the-jev](https://github.com/keta1930/what-the-jev) *(unmaintained)* - Reproducible experiments and reports on what Jev can and cannot do, run through OpenRouter: knowledge benchmarks, bias, skill routing and price prediction.
- [workshop-jev (beerandcodeteam)](https://github.com/beerandcodeteam/workshop-jev) - Laravel workshop app with a live chat whose messages are moderated by an LLM agent, Jev, a local Laya model or OpenAI Moderation, compared side by side. Portuguese.
- [jev-phishing-bench](https://github.com/anisselbd/jev-phishing-bench) - Reproducible benchmark that runs Jev and Claude Haiku 4.5 over the same 2,000 phishing emails and compares accuracy, calibration, stability across repeated passes, latency and cost, with every step scripted.
- [jev-docs-benchmarks](https://github.com/akitaonrails/jev-docs-benchmarks) *(unmaintained)* - Research notes and a benchmark comparing hosted Jev with other hosted and local decision models on following supplied rules, probability behaviour and operating cost, with frozen inputs and raw response archives. No licence.
- [jev-healthcare-lab](https://github.com/JuneYaooo/jev-healthcare-lab) *(unmaintained)* - Compares Jev with DeepSeek on healthcare judgement tasks, from triage urgency to contraindications and trial referral, with the task sets, scoring and raw results published. Exam cases, not clinical validation. Chinese and English.
- [JevalKit](https://github.com/Valen-Team/JevalKit) - Evaluation toolkit that runs Jev-like decision models, open and hosted, on eight decision benchmarks through one interface, with prepared datasets and a Hugging Face leaderboard.
- [Model vs Market](https://github.com/yorkeccak/model-vs-market) - Has Jev, Cloudflare Clef and OpenAI's decision API each price Polymarket and Kalshi questions from recent news without seeing the odds, and compares their answers with live market prices.
- [S1MB](https://github.com/hotchpotch/S1MB) - Benchmark that runs Jev and open Jev-like decision models over 100+ English, Japanese and vision tasks through one evaluator, with a public leaderboard by question type.
- [OpenStreetDrive](https://github.com/BrendanH18/OpenStreetDrive) - 3D driving simulator on OpenStreetMap maps where rules, Jev and other decision models, LLMs or your own agent take the wheel, compared on the same routes.
- [When Jev Helps and Hurts](https://github.com/0xCavaliers/Jev_Workflow) - Code for a paper on handing an LLM agent workflow's high-level decisions to Jev, with configs for ALFWorld, OfficeQA and spreadsheet tasks.
- [jev-eval-agent](https://github.com/vinilana/jev-eval-agent) *(unmaintained)* - A personal-assistant agent with 100 mocked tools, built to compare how many steps a task takes when the LLM picks the tool and when Jev picks it. English and Portuguese.

## Open Models & Reproductions

- [ippon](https://github.com/sqwishai/ippon) - Runs open decision models on a Mac's GPU for text, images, audio and video, serving `/v1/systemone` so the official SDK can point at it.
- [MedJev](https://github.com/JunMa11/MedJev) - Small model for extracting clinical variables from free-text notes on one local GPU, with a comparison against hosted Jev.
- [WaterSheep](https://github.com/SamratDuttaOfficial/WaterSheep) - An open-weight model that answers Choice, Score and Noul questions, plus multi-label ones, with a probability for every option. Serves a local `POST /v1/systemone` endpoint; its README says TypeSafe's Python SDK works against it by changing the base URL. Also runs in the browser through ONNX.
- [AgentJev](https://github.com/malevrigns/agent-jev) - A 0.6B decision model on a Qwen3 backbone with weights on Hugging Face: state in, a distribution over your options out, nothing decoded.
- [OpenJev-Vision](https://github.com/IamBusy/OpenJev-Vision) *(unmaintained)* - Encodes an image once and answers several typed questions from the shared distribution. Ships synthetic scenes, trained readouts, a dataset and reproducible evaluations.
- [NotJev](https://github.com/9pings/notjev) *(unmaintained)* - Serves the Jev request shape from any OpenAI-compatible endpoint by presenting options as single letters and reading the letter mass out of `logprobs`.
- [FastJev](https://github.com/chengyongru/fastjev) *(unmaintained)* - An independently maintained SemIf fork packaged SDK-first, for deploying an open decision model on your own infrastructure.
- [JevForge](https://github.com/zwliJay/jev-forge) *(unmaintained)* - End-to-end toolkit for the other direction: synthesise decision data, train a calibrated candidate scorer on it, evaluate it, and serve it behind a Jev-compatible endpoint.
- [jevify](https://github.com/fidecastro/jevify) - Makes a model you already serve answer typed questions in one pass the way Jev does, and measures how well it manages it.
- [decider](https://github.com/Mapika/decider) *(unmaintained)* - A family of System One-style models that never generate text: one forward pass over a state and typed questions returns a probability distribution per question. Ships ten text games and a Super Mario Bros agent where each move is one typed decision over the legal actions.
- [reflex](https://github.com/kshetrajna12/reflex) *(unmaintained)* - A small open decision model for your own GPU: fixed answer options in, per-option percentages out, with no free text so it cannot answer off the list.
- [Jev Visual](https://github.com/hr98w/jev-visual) *(unmaintained)* - Multiple typed questions about one image in a single pass, on Qwen3.5-0.8B with MLX on Apple Silicon. States plainly that it explores the pattern and does not claim to reproduce Jev's architecture or training. Chinese and English.
- [Laya](https://github.com/NandhaKishorM/laya) - Non-autoregressive decision engine over 100+ languages: three checkpoints and a router that detects the script and dispatches per request. Its benchmarks end with a limits section naming the datasets it does not generalise to and the headline figure that came from a training split.
- [JEV-CPU](https://github.com/leesk212/JEV-CPU) *(unmaintained)* - A CPU port of SemIf that swaps only the model loader and reuses the scoring code unchanged, so you can read a decision out of a small model's option logits on a laptop with no GPU.
- [Dev-0.4B](https://github.com/mpnikhil/dev-0.4b) *(unmaintained)* - A 399M bidirectional encoder with one universal choice head, answering Choice, Noul and Score in a single forward pass. Every README figure reconciles to an evaluation JSON shipped in the repository.
- [Dohnuts](https://github.com/PsiACE/dohnuts) *(unmaintained)* - Small multimodal models for direct decisions on text, documents and images. Its model card publishes the benchmark it loses and states that its confidence field is not a measured probability of correctness. Weights are CC BY-NC-SA.
- [Open Spark Jev](https://github.com/abhishek085/open-spark-jev) *(unmaintained)* - A local decision model for NVIDIA DGX Spark, labelled from policy engines and solvers rather than an LLM judge. Its evaluation protocol records the time its own corpus leaked most of the test set into training.
- [SemIf](https://github.com/TheoLeeCJ/SemIf-OpenJev) *(unmaintained)* - Jev-style decisions from a frozen 4B model on a single RTX 3090, with a browser demo. Formerly OpenJev.
- [Jevlike](https://github.com/vinnylarouge/jevlike) *(unmaintained)* - Train a small model that scores a changing list of text options in one pass.
- [NanoJev](https://github.com/TianyuCodings/NanoJev) - 0.6B parallel decision model with an end-to-end training pipeline.
- [openjev-sglang](https://github.com/ekzhang/openjev-sglang) *(archived)* - Jev-compatible API server running an open model on SGLang.
- [jevmlx](https://github.com/bnsd55/jevmlx) *(unmaintained)* - Jev-style typed decisions from local MLX models on Apple Silicon.
- [kev](https://github.com/jaredpalmer/kev) - Jev-style decision models from 0.5B to 8B, built as LoRA adapters on Qwen and served behind a Jev-compatible `/v1/systemone` API.
- [LocalJev](https://github.com/githubnext/localjev) *(unmaintained)* - Local Jev-compatible `/v1/systemone` server for Bun that asks DiffusionGemma for probabilities, from GitHub Next.
- [Bespoke Nimble](https://github.com/bespokelabsai/nimble) - Open data, training recipe, and a 9B model for Jev-style choice and true/false decisions on Apple Silicon or NVIDIA GPUs.
- [Simple Jev](https://github.com/featherless-ai/simple-jev) - Turns open Hugging Face models into a Jev-style classifier endpoint by reading next-token logits, with a public demo API.
- [OpenJev](https://github.com/razorback16/openjev) - Jev-compatible decision server on DiffusionGemma 26B-A4B through vLLM, including questions about images. TypeSafe's SDKs work against it unchanged.
- [jeff](https://github.com/logan-markewich/jeff) *(unmaintained)* - Self-hosted implementation of Jev's System One API on the 400M-parameter GLiFormer model. The official SDK works after changing the base URL.
- [Von](https://github.com/wfzyx/von) *(archived)* - Non-autoregressive System One model with Python and TypeScript clients, published on Hugging Face under Apache 2.0. The author reports sub-25ms inference.
- [AnyJev](https://github.com/nokia-applied-research/AnyJev) *(unmaintained)* - Turns any open-weights LLM into a typed decider by averaging the option logits over permutations and subtracting a label-free prior, so the answer barely moves when you reorder the options.
- [JevBERT](https://github.com/hawkymisc/typed-decision-bert) *(unmaintained)* - A local server that speaks Jev's `/v1/systemone` shape from a BERT encoder, with a numbered account of every request it refuses that Jev might accept.
- [DeepOpen](https://github.com/deepopen-com/deepopen) - A router and presets over Convai's Laya checkpoints, packaged as its own engine.
- [OpenJevPro](https://github.com/zhangcy122/OpenJev) *(unmaintained)* - Asks an Ollama or OpenAI-compatible model to write a likelihood score per candidate, then softmaxes them with a fixed temperature. PolyForm Noncommercial, not an open-source licence.
- [solar-mini4-jev](https://github.com/hunkim/solar-mini4-jev) *(unmaintained)* - Puts Upstage's Solar Mini4 behind Jev's `/v1/systemone` shape, bring your own Upstage key. Its benchmark grades against a third-party judge rather than a peer model's answers, and every published figure recomputes from the artifacts committed with it.
- [openJev-verdict-2.0](https://github.com/Heman10x-NGU/openJev-verdict-2.0) - A 151M non-autoregressive decision model on ModernBERT with calibrated uncertainty and an in-browser WebGPU playground. Its LICENSE is not recognised as the Apache 2.0 its badge claims.
- [OpenDecision](https://github.com/deepanwadhwa/OpenDecision) *(unmaintained)* - Open-source semantic decision engine: state, a question in natural language, and answer criteria in; a structured decision out.
- [Open Alternative to Jev](https://github.com/ikermoel/open-alternative-jev) *(unmaintained)* - Typed, calibrated decisions from any open-weights model in one forward pass, as the Python package `open-alternative-jev`.
- [choosekit](https://github.com/NotXf1le/choosekit) - Scores a finite set of choices against a model you already run and returns a typed decision with a probability distribution, from text or images. Backends for llama.cpp, Ollama and OpenRouter, and a `choosekit-mcp` package exposing the same choice as one read-only MCP tool.
- [Jev Local](https://github.com/Argos1111/jev_local) *(unmaintained)* - A local `/v1/systemone` server with two backends: an LFM model zero-shot, and a fine-tuned ModernBERT-Ja cross-encoder. Japanese documentation.
- [LLM2Jev](https://github.com/Yinsongxu/LLM2Jev) *(unmaintained)* - Adapts a local language model into a Jev-style decision engine, answering runtime-defined Choice, Score and Noul questions through SGLang.
- [Laya for Node](https://github.com/receptron/laya) *(unmaintained)* - Runs Laya, an open Jev-compatible System One model, from Node.js and TypeScript through ONNX Runtime.
- [OpenJev (SiliconLabAI)](https://github.com/SiliconLabAI/OpenJev) *(unmaintained)* - Approximates the System One contract on top of any logprob-capable model: a fixed answer space, each option scored independently, all questions in parallel.
- [Open Jev (intikhab49)](https://github.com/intikhab49/open-jev-typed-decision-engine) *(unmaintained)* - A 150M encoder trained to answer typed questions in one pass, with the training notebook written to run on a free GPU.
- [OpenSourceJev](https://github.com/sabeel111/OpenSourceJev) *(unmaintained)* - Research experiment in local System One decisions through llama.cpp logits projection on consumer hardware.
- [OpenThai-SystemOne](https://github.com/iapp-technology/openthai-systemone) *(unmaintained)* - Thai and English decision model with a slot-softmax head whose request and response shape mirrors the official API, so existing SDK code can point at it.
- [PlayJev](https://github.com/OmniJev/PlayJev) *(unmaintained)* - Multimodal decision model that plays browser games from raw pixels, with weights and a hosted demo.
- [djev-run](https://github.com/taeold/djev-run) *(unmaintained)* - Serves DiffusionGemma-Jev behind a compatible API on Cloud Run, with a small game demo on top.
- [Rizzo Flow](https://github.com/Rizzo-AI-Academy/rizzo-flow) *(unmaintained)* - Local typed decisions from Spark-X2.5-4B over llama.cpp, serving both its own schema and Jev's `/v1/systemone`. Its `/v1/models` alias says in its description that it is not answered by Jev, and every published result names its dataset by hash.
- [Contrastive Language Models](https://github.com/Contrastive-LM/CLM) - CLM-8B, a contrastively trained System One model served behind a TypeSafe-compatible API, with data, weights and a fine-tuning tutorial.
- [JevK5](https://github.com/allebee/jevk5) *(unmaintained)* - Open-weight decision model that serves the `/v1/systemone` request shape from your own GPU, with weights on Hugging Face.
- [Valen](https://github.com/Valen-Team/Valen) - Multimodal System One model, text and images and video in and decision probabilities out, with training and evaluation code and weights on Hugging Face.
- [laya-server](https://github.com/1Panel-dev/laya-server) *(unmaintained)* - Self-hosted API and web interface for Laya's checkpoints, speaking `/v1/systemone` behind its own API keys.
- [sys1](https://github.com/alvarobartt/sys1) - System One compatible API in Rust for open decision models such as Laya.
- [Glance](https://github.com/yoheinakajima/glance) *(unmaintained)* - Asks a frozen open vision-language model typed questions about an image and reads the answer out of one forward pass, with a calibration harness around the readout.
- [SNAP](https://github.com/emnlmn/snap) *(unmaintained)* - Local, deterministic typed decisions from one forward pass of an open model, serving the Jev request shape.
- [Laya MPS](https://github.com/afshinm/laya-mps) *(unmaintained)* - Runs Laya's typed-decision checkpoints on Apple Silicon through Metal Performance Shaders, with a lower-memory mode.
- [OmniJev](https://github.com/tinnel123666888/OmniJev) *(unmaintained)* - Omni-modal decision model from Beijing Zhongguancun Academy and CASIA: typed questions about images, video, screens and robot scenes, with weights on Hugging Face.
- [JevEmbed](https://github.com/HITsz-TMG/JevEmbed) - Choice, score and noul decisions read out of an embedding model of your choosing, with a Python API, a CLI and an optional HTTP server.
- [arbiter](https://github.com/0xBakeer/arbiter) *(unmaintained)* - Serves typed-decision models, Laya or your own, behind a Jev-compatible API on an NVIDIA GPU or a Mac.
- [ollaya](https://github.com/ollaya-dev/ollaya) - Pulls and serves open decision models locally the way Ollama serves language models.
- [Lev](https://github.com/jlt-commons/lev) - System One decision engine in Clojure on Jolt, answering typed questions over a state with calibrated probabilities.
- [Reflex](https://github.com/lateos-ai/reflex) - GGUF-native Rust and CUDA engine built for cold-start latency, with a `system1` command that scores your candidates from a local model.
- [Nemotron Diffusion Decision Lab](https://github.com/pst2154/Nemotron_Jev) *(unmaintained)* - Browser lab for asking typed questions of a dense diffusion model and inspecting the distributions, with a disclaimer that it is neither Jev nor a TypeSafe service.
- [jevper](https://github.com/zhulinchng/jevper) *(unmaintained)* - Independent implementation of the documented System One wire format over an OpenAI-compatible chat model.
- [jev-rs](https://github.com/yijunyu/jev-rs) *(unmaintained)* - Rust engine that answers the three primitives from any language model in one prefill, reading probabilities rather than generating.
- [vllm-jev](https://github.com/mode-io/vllm-jev) - Serves decision models natively on vLLM, answering candidate probabilities over the System One endpoint.
- [this-that-model](https://github.com/FLock-io/this-that-model) *(unmaintained)* - A 1.9B typed-decision model with an arXiv paper behind it: one forward pass, no decoding loop, and a `/v1/systemone` endpoint.
- [tinyjev](https://github.com/ankit-aglawe/tinyjev) *(unmaintained)* - A small decision model for a laptop that answers the three primitives and is built around knowing when to ask a person.
- [Kev](https://github.com/arjun988/Kev) *(unmaintained)* - Open System One engine for typed choice, score and noul answers with calibration.
- [jevos](https://github.com/feder-cr/jev) *(unmaintained)* - Serves `/v1/systemone` and `/v1/models` for yes/no questions only — other types are refused — from a GGUF model through llama.cpp on CPU, offline once the file is downloaded.
- [lev](https://github.com/Abhinavexists/lev) *(unmaintained)* - A LoRA adapter on Qwen3.5-4B that answers typed questions from logits it has already computed, served over `/v1/systemone` so existing clients work against it, with the harness that measures it.
- [Mica](https://github.com/akivet/Mica) - HTTP server for Mica, a 4B open decision model (Apache-2.0, now v0.5 Preview) run as GGUF through llama.cpp: yes/no, a choice among 2 to 255 options, or a score, in TypeSafe's `/v1/systemone` shape. The Docker image needs a CUDA GPU.
- [Open Medical Jev](https://github.com/FeiLiuEM/open-medical-jev) *(unmaintained)* - Two frozen off-the-shelf models answer a yes/no judgment per option, and their agreement becomes a confidence, an auto-release gate and a guaranteed candidate set. Nothing is trained. Its figures are measured against Jev 1.13.0 on national medical exams and are author-reported. Chinese and English.
- [imajev](https://github.com/mohit67890/imajev) *(unmaintained)* - Small open models at 2B, 4B and 9B that read the photos, records and text a business already has and answer in the options you set, with a probability on each and an explicit "can't tell" that sends the rest to a person.
- [jeff (Firelex)](https://github.com/firelex/jeff) - Qwen3.5 and Gemma 4 fine-tunes for zero-shot classification that take Jev's request shape. The author reports about 22 ms per decision on an RTX PRO 6000 and 28 ms on an M4 Max under MLX.
- [OneJev](https://github.com/OmniJev/OneJev) - Multimodal decision model answering typed questions about screenshots, photos, video and text in one forward pass. English, Chinese and Japanese.
- [open-jev-fast](https://github.com/lyuyiqi/open-jev-fast) *(unmaintained)* - Faster inference backend for Open-Jev-27B: fused CUDA kernels, a prefix tree and CUDA graphs. Needs an Open-Jev install and its weights.
- [RSI-Jev](https://github.com/Shanghua-Gao/RSI-Jev) - Typed-decision checkpoints produced by a self-improving loop of agents that register predictions before spending GPU time, published with the code that produced them.
- [privatemode-decisions](https://github.com/edgelesssys/privatemode-decisions) - Gets a choice and a probability per option out of any OpenAI-compatible model in one forward pass, for Edgeless Systems' confidential-computing API or any endpoint you set.
- [Jeeves](https://github.com/PostHog/jeeves) - A Jev-style classifier that reasons before it decides: Qwen3.5-9B with a LoRA and a pointer head, trained with SFT and CISPO, plus a diffusion drafter. From PostHog.
- [Lichen](https://github.com/Mushroom-Systems/lichen-v1) *(unmaintained)* - Drop-in replacement serving `/v1/systemone` from open weights on your own hardware, returning the same choice, noul and score shapes.
- [JevAny](https://github.com/SimpleJev/JevAny) - Infrastructure for training, evaluating and deploying decision models across language and multimodal backbones, with calibrated LoRA checkpoints on a 27B backbone. English and Chinese.
- [opendecider](https://github.com/manjunathshiva/opendecider) - Calibrated decision models from 400M to 80B on CPU or NVIDIA, with weights on Hugging Face and a Colab notebook.
- [StartLux-Decision](https://github.com/StartLuxLabs/StartLux-Decision) - Typed decision models from 0.8B to 27B, each answer carrying a probability per option, with a chess duel demo.
- [laya-rust](https://github.com/aovestdipaperino/laya-rust) - Pure-Rust inference for Laya on candle: ModernBERT-large with its RL decision head, no Python at serving time.
- [dohnuts.cpp](https://github.com/DreamBlooms/dohnuts.cpp) - Native C++ inference for Dohnuts on the released Qwen3.5-0.8B base, so the same decisions run on a CPU.
- [usejev](https://github.com/ali-master/usejev) *(unmaintained)* - Runs Laya under Bun with native ONNX inference behind a TypeSafe-compatible API, so the official SDK reaches it with a `baseURL`. Ships an English and Persian playground.
- [Open-Jev](https://github.com/Zefan-Cai/Open-Jev) *(unmaintained)* - Open typed-decision models that return probabilities over candidates directly, without generating or parsing an answer, with a project site and reports.
- [Bekko System One](https://github.com/hotchpotch/bekko-system-one) *(unmaintained)* - Small decision models from 17M to 400M for yes/no, choice, score and reranking, with a training toolkit, Python inference and a browser app.
- [cygnet-recipe](https://github.com/blockbrain-ai/cygnet-recipe) *(unmaintained)* - Typed decisions from a frozen Gemma-4-12B-it by reading one option-letter token over stock vLLM, packaged for JevBench.
- [gutsy](https://github.com/kouhxp/gutsy) *(unmaintained)* - Local decision model behind the Jev request shape: no generation, no network calls, no per-call cost.
- [Qev](https://github.com/QiqianFu/Qev) *(unmaintained)* - Qwen fine-tuned into decision models at 2B, 4B and 9B, with the training data and evaluation code. English and Chinese.
- [Jev-Style](https://github.com/lawrence3699/jev-style) - Small Qwen3.5 decision models at 0.5 and 1.3 GB in 4-bit, with a systemone-compatible local server, agent skills and a Claude Code guard.
- [Vev](https://github.com/Xiaooolong/vev) - Jev-style decision models that also take images, with open weights on Qwen3.5 for your own GPU.
- [jiwo](https://github.com/jiwidi/jiwo) *(unmaintained)* - Small open decision models fine-tuned from Qwen3.5 (0.8B and 4B, Apache-2.0) with a server that speaks Jev's `POST /v1/systemone` format: one forward pass, a probability per option.
- [Bud Decision Studio](https://github.com/BudEcosystem/Bud-Decision-Studio) *(unmaintained)* - Desktop app and local server for open Jev-style decision models on macOS, Windows and Linux: pick a model, ask typed questions, read every answer as a chart, or call it over a `/v1/systemone`-compatible API. No licence file yet.
- [OpenJev](https://github.com/alanhuangyoo/OpenJev) *(unmaintained)* - Open decision models (1.7B to 8B) trained by distillation for general decisions and browser-agent steps, served behind the `POST /v1/systemone` shape, with training code and results. Apache-2.0.
- [Drex decision models](https://github.com/nace-ai/drex-decision-models) - Nace.AI's open decision models, Drex v1.5 on a 9B Qwen-based backbone and Drex DLM on NVIDIA's Efficient-DLM-8B diffusion backbone, each answering `POST /v1/systemone` from a Python server or forks of llama.cpp and Ollama. Formerly `drex-dlm`; Drex DLM weights under CC-BY-NC-4.0.
- [Ollajev](https://github.com/nvkudva/ollajev) - Pulls System One decision models from Hugging Face and serves them, Ollama style, behind TypeSafe's routes and shapes, so the stock SDK works by changing `TYPESAFE_BASE_URL`.
- [ruling](https://github.com/bradAGI/ruling) *(unmaintained)* - Turns any open chat model into a local decision engine: a state and typed questions in, a probability for every option out, no text generated. Not affiliated with TypeSafe.
- [Quyet](https://github.com/ncchinh/quyet) - A family of open decision models that pick one option per question with calibrated probabilities and answer in TypeSafe's `/v1/systemone` shape. Apache-2.0.
- [OpenJevSwift](https://github.com/Algorythm-Canada/OpenJevSwift) - Native Swift implementation of the OpenJev typed-decision server: yes/no, choice and score answers on Apple platforms, with a triage demo app.
- [Carve-Jev](https://github.com/FuturixAI-and-Quantum-Works/carve-jev) *(unmaintained)* - Open Jev-like model family that reads one-token decisions from Qwen3.8 under vLLM and serves a TypeSafe-shaped API, with one-command setup.
- [laya-rs](https://github.com/redwolf2019/laya-rs) *(unmaintained)* - Pure-Rust runtime and HTTP server for Laya on ONNX Runtime, CPU-first, defaulting to the multilingual model, with portable builds for Linux, Windows and macOS. Chinese and English docs.
- [VideoJev](https://github.com/MCG-NJU/VideoJev) *(unmaintained)* - Open 4B and 35B-A3B System One models for video, which answer temporal-grounding and multiple-choice questions by scoring candidates instead of generating text. With training code and a paper; needs an NVIDIA GPU.
- [Jeva](https://github.com/LiQiiiii/Jeva) *(unmaintained)* - Open 4B System One model with Jev's Choice, Noul and Score question types, plus evaluation and fine-tuning code and a paper. Needs an NVIDIA GPU.
- [DuplexJev](https://github.com/adventists-ai/duplexjev) - Open 4B and 32B speech decision models that answer typed questions about raw audio (end of turn, intent, emotion) in one pass, served with vLLM, with Pipecat and LiveKit plugins.
- [train-jev](https://github.com/shibing624/train-jev) *(unmaintained)* - Training and serving code for Jev-style models on Qwen: LoRA and a decision head distilled from Jev 1.13's output distributions, served on a `/v1/systemone`-compatible endpoint. Needs a GPU.
- [verdict](https://github.com/sgyaqing/verdict) - Rust serving engine for open System One models (decider-2b, Von, Laya) behind a Jev-compatible `/v1/systemone` API, on GPU or CPU. The author reports large throughput gains over the models' own servers.
- [decision-cascade](https://github.com/slavabars/decision-cascade) - Local decision engine with trainable Noul, Choice and Score heads over a text encoder, ECE and Brier calibration, a cheap-to-strong cascade and a `POST /v1/systemone` server. Documentation in Russian.
- [Chinese-Jev](https://github.com/gulucaptain/Chinese-Jev) *(unmaintained)* - Tools to train, calibrate and evaluate Chinese decision models on a Laya base, with released datasets, a held-out benchmark and open medical-domain weights.
- [Decis](https://github.com/chaitin/Decis) *(unmaintained)* - Self-hosted server that answers Jev's `/v1/systemone` route from open weights (Laya, kev, jeff), one Docker image per engine, behind its own API key.
- [Foq](https://github.com/yohanargentina-oss/Foq) *(unmaintained)* - Local ternary 8B decision model that answers Choice, Noul and Score questions through its own API and marks low-confidence answers `needs_review`. Loading the weights needs a llama.cpp fork.
- [Cerno](https://github.com/apertixsk/cerno-inference) - Inference code for 4B, 9B and 27B Jev-style decision models with FP8 weights on Hugging Face, taking the `/v1/systemone` request shape through vLLM or llama.cpp. Needs a 24 GB GPU.
- [SelfJev](https://github.com/jwuthri-cloud/SelfJev) - Self-hosted 4B decision model on Qwen3.5 with weights on Hugging Face, a server that answers Jev's request format, a Python SDK and fine-tuning tools; its tests run TypeSafe's own SDK against the server.
- [Groot 1](https://github.com/leofmarciano/groot) *(unmaintained)* - Open typed-decision model on mmBERT encoders with a long-state memory, served behind `POST /v1/systemone`, plus a pure Bend implementation of the forward pass.
- [Super Decider](https://github.com/Singularity-Compute/super-decider) - Open-weights decision model fine-tuned from DiffusionGemma 26B-A4B that writes a short thought only when unsure, with a Docker runtime serving `POST /v1/systemone`. Self-hosting needs a 48 GB GPU; the vendor also sells a hosted API.
- [Jebadiah](https://github.com/getainode/jebadiah) *(unmaintained)* - Open System One decision model on Qwen backbones, publishing the trainer, data builders, evaluations and the record of every run, with weights on Hugging Face and a server that answers Jev's `/v1/systemone` shape.
- [jev-from-scratch](https://github.com/I-You-Dream/jev-from-scratch) *(unmaintained)* - Fine-tunes Qwen3.5-4B with QLoRA to answer Choice, Noul and Score questions from candidate likelihoods, with scripts for data, training, calibration and comparison. Chinese; no licence.
- [basal-rs](https://github.com/itsoltech/basal-rs) - Rust inference engine and server, on CUDA, Metal and Intel Arc, for Remek Kinas's Bielik-based Basal decision models, serving the System One contract at `/v1/systemone` alongside Basal's own endpoint. Polish.
- [Decisio](https://github.com/aminry/decisio) - Self-hosted server that answers typed questions with a probability for every option from one forward pass of a frozen Qwen or Gemma base, and can fit a correction to labelled examples of your own question.
- [CONNECT TYCOON](https://github.com/wonseokjung/connect-tycoon) - Gymnasium company simulator for training a decision model with imitation and then PPO, asking a person when unsure; every decision uses Jev's Choice request and answer shape, so Jev itself can be tested in it too. Korean.
- [krasivo-jev](https://github.com/SergeyBazhmin/krasivo-jev) *(unmaintained)* - Training data and models for a one-pass decision model: 100 Hugging Face datasets converted to one state, question, options and label format, Qwen3.5-2B LoRA models with a pointer head, held-out benchmarks, and a vLLM plugin with a client that returns SDK-shaped answers. No licence yet.
- [AudioJev Inference](https://github.com/SihanLv/AudioJev-Inference) - Python library and HTTP service for AudioJev: give it an audio clip and several typed questions in one request, and get option probabilities, yes/no judgments or ordinal scores back. Needs an NVIDIA GPU with BF16.
- [Fovea](https://github.com/Sivasuthan9/fovea) - Open 4B decision model for images, with an SDK and a local server that answers TypeSafe's System One API, so typed questions can be asked about a picture.
- [EdgeJev](https://github.com/yzfly/edgejev) - Converts open Jev reproductions such as Laya, Kev and PlayJev to ONNX with INT8 quantisation and serves them offline on a CPU behind a local `/v1/systemone` endpoint, with no torch at runtime. Chinese.
- [Flide](https://github.com/OmniJev/Flide) - Inference server for Jev-style decision models that forks the shared state across questions and serves the `/v1/systemone` API, with plugins for several open decision-model families and a check that forked answers match unforked ones.
- [mlx-decision](https://github.com/armbues/mlx-decision) - Runs and fine-tunes open decision models on Apple Silicon with MLX, through a local Studio web app, Python, a CLI, MCP and a Jev-compatible HTTP server.
- [System One from Scratch](https://github.com/VizuaraAI/system-one-from-scratch) - Workshop rebuild of the CLM-8B System One model, including the pre- and mid-training recipes recovered from the released checkpoints, with results and playable demos. Training needs a Modal account.
- [SparkScore](https://github.com/Enntity/sparkscore) - Serves the open d3-ultra 27B decision model on one NVIDIA DGX Spark behind a `/v1/systemone` endpoint that accepts `jev-latest`, so a Jev client needs only a new base URL.
- [Go System One](https://github.com/rcarmo/go-system-one) - Native Go runtime that answers Noul, Choice and Score questions with Gemma 4 12B on NVIDIA GPUs through hand-written PTX kernels, serving `/v1/systemone` and a playground.
- [dspy-wsp](https://github.com/cmpnd-ai/dspy-wsp) - DSPy optimizer in which a frontier model edits the weights of open decision models such as NanoJev, d1 and Clef, scored on a typed-decisions benchmark and served locally over `POST /v1/systemone`.
- [MedJev](https://github.com/zfkarl/MedJev) - Research code for a medical vision-language decision model on Qwen3.5-4B that scores every candidate answer to an image question in one forward pass, with data preparation, training and evaluation scripts and released weights.
- [Jeveration](https://github.com/Carol-lyh/Jeveration) - Research code that extends System One decisions to generation: a frozen vision-language model returns an image, or a segmentation, depth or normal map, as one joint decision in a single forward pass. Inference code and weights only.
- [Visual Jev](https://github.com/guanxuyu-sv/Visual-Jev) - Research code that brings the Jev interface to images: encode an image and shared context once, answer several questions together, and return probabilities over each one's options. Data builders, LoRA training, evaluation and 4B and 8B checkpoints.
- [trida-stack](https://github.com/trillion-labs/trida-stack) - Training and serving stack for Zoro-1, a 4B block-diffusion model trained both to generate text and to answer typed decisions, served behind a Jev-compatible `/v1/systemone` endpoint on SGLang, vLLM or MLX. Weights are gated on Hugging Face.
- [karpo-decision](https://github.com/machinepulse-ai/karpo-decision) - Inference code for decision models on Gemma 4 and Qwen3.5 backbones, from 4B to 31B, text and images, served over a Jev-compatible `POST /v1/systemone` and tested against TypeSafe's Python SDK.
- [GS1](https://github.com/bigai-nlco/GS1) - Open decision models from BIGAI that return Choice, Noul and Score distributions without generating tokens, served on a Jev-compatible `/v1/systemone` endpoint, with a playground for side-by-side runs. Chinese and English.
- [Laya-as-a-Judge](https://github.com/radeksixi/laya-as-judge) - Python SDK, CLI and FastAPI server that put Laya and other open decision checkpoints behind a Jev-compatible `/v1/systemone` route, with judge and gating endpoints and LangGraph and FastMCP middleware. The default install is a keyword stand-in; Laya needs an extra.
- [medical-jev-train](https://github.com/JuneYaooo/medical-jev-train) - Training and evaluation code for medical-jev-4b, a Qwen3.5-4B LoRA that answers medical multiple-choice questions on a local GPU, with leakage removal, external benchmarks, regression checks on other domains and hash-verified releases. Research use. Chinese and English.
- [MetaDecision-31B-Rain](https://github.com/chenyuwang166-oss/MetaDecision-31B-Rain) - Self-hosted service for a decision model built from Gemma 4 31B and a LoRA adapter, serving a Jev-compatible `POST /v1/systemone` for the JevBench harness. Needs an NVIDIA GPU with 80 GB of memory.
- [laya-apple](https://github.com/tc3oliver/laya-apple) - Runs the open Laya decision model on a Mac's GPU and Neural Engine together, using the Neural Engine only where it matches upstream's answers, behind a Jev-style `/v1/systemone` server. Chinese and English.
- [MicroLLM](https://github.com/jmrenouard/MicroLLM) - Local decision engine for Noul, Choice, Score and multi-label questions that runs a cascade of small encoders on CPU, with abstention, behind a Jev-compatible `POST /v1/systemone`, plus a Python client, MCP server and Gradio demo.
- [WePocketModel](https://github.com/Tencent/WePocketModel) - Tencent's 2B and 4B on-device multimodal models whose one backbone covers embeddings, generation and typed decisions, answering System One requests.
- [NInfer](https://github.com/spk-c/ninfer-all-rtx4090) - Native LLM inference engine for the RTX 4090 whose server also speaks `/v1/systemone`.
- [JevAlt](https://github.com/mertkayacs/jevalt) - Three open 4B decision models for English, Turkish and German, with GGUF builds that run on a CPU and a local server that speaks Jev's `/v1/systemone` API.
- [xpu-serve](https://github.com/v1k22/xpu-serve) - Experimental C++ inference engine for Intel CPUs and GPUs that can also serve open decision models behind a `/v1/systemone`-compatible endpoint.
- [sokudan](https://github.com/hiroki-abe-58/sokudan) - A 310M Japanese decision model on ModernBERT that answers Choice, Score and Noul questions in one forward pass, with weights on Hugging Face and a local `/v1/systemone` server.
- [openjev (daseinlabs)](https://github.com/daseinlabs/open-jev) - Scores every option in one padded forward pass of a local Gemma 3 4B on MLX or PyTorch, serves `/v1/systemone`, and fine-tunes decision models on your own data.
- [openvons](https://github.com/genai-craft/openvons) *(unmaintained)* - A decision layer that makes language, vision and speech models answer a closed set of options with probabilities, with a server that speaks the `/v1/systemone` format. Japanese and English.
- [Open Jev (DiffusionGemma)](https://github.com/JoshuaSP/open-jev) *(unmaintained)* - Experimental harness for typed JSON decisions with DiffusionGemma, with no training. Says plainly that it does not reproduce Jev's architecture; the author ran it on an H100.
- [jevbetter](https://github.com/olanotolu/jevbetter) *(unmaintained)* - A one-pass option scorer built from scratch that trains on the same JSONL format as Jevlike.
- [Jev-style decisions on a laptop](https://github.com/rorshopping/jev-on-a-laptop) *(unmaintained)* - Unofficial study of parallel constrained decoding on stock small models on an Apple Silicon laptop: prefill the context once, then answer every typed field in one batched pass.
- [mini-Jev](https://github.com/r-ms/mini-jev) *(unmaintained)* - Preregistered experiment on a frozen Qwen3-4B that compares reading option-letter logits in one pass with generating JSON under a grammar.

## Games & Real-Time Demos

- [Laya vs Jev Arena](https://github.com/PromptEngineer48/laya-vs-jev-arena) *(unmaintained)* - A local open model and the hosted one play a snake race and a fighting game against each other, every move a real decision rather than a script.
- [is-jeven](https://github.com/wobsoriano/is-jeven) *(unmaintained)* - Answers whether a number is even by asking a decision model. The joke is the point, and it is a three-line look at the request shape.
- [Jev experiments](https://github.com/dabit3/jev-experiments) *(unmaintained)* - Latency-focused demos from Nader Dabit, each app in its own directory with its own README. No licence file at the time of writing.
- [Jev Tetris](https://github.com/trungdq88/jev-tetris) *(unmaintained)* - Two models play Tetris on a shared seeded piece sequence under the same clock; a piece that lands before the answer arrives locks where it fell. No licence file.
- [1v1 Jev](https://github.com/emrickgarrett/OneVOneJev) *(unmaintained)* - Three.js quickscope arena where Jev decides movement, aiming, ADS, firing, and jumping at roughly 9 Hz.
- [TypeSafe Mario](https://github.com/fhshaik/typesafe-mario) *(unmaintained)* - Jev picks NES controller inputs for Super Mario Bros. from emulator state, with no screenshots.
- [Jev Plays StarCraft](https://github.com/phyous/tsai-sc) *(unmaintained)* - Jev plays the first StarCraft shareware mission, with its recorded action probabilities.
- [Jev Pong](https://github.com/ably-labs/jev-pong) - Pong where the ball moves one step per model decision, pitting Jev against chat LLMs.
- [JevPilot](https://github.com/standardagents/jevpilot) *(unmaintained)* - Three.js driving simulator with a Jev-powered autopilot.
- [jev-drone](https://github.com/RomanSlack/jev-drone) *(unmaintained)* - Camera-only quadrotor in MuJoCo with Jev making judgment calls at about 2.5 Hz.
- [Jev Chess Lab](https://github.com/denikuchero/jev-chess-lab) *(unmaintained)* - Recorded chess experiments with a candid result: Jev on its own still blunders pieces.
- [jev-plays-pokemon-red](https://github.com/valentynkit/jev-plays-pokemon-red) *(unmaintained)* - Pokemon Red on PyBoy where code owns the route and the arithmetic and Jev only picks at branches, logging a Brier-scored faint prediction against RAM state on every battle turn.
- [Jev Self-Driving Sim](https://github.com/vinilana/live-jev) *(unmaintained)* - A 2D top-down car in the browser that turns its sensors into a JSON state every 200 ms and executes four typed answers. No license file at the time of writing.
- [jevchat](https://github.com/kyle-pena-nlp/jevchat) *(unmaintained)* - Turns a decision model into a chat model by asking which symbol comes next, then sampling from the returned distribution.
- [JEV-Star](https://github.com/sc2musa/Jev_Star) *(unmaintained)* - Real-time StarCraft II macro control in five configurations plus unit micromanagement, with a paper and recorded games.
- [Jev Plays Pokémon Red](https://github.com/christianmat/jev-pokemon) *(unmaintained)* - A decision model plays the game with no scripts and no cheats, through the AI Gateway. You supply your own legally obtained copy.
- [wc3env](https://github.com/offpolicyinc/wc3env) - Gym-style environment for real Warcraft III: deterministic stepping, fog-filtered observations and native commands, for driving decision models against a game.
- [Jevspresso](https://github.com/statelyai/jevspresso) *(unmaintained)* - A simulated espresso bar where Jev makes every barista decision inside an XState machine; break the equipment and watch it cope.
- [clash-jev](https://github.com/bytelabs-oss/clash-jev) *(unmaintained)* - Clash Royale bot with no trained policy: it reads the game from an Android phone's screen over adb, and Jev picks each card and placement. Needs a real device.
- [jevcraft](https://github.com/mrubens/jevcraft) - Mineflayer Minecraft bot in which code lists the options available at each moment and Jev picks one, with a write-up of what went wrong and how the menu was fixed.
- [jev-leftpad](https://github.com/f/jev-leftpad) - Left-pads a string by asking Jev to choose how many spaces are needed, from zero to ten. A joke package, and a short look at a single Choice call through the official SDK.
- [JevPlaysPokemon](https://github.com/anxkhn/JevPlaysPokemon) - Jev picks the moves in Generation 3 Pokémon battles, on Showdown and in a real FireRed ROM, from the battle state the host reads out.
- [Mario + Jev](https://github.com/shantanugoel/mario-jev) *(unmaintained)* - Python prototype that plays NES Super Mario Bros.: Jev answers questions about movement and jumping from RAM observations, and code turns the answers into controller buttons. You supply the ROM.
- [Jev plays Snake](https://github.com/sorrycc/typesafe-snake) *(unmaintained)* - Snake in real time: code generates the legal moves and facts about each one, Jev picks a move per tick, and a late answer means the snake keeps going straight.

## Robotics & Embodied

- [RoboDiag Harness](https://github.com/YueBit/robodiag-harness) - Command-line diagnostics for ROS 2 robots: an evidence-gathering agent whose tool calls are gated by typed decisions before anything touches the robot.
- [EmbodiedJev](https://github.com/FBddcz/embodied-jev) *(unmaintained)* - MuJoCo robot decision workbench in the browser: three simulation tasks, a local small model or a hosted API, and every observe-decide-act step shown.
- [jev-libero](https://github.com/Dimweaker/jev-libero) *(unmaintained)* - Fine-grained robot control on LIBERO tasks with physics previews and configurable task definitions.
- [Jev Reflex Autonomy Lab](https://github.com/khordoo/jev-reflex-autonomy-lab) *(unmaintained)* - Multi-drone simulation where typed reflexes fly the fleet and an optional slower planner may advise but never takes control.
- [RoboJEV](https://github.com/lykycy123/RoboJEV) *(unmaintained)* - Two-stage control of a Franka Panda in MuJoCo from structured simulator state, with physical success checks the model cannot declare for itself.
- [DriveJev](https://github.com/benmagnifico/DriveJev) *(unmaintained)* - An open System One decision model for autonomous driving.
- [Multi-UAV-JEV](https://github.com/YongLD/Multi-UAV-JEV) *(unmaintained)* - Camera-observed drone pursuit in MuJoCo where each decision is a `/v1/systemone` call, by default to a local NeoHorse-Jev-4B server (BF16 CUDA GPU), with an RGB/depth HUD, replays and episode collection. Apache-2.0.
- [DriveSceneMiner](https://github.com/bskkimm/DriveSceneMiner) - Turns nuPlan or Autoware driving logs into evidence scripts, asks Jev lateral and longitudinal manoeuvre questions, and merges the answers into timestamped scenes to review.
- [JevLight](https://github.com/usail-hkust/JevLight) - Traffic-signal control in the SUMO simulator where Jev picks each intersection's next phase, with a harness for comparing local Jev-style models. No licence yet.

## Finance

- [BTC 5m Decision Lab](https://github.com/frankda/jev-poly-crypto-demo) *(unmaintained)* - Research tool for Polymarket's BTC 5-minute markets: Jev scores the direction, separate code decides the entry, and any TRADING_MODE other than paper throws at startup. No licence file.
- [Prism](https://github.com/irfndi/prism-liquidity-agent) - Liquidity-provision agent for Meteora DLMM. Jev judges toxic flow, market stress, and mean-reversion likelihood in shadow/advisory mode only, without driving trades. Not financial advice.
- [jev-trader](https://github.com/jarrodwatts/jev-trader) *(unmaintained)* - Asks Jev buy or sell on every Monad block and places real post-only limit orders on the Kuru MON-USDC book. Not financial advice.
- [Jev Trade](https://github.com/aowang-ai/jev-trade) - Hyperliquid trading bot based on jev-trader, where Jev decides buy, sell, or hold on every tick for five coins. Dry-runs without a private key.
- [Jev X Sentiment Analysis](https://github.com/brainstormity/Jev-X-Sentiment-Analysis) *(unmaintained)* - Crypto terminal that reads up to 1,000 posts about a ticker alongside market and funding data and turns them into a buy, sell, hold, or take-profit call. No license file at the time of writing. Not financial advice.
- [Jevinik](https://github.com/unicodeveloper/jevocks) *(unmaintained)* - Stock decision terminal that gathers live market evidence and returns a typed view on the next thirty days, with the sources it used.
- [jev_stock](https://github.com/sosopop/jev_stock) *(unmaintained)* - Experiment in forecasting Hong Kong stock direction: it builds a past-only state from market data, asks for an up, flat or down call, and renders a standalone report.
- [Warren Duffer](https://github.com/arimanyus/warrenduffer) *(unmaintained)* - Intraday bot for two Indian brokers where Jev ranks Nifty-50 names in two stages; it places real MIS orders and has no paper-trading mode. Not financial advice.
- [beebots](https://github.com/imikerussell/beebots) - Three trading bots race on OKX perpetual futures with every decision typed and a risk layer in plain code; paper trading is the default. Not financial advice.
- [Jeeva](https://github.com/SaratAngajalaoffl/jeeva) - Mid-frequency trading framework for Hyperliquid perpetuals whose decision makers are typed questions, in a TypeScript API and a Rust engine.
- [jev-bot](https://github.com/bl888m/jev-bot) *(unmaintained)* - Market decision bot for stocks, crypto and memes: state in, buy, sell, hold or avoid out, paper trading by default.
- [trade-jev](https://github.com/justinhe16/trade-jev) - Backtests Jev as a buy, sell or hold trader on NQ level-10 order-book data.
- [x402check](https://github.com/caiovicentino/jev-risk-check-provider) - Pre-payment risk-check provider for x402 agents and wallets: sanctions lists, phishing feeds and transaction simulation, plus Jev questions over what the agent acted on to catch injected instructions. Signed verdicts.
- [JEV Trading Command Center](https://github.com/mars-tw/jev-trading-command-center) - Paper-trading research app where Jev answers several decision questions in one call and code keeps the final say, shown in an animated 3D command center with an offline demo. Simulated broker only.
- [bitra](https://github.com/BijectiveLabs/bitra) - Trading agents with deterministic execution in which Jev is the judge: it turns dated headlines into typed events, screens text for injected instructions and checks the deciding agents' reasons before a trade. Places real orders through ccxt.
- [Jev Trades](https://github.com/zadescoxp/Jev-Trades) *(unmaintained)* - Next.js dashboard that streams crypto prices, computes indicators and applies Jev's decisions to a paper-trading portfolio in local SQLite. Paper trading is the default; Bybit execution is documented separately.

## Articles & Analysis

- [Jev: The Language Model That Won't Talk](https://anthonymaio.substack.com/p/jev-the-language-model-that-wont) - Critical look at the "no hallucination" and benchmark claims.
- [A deep dive into Jev](https://flaviocopes.com/jev/) - Hands-on developer walkthrough.
- [Jev: TypeSafe's System One Model That Never Hallucinates](https://www.datacamp.com/blog/system-one-models-jev) - Overview from DataCamp.
- [TypeSafe AI debuts model for machines that plays Doom](https://www.theregister.com/ai-and-ml/2026/09/16/typesafe-ai-debuts-model-for-machines-that-plays-doom/5296711) - Launch coverage from The Register.
- [Jev Cookbook (Chinese)](https://github.com/datawhalechina/jev-cookbook) - Datawhale's Chinese course built on the official documentation: the three primitives, the official recipes, evaluation and local fine-tuning.
- [fastcampus-jev](https://github.com/teddylee777/fastcampus-jev) *(unmaintained)* - Thirteen notebooks and a sample app on attaching Jev to DeepAgents for tool choice, guardrails and gates on risky operations. Korean.
- [workshop-jev](https://github.com/caio-moliveira/workshop-jev) *(unmaintained)* - Workshop building a LangGraph sales agent where each decision can be made by Jev or by a frontier LLM, given the same inputs. Portuguese.
- [Jev crash course](https://github.com/AIAnytime/jev-crash-course) - Eleven runnable FastAPI lessons on Jev, from question types to contract triage, prompt injection and a comparison with an open model. Proprietary licence: for viewing only.
- [Jev 따라하기 examples](https://github.com/ady95/jev_tutorial) - Runnable example per chapter for a Korean WikiDocs book on Jev, from a first call through calibration and guardrails to comparisons with LLMs and Laya.
- [NetworkChuck Jev guide](https://github.com/theNetworkChuck/jev-guide) *(unmaintained)* - Five-chapter companion to a NetworkChuck video: the Playground first, then a first API call, the official skill in a coding agent, and a model router where Jev picks a small, medium or large model per request.
- [Awesome Jev Prompts](https://github.com/vicfei/awesome-jev-prompts) - Question patterns, anti-patterns and calibration notes for Jev and other System One engines, sorted by question type and job, with a linter. English and Chinese.
- [upskilling-mwc-taller](https://github.com/midudev/upskilling-mwc-taller) - Workshop by midudev on MCP UI, WebMCP, Jev and in-browser AI, with a live-coded first Jev decision and a proxy the exercises call. Spanish.
- [Jev-Like Models in Decision Systems](https://github.com/OmniAI-Lab-CUHKSZ/REAL_JEV) - Survey of Jev and other typed decision models from a CUHK-Shenzhen-led group, with results from its JevLimit benchmark and a topic-sorted collection of the 316 papers it cites. Paper and results only; no benchmark code.
- [Learn Jev End to End](https://github.com/harshithsunku/learn-jev-end-to-end) - Free course of twelve notebooks that pair Jev with an LLM on agent use cases such as triage, guardrails, routing and evaluation, run through one OpenRouter key.

## Related Lists

Other community lists of Jev projects, each with its own scope and bar:

- [Awesome Jev Security](https://github.com/Sarim-MBZUAI/awesome-jev-security) - Papers on the security, robustness and safety of Jev and other calibrated decision models.
- [kydlikebtc/awesome-jev](https://github.com/kydlikebtc/awesome-jev) - Examples indexed by the decision each one makes, with runnable code beside them.
- [Amal-David/awesome-jev](https://github.com/Amal-David/awesome-jev) - Demos, projects, SDKs and skills, with a curated gallery alongside.
- [awesome-jev-by-typesafe](https://github.com/Anil-matcha/awesome-jev-by-typesafe) - Broad list with decision tables and a use-case map.
- [yibie/awesome-jev](https://github.com/yibie/awesome-jev) - Category files with written inclusion criteria.
- [cobanov/awesome-jev](https://github.com/cobanov/awesome-jev) - Large list with sourced research notes.
- [fatwang2/awesome-jev](https://github.com/fatwang2/awesome-jev) - Uses Jev itself to review incoming pull requests.
- [awesome-jev-projects](https://github.com/logicrw/awesome-jev-projects) - Structured metadata per entry, in four languages.
- [hellogumbo/awesome-jev](https://github.com/hellogumbo/awesome-jev) - The largest list, with a searchable site.
- [v-modal/awesome-jev-tools](https://github.com/v-modal/awesome-jev-tools) - Tools only, no articles or models.
- [AppitStudio/awesome-jev](https://github.com/AppitStudio/awesome-jev) - Resources paired with runnable examples.
- [yzfly/awesome-jev-zh](https://github.com/yzfly/awesome-jev-zh) - Chinese-language list, refreshed daily.
- [OmniJev/awesome-jev-gallery](https://github.com/OmniJev/awesome-jev-gallery) - Papers, open reproductions and independent evaluations.
- [awesome-typesafe-jev](https://github.com/AbdelStark/awesome-typesafe-jev) - Source-backed field guide, pairing SDKs and demos with independent evaluations.
- [BeatAPI/awesome-jev](https://github.com/BeatAPI/awesome-jev) - Catalogue with a stated star threshold, reviewed through pull requests, plus a live gallery.
- [awesome-jev-live](https://github.com/wh000wh000/awesome-jev-live) - Index rebuilt automatically every few hours with no curation threshold, so it is far larger and unfiltered.
- [heyjunpenn/awesome-jev](https://github.com/heyjunpenn/awesome-jev) - Large table of projects with stars, language and last-commit date, plus a searchable site.
- [Promethe-us/awesome-jev](https://github.com/Promethe-us/awesome-jev) - Official material, community projects and research, with its sources tracked in a separate file. Bilingual.
- [awesome-jev-use-cases](https://github.com/walidboulanouar/awesome-jev-use-cases) - Demos grouped by use case, with notes on writing criteria and setting thresholds.
- [anandi1989/awesome-jev-usecases](https://github.com/anandi1989/awesome-jev-usecases) - Use cases with every headline figure tagged self-reported or independent.
- [aliaihub/awesome-jev-usecases](https://github.com/aliaihub/awesome-jev-usecases) - Use cases paired with patterns and written guidance for building on them.
- [JEV HUB](https://github.com/mizzlelover/jev-hub) - Long posts and demo videos from X, each kept as a link to the original rather than rehosted. Chinese.
- [Jev Radar](https://github.com/everyinfra/jev-radar) - A tracked casebook of the ecosystem, kept as a live monitor. Bilingual.
- [kraayenjon/awesome-jev](https://github.com/kraayenjon/awesome-jev) - Use cases, projects, SDKs and learning resources in one curated list.
- [awesome-jev-typesafe](https://github.com/valentynkit/awesome-jev-typesafe) - Organised by the coding agent you use, with a short primer before the entries.
- [tanxarx/awesome-jev](https://github.com/tanxarx/awesome-jev) - Resources, clones and engineering playbooks, with each link resolved back to the post it came from.
- [Ai-trainee/awesome-jev](https://github.com/Ai-trainee/awesome-jev) - Case library of posts and projects, packaged as a skill an agent loads to suggest how Jev might fit the work in front of it. Chinese.
- [ckaraca/awesome-jev](https://github.com/ckaraca/awesome-jev) - Directory of tools, integrations and experiments, sorted by stars within each section.
- [Li-Evan/awesome-jev](https://github.com/Li-Evan/awesome-jev) - Searchable gallery of 3,400+ projects, demos and write-ups gathered from GitHub, X, Reddit and elsewhere, organised by scenario. English and Chinese.
- [daftAI2026/awesome-jev](https://github.com/daftAI2026/awesome-jev) - Ecosystem directory with a nightly radar workflow that watches for new projects, and a companion site.
- [AnotiaWang/awesome-decision-models](https://github.com/AnotiaWang/awesome-decision-models) - Directory of decision models across vendors - hosted APIs, open weights, runtimes, SDKs and research - rather than of Jev projects alone.
- [2456868764/jevguide](https://github.com/2456868764/jevguide) - Showcases from X organised by category, with media previews and links to the source.
- [Awesome Jev Papers](https://github.com/Oscar-dzy/Awesome-jev-papers) - Curated research literature on Jev and typed probabilistic decisions: preprints, technical reports and evaluations, excluding code repositories. CC0.
- [awesome-system-one](https://github.com/andyrewlee/awesome-system-one) - System One decision models across vendors, Jev first, plus open implementations, agents, tools, SDKs and benchmarks, with a searchable site.
- [VoltAgent/typesafe-jev-ecosystem](https://github.com/VoltAgent/typesafe-jev-ecosystem) - Directory of Jev integrations, compatible decision models, SDKs and agent tools that admits only projects with 50+ stars and a push in the last two weeks.
- [meta-awesome-jev](https://github.com/stefanwebb/meta-awesome-jev) - Merges and de-duplicates about a hundred community Jev lists, showing for each entry how many of them cite it.
- [OmniJev/awesome-jev-papers](https://github.com/OmniJev/awesome-jev-papers) - Research papers on Jev and the open models built in its shape, with a companion site.
- [Jev in the Wild](https://github.com/Jessie-QingYu/jev-in-the-wild) - Machine-readable index of Jev projects, use cases and benchmarks, rebuilt daily, with a section for where Jev struggles.
- [boyuh/Awesome-Jev](https://github.com/boyuh/Awesome-Jev) - Papers and tools on Jev, with author-checked summaries and a companion survey.

## Contributing

Contributions are welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.
