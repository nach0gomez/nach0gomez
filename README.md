![Nacho Gómez · Systems engineer in Colombia](./assets/header.png)

## About me

I manage user accounts and troubleshoot incidents at Indra, including figuring out why someone can't access a system. Outside work, I build web apps. Lately I've been interested in what happens to a request after it leaves one system and has to reach another.

## Project

**[E-Store](https://github.com/nach0gomez/e-store-react-postgresql)**  
A React storefront with an Express API and a PostgreSQL database. The repo has separate frontend and backend folders if you want to look at either side.

<img src="./assets/tech-stack.png" alt="JavaScript, React, Node.js, Express and PostgreSQL" width="275">

## On my workbench

I'm planning a small Azure lab around an order API. I want to find out what happens if the same order is sent twice or if the service that processes it goes down.

<details>
<summary>See the planned flow and tests</summary>

```mermaid
flowchart LR
  A["Order request"] --> B["Validate in Logic Apps"]
  B --> C["Azure Service Bus"]
  C --> D["Process order"]
```

- Invalid payload: reject it before it reaches the queue.
- Duplicate order: check that only one record gets created.
- Failed message: inspect what went wrong and try it again.

</details>

<!-- Tech icon artwork: https://github.com/tandpfun/skill-icons -->
