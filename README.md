# ElephantScope

**Code intelligence for PHP over MCP.**

> **Status: in development.** There is no release yet, and nothing to install. Star or watch this repository to
> hear when the first version is out.

## What it is meant to become

ElephantScope is being built as a local [MCP](https://modelcontextprotocol.io) server for PHP projects. It will read a
project and let your AI agent ask about its structure instead of searching through files:

- which namespaces, classes, interfaces, traits and functions a project has, and where they are declared,
- how they hang together: inheritance, implemented interfaces, used traits, and who calls whom,
- and the whole project as one code model, written as a JSON file in the open `codecivitas.model/0.1` format.

Any tool can read that model. [CodeCivitas](https://github.com/gregordadera/CodeCivitas) shows it as a city you can
walk through with your agent, and a PHP application can stand next to a TypeScript frontend or a C# backend in the
same world. PHP code without type declarations often leaves open who calls whom; ElephantScope will say so in the model
rather than guess.

## Safe with projects you do not trust

Reading a project must never run it. Like every analyzer for CodeCivitas, ElephantScope will:

- never execute or include a PHP file of the project, never run Composer, its scripts or its plugins;
- read `composer.json` and `composer.lock` as data only;
- read nothing outside the project and write nothing but the model you ask for.

## License

Free and open source under the [Apache License 2.0](LICENSE). Copyright © 2026 Gregor Dadera.

## Made for CodeCivitas

ElephantScope writes its model for [CodeCivitas](https://github.com/gregordadera/CodeCivitas), which shows code as a city
you can walk through with your AI agent. CodeCivitas lists every analyzer it can show, with its languages and status:
[Where do the facts come from?](https://github.com/gregordadera/CodeCivitas#where-do-the-facts-come-from)

*ElephantScope is not affiliated with the PHP Group.*
