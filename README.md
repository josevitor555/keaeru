<p align="center">
  <img
    src="./images/banner_kaeru.png"
    alt="Kaeru — Structured by default. Flexible by design."
    width="100%"
  />
</p>

<h1 align="center">Kaeru</h1>

<p align="center">
  <strong>
    A TypeScript framework concept focused on structure, simplicity and developer experience.
  </strong>
  <br />
  <sub>New identity. Same philosophy.</sub>
</p>

> [!IMPORTANT]
> Kaeru is currently in the **idea validation and early experimentation stage**.
> The APIs, architecture and examples shown here are proposals and may change significantly.

## What is Kaeru?

Kaeru is an experimental TypeScript framework designed to help developers build applications with a clear, predictable and modular structure.

The project explores a simple question:

> What would a framework look like if good architecture were the default, without making development unnecessarily complicated?

Kaeru aims to provide conventions that guide the developer while preserving enough flexibility for real-world applications.

## Why Kaeru?

Modern JavaScript development offers enormous flexibility. That flexibility is useful, but it can also produce:

- Inconsistent project structures
- Repeated architectural decisions
- Fragmented tooling
- Difficult onboarding
- Codebases that become harder to maintain as they grow

Kaeru explores a more structured development experience based on sensible defaults, explicit modules and a cohesive workflow.

## Core principles

### Structured by default

Projects should begin with a clear architectural foundation instead of requiring developers to design everything from scratch.

### Module-first architecture

Features should be organized into isolated and understandable modules.

### TypeScript-first

TypeScript is treated as the primary language, not as an optional layer added later.

### Progressive complexity

Simple applications should remain simple. More advanced concepts should appear only when the project actually needs them.

### Developer experience

Configuration, project structure, tooling and documentation should feel like parts of the same system.

## Proposed developer experience

The intended project creation experience is:

```bash
npm create kaeru@latest
```

A possible project structure could look like this:

```text
src/
├── app.module.ts
├── modules/
│   ├── users/
│   │   ├── users.module.ts
│   │   ├── users.controller.ts
│   │   └── users.service.ts
│   └── auth/
│       ├── auth.module.ts
│       └── auth.service.ts
└── main.ts
```

Example of the proposed module syntax:

```ts
import { Module } from "@kaeru/core";
import { UsersController } from "./users.controller";
import { UsersService } from "./users.service";

@Module({
  controllers: [UsersController],
  providers: [UsersService],
})
export class UsersModule {}
```

These examples represent the intended direction of the framework. They are not yet a stable or finalized API.

## Current stage

Kaeru is currently focused on:

- Validating the core idea
- Defining its architectural principles
- Exploring the module system
- Designing the initial developer experience
- Collecting feedback from TypeScript developers
- Evaluating where Kaeru can offer something meaningfully different

No production-ready release is available yet.

## What Kaeru is not

At this stage, Kaeru is not:

- A production-ready framework
- A replacement for every existing JavaScript framework
- A stable API
- An AI framework
- A promise of features that have not been implemented

Artificial intelligence may become part of the tooling in the future, particularly around development workflows and the CLI, but it is not the current foundation of the project.

## Validation questions

The repository exists partly to investigate the following questions:

1. Does a module-first architecture solve a meaningful problem for TypeScript developers?
2. Which architectural decisions should the framework make automatically?
3. Where should convention end and configuration begin?
4. Can Kaeru provide structure without becoming restrictive?
5. What would make developers choose it over existing alternatives?

## Direction

The initial exploration is divided into a few areas:

- Core module system
- Dependency management
- Application bootstrap
- CLI and project generation
- Configuration conventions
- Testing experience
- Documentation and examples

This direction may change as the project receives technical feedback.

## Feedback

Constructive criticism is welcome.

If you are a TypeScript or JavaScript developer, you can help by:

- Opening an issue with architectural feedback
- Commenting on the proposed API
- Describing problems you face with current frameworks
- Suggesting use cases for an initial prototype
- Pointing out unnecessary complexity or unclear decisions

When opening an issue, explain the problem before proposing a feature. Understanding the problem is currently more valuable than building a large feature list.

## Contributing

Kaeru is not yet accepting conventional feature contributions because the core architecture is still being defined.

For now, the most useful contributions are discussions, technical critiques, API proposals and small experiments.

Contribution guidelines will evolve with the project.

## Status

**Idea validation → Architecture exploration → Prototype**

There is currently no official release date.

## License

The licensing model will be defined before the first public implementation release.

---

<div align="center">

**Kaeru is being shaped in public.**

Follow the project: [@\_kaeru.dev](https://www.instagram.com/_kaeru.dev/)

</div>
