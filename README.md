# Security requirements for portable AI agents

**Cartridge requirements · Version 0.1 · December 2026 · Written by Zazuria Labs, open for comment**

An AI agent is **portable** when it can move safely from one business to another: a professional brings it into a client's work, and both sides stay protected. This repository sets out the security requirements an agent must meet to be portable. An agent that meets them is called a **Cartridge**.

A Cartridge can be a Wit from [Idiosynt](https://idiosynt.com), or any agent you design yourself. [Zazuria Console](https://zazuria.com/how-it-works.html) is one way for a client to admit a Cartridge, but the requirements describe the agent, not any one product, so anyone building or reviewing an agent can use the same list.

## The six security requirements

1. **Identity.** The agent states who it is: a name, a version, and the person or firm responsible for it.
2. **Disclosure of what it runs on.** It states the AI model or platform underneath it, so the client knows what it is admitting.
3. **Permission before access.** It declares the tools and information it wants to use before it gets any access, and asks again for anything new.
4. **Containment within the client's rules.** It uses only what the client's Workspace allows, and its activity is recorded for the client.
5. **Separation of the two sides.** The professional's methods and the client's confidential information are never mixed.
6. **Clean exit.** When the work ends it accepts an exit record of what it may keep and what is removed.

## Words used here

- **Workspace:** the environment the client controls. The client decides what an agent can see and do, and what gets recorded.
- **Exit record:** a plain-language account of what the agent may keep, what is removed, and why.

## When these apply

Only when an agent works inside someone else's business. Using Idiosynt Wits, or any agent, on your own business does not need these requirements or Console.

## Comment on it

Version 0.1, written by Zazuria Labs and open for comment. Open an issue in this repository to suggest a change. More detailed documentation will be added here over time. These requirements are not a certification scheme. To pilot Console with your firm, see [zazuria.com](https://zazuria.com/#contact).

## Licence

This text is published under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse and adapt it with credit to Zazuria Labs.
