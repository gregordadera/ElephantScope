# ElephantScope

**Code intelligence for PHP over MCP.**

> **Status: planned.** Nothing is built yet, and there is nothing to install. It follows its siblings
> [EcmaScope](https://github.com/gregordadera/EcmaScope) (TypeScript and JavaScript) and
> [SerpentScope](https://github.com/gregordadera/SerpentScope) (Python). Star or watch this repository to hear when it
> begins.

## What it is meant to become

ElephantScope is planned as a local [MCP](https://modelcontextprotocol.io) server for PHP projects. It will read a
project and let your AI agent ask about its structure instead of searching through files:

- which namespaces, classes, interfaces, traits and functions a project has, and where they are declared,
- how they hang together: inheritance, implemented interfaces, used traits, and who calls whom,
- and the whole project as one code model, written as a JSON file in the open `codecivitas.model/0.1` format.

Any tool can read that model. [CodeCivitas](https://github.com/gregordadera/CodeCivitas) shows it as a city you can
walk through with your agent, and a PHP application can stand next to a TypeScript frontend or a C# backend in the
same world. PHP code without type declarations often leaves open who calls whom; ElephantScope will say so in the model
rather than guess.

## Safe with projects you do not trust

Reading a project must never run it. Like its siblings, ElephantScope will:

- never execute or include a PHP file of the project, never run Composer, its scripts or its plugins;
- read `composer.json` and `composer.lock` as data only;
- read nothing outside the project and write nothing but the model you ask for.

## License

Free and open source under the [Apache License 2.0](LICENSE). Copyright © 2026 Gregor Dadera.

## Family

ElephantScope belongs to a small family of code-model servers for CodeCivitas, all named *…Scope*:
[EcmaScope](https://github.com/gregordadera/EcmaScope) for TypeScript and JavaScript,
[SerpentScope](https://github.com/gregordadera/SerpentScope) for Python,
[GopherScope](https://github.com/gregordadera/GopherScope) for Go and
[IslandScope](https://github.com/gregordadera/IslandScope) for Java and Kotlin.

*ElephantScope is not affiliated with the PHP Group.*
