# Run Planner Development Workflow
```mermaid
%%{init: {'theme': 'dark', 'flowchart': {'curve': 'linear'}}}%%
flowchart TD
A[Plan Issue / Scope] --> B[Create Branch<br/>feat,fix or chore]
B --> C[Local Dev on WSL<br/>docker compose up, code, commit]
C --> D{Schema changed?}
D -- yes --> E[Generate & Apply Migration<br/>alembic revision --autogenerate<br/>alembic upgrade head]
D -- no --> F[Quality Checks<br/>pre-commit run --all-files]
E --> F
F --> G[Push Branch]
G --> H[Open Draft PR]
H --> I[CI: build • lint • tests]
I -->|pass| J[Request Review]
I -->|fail| C
J --> K{Approve?}
K -- changes requested --> C
K -- approve --> L[Squash & Merge to main]
L --> M[Deploy / Tag Release]
M --> N[Start Next Feature]
```
# Pull Request Lifecycle
```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
participant Dev as Developer
participant CI as CI
participant Rev as Reviewer
participant Main as main

Dev->>Dev: Branch: feat/<slug>
Dev->>CI: Push → CI runs
CI-->>Dev: Status ✔/✖
Dev->>Rev: Open Draft PR
Rev-->>Dev: Review comments / Approval
Dev->>Main: Squash & merge
Main-->>Dev: Tag / Deploy
```