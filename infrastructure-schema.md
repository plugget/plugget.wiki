
Plugget asks the server for manifests, which contain info about the content, e.g. where to get it, and it's dependencies.
```mermaid
flowchart LR
    A[Plugget] -->|request| B(Plugget packages repo)
    B --> |packages per app|A[Plugget]
```
We can install the package, which downloads the content and it's dependencies
```mermaid
flowchart LR
    A[manifest] -->|data| B[Actions]
    
    D[package manifest] --> |Plugin repo URL| E[Install Action]
    D --> |plugget dependencies|F[Plugget Dependencies Action]
    D --> |pip dependencies| G[Pip Dependencies Action]
    D --> |...| H[... other actions]
```