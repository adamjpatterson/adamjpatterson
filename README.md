# Adam Patterson

**Full-stack Software Engineer & Data Engineer**

## About me

Full-stack Software Engineer and Data Engineer with 10+ years of experience delivering solutions across diverse domains, including health sciences, education, mechanical systems, telephony, and AI orchestration systems. I hold a [Master of Applied Data Science](https://www.si.umich.edu/programs/master-applied-data-science) from the [University of Michigan](https://umich.edu).

Examples of my work can be found here and in the repositories of the [Educational Technology Collective](https://github.com/educational-technology-collective).

Please see my [résumé](./Adam_Patterson_Resume.pdf) and [LinkedIn](https://www.linkedin.com/in/adamjpatterson/) profile for more information on my professional background.

## Collaboration

Please [reach out](#contact) if you are looking for a collaborator to help bring a project to production.

## Public projects on GitHub

### AI agent architecture and orchestration

#### [Bootstrap Graph](https://github.com/adamjpatterson/bootstrap-graph) <sup><sup>`</Python>`</sup></sup>

Bootstrap Graph is an experimental autonomous agent architecture that represents both process and state as a mutable RDF graph, serialized as Turtle, in the model’s context window.

#### [Dialog](https://github.com/adamjpatterson/dialog) <sup><sup>`</TypeScript>` `</Node.js>`</sup></sup>

Dialog is a modular framework for AI-powered VoIP calls that coordinates speech-to-text (STT), large language models (LLMs), and text-to-speech (TTS). It provides example implementations for each of the artifacts that comprise a VoIP-Agent application. You can use an implementation as-is, subclass it, or implement one of the provided interfaces. Dialog’s architecture was authored by a human and designed to make it easy for coding agents to understand and modify its components.

### Agent skills

#### [Emergent Ontology Skills](https://github.com/adamjpatterson/emergent-ontology) <sup><sup>`</Markdown>`</sup></sup>

Agent skills for building a connected knowledge graph with emergent ontologies in RDF serialized as Turtle, with optional HTML and SVG views. This skill explores whether making relationships explicit as a graph in context helps a large language model reason about a corpus of knowledge.

#### [Meta-prompting Skills](https://github.com/adamjpatterson/meta-prompting) <sup><sup>`</Markdown>`</sup></sup>

Agent skills for constructing useful context through self-generated prompts in the active conversation. Meta-prompting is an experimental skill aimed at exploring how instruction hierarchy influences context.

### Infrastructure

#### [Socketnaut](https://github.com/adamjpatterson/socketnaut) <sup><sup>`</TypeScript>` `</Node.js>`</sup></sup>

Socketnaut makes scaling native Node.js servers easy. It will uniformly distribute incoming TCP sockets across the pool of allocated servers. Socketnaut can be combined with performant Node.js web application frameworks (e.g., Fastify, Koa, Express) in order to easily scale the main module of the web application.

#### [Persistence](https://github.com/adamjpatterson/persistence) <sup><sup>`</TypeScript>` `</Node.js>`</sup></sup>

Persistence is a filesystem coordination layer for Node.js. It provides hierarchical read/write locking, atomic-style file replacement via temp-file rename, and optional durability via directory fsync. Its `Client` coordinates concurrent filesystem operations through a shared authoritative `LockManager`, which can also be exposed behind RPC for horizontal scaling.

#### [_Network⬄Services_](https://github.com/adamjpatterson/network-services)<sup><sup>`</TypeScript>` `</Node.js>`</sup></sup>

_Network⬄Services_ provides a simple and intuitive toolkit that makes connecting services over the network, or any compatible `stream.Duplex`, _easy_. You can use _Network⬄Services_ to expose an application as a Service App and interact with it through a type-safe Service API.

#### [_Scalability_](https://github.com/adamjpatterson/scalability)<sup><sup>`</TypeScript>` `</Node.js>`</sup></sup>

_Scalability_ is a type-safe service scaling facility built on _Network⬄Services_. It provides a simple and intuitive API for scaling Node.js modules using worker threads. You can create a Service App in your scaled module and call its methods from the main thread using a Service API. _Scalability_ allows you to easily transform your single-threaded application into a type-safe multithreaded one.

#### [_Streams_ Logger](https://github.com/adamjpatterson/streams-logger)<sup><sup>`</TypeScript>` `</Node.js>`</sup></sup>

_Streams_ is an intuitive and performant type-safe logger built on native Node.js streams. You can use the built-in logging components (e.g., the `Logger`, `Formatter`, `Filter`, `ConsoleHandler`, `RotatingFileHandler`, and `SocketHandler`) for common logging tasks or implement your own logging `Node` to handle a wide range of logging scenarios. Streams offers a graph-like API pattern for building sophisticated logging pipelines.

#### [Port Peer](https://github.com/adamjpatterson/port-peer)<sup><sup>`</TypeScript>` `</Node.js>`</sup></sup>

Port Peer provides a simple and intuitive interface that makes inter-thread function calls easy. Port Peer will marshal the return value or Error from the other thread back to the caller. The other thread may be the main thread or a worker thread.

### Educational projects

#### [Neural Lab](https://github.com/adamjpatterson/neural-lab/)<sup><sup>`</Python>`</sup></sup>

Neural Lab is an educational/experimental neural network implementation that represents individual neurons and their connections explicitly. The Neural Lab API consists of `Network`, `Layer`, and `Neuron` constructors. The networks can be easily visualized using a visualization library.

#### [JupyterLab Telemetry](https://github.com/educational-technology-collective/etc_jupyterlab_telemetry_library)<sup><sup>`</Python>` `</JavaScript>`</sup></sup>

JupyterLab Telemetry is a JupyterLab extension for capturing JupyterLab events - deployed to the Coursera learning environment.

### Tools and utilities

#### [Pydot Flow](https://github.com/adamjpatterson/pydot-flow)<sup><sup>`</Python>`</sup></sup>

Pydot Flow provides an API for assembling Graphviz flowcharts using Pydot. Using Pydot Flow's "flowing" API, each chained call adds a node and connects it to the previous one. It makes it a little easier to assemble simple flowing graphs using Pydot.

#### [Memoiz](https://github.com/adamjpatterson/memoiz)<sup><sup>`</Python>`</sup></sup>

Memoiz provides a function decorator that can be used in order to augment functions or methods with memoization capabilities. It makes reasonable assumptions about how and if to cache the return value of a function or method based on the arguments passed to it. The decorator can be used on both free and bound functions.

#### [JS HTML Renderer](https://github.com/adamjpatterson/js-html-renderer)<sup><sup>`</TypeScript>` `</Node.js>`</sup></sup>

JS HTML Renderer is a JS DSL for rendering HTML on the client or the server. The JS HTML Renderer provides a concise and intuitive syntax for writing HTML using JavaScript.

#### [Notation](https://github.com/adamjpatterson/notation)<sup><sup>`</Python>`</sup></sup>

Notation is a small utility for annotating Python functions and methods. You can declare metadata beside a function or method with a decorator and retrieve it later from a registry.

#### [Flatten It](https://github.com/adamjpatterson/flatten_iterables)<sup><sup>`</Python>`</sup></sup>

Flatten It uses iteration (no recursion) to flatten iterables into a dictionary where each key is a reference path and each value is the value at the respective path.

#### [Turtle Explorer](https://github.com/adamjpatterson/ttl-explorer#readme)<sup><sup>`</Python>`</sup></sup>

Turtle Explorer turns local Turtle RDF files into an interactive graph viewer. Save a self-contained HTML file, or open the graph in your browser using the bundled local server.

### Project templates

#### [The Data Science Project](https://github.com/adamjpatterson/the-data-science-project)<sup><sup>`</Python>`</sup></sup>

The Data Science Project proposes IMRaD-like Python project templates for data science projects. In the data science domain projects are sometimes shared as an informal assemblage of scripts. This repository proposes two IMRaD-like layouts that can be used for organizing a data science project.

#### [Full-stack Monorepo Template](https://github.com/adamjpatterson/typescript-full-stack-monorepo-template)<sup><sup>`</TypeScript>` `</Node.js>`</sup></sup>

The Full-stack Monorepo Template is a minimal full-stack TypeScript template. The API serves static assets over HTTPS and the web app provides the front-end UI.

#### [Development Container Template](https://github.com/adamjpatterson/development-container-template)<sup><sup>`</Dockerfile>` `</Bash>`</sup></sup>

A development container template for running coding agents in a container.

## Contact

- [(734) 418-0705](tel:+17344180705)
- [adpatter2000@gmail.com](mailto:adpatter2000@gmail.com)

## Links

- [GitHub](https://github.com/adamjpatterson)
- [LinkedIn](https://www.linkedin.com/in/adamjpatterson/)
- [ORCID](https://orcid.org/0000-0003-3893-8670)
