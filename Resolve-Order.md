Its totaly normal to get confused between all these different features RichJSON has, which is why we decided to make the Resolve Order more transparent:
```mermaid
flowchart TD
    Z[RichJSON Apply] --> |root struct| A
    A[Current Struct/Array] --> B
    B{Is Struct}
    B  --> |yes| C
    C[
        Executing If Existing:
        1. #twin
        2. Constructor
        3. Inheritances
    ] --> D
    B --> |no| D
    D[Preprocessing Members] -->
    E[Foreach Member Resolve] --> F
    E --> |finished foreach| K
    F{Is Struct/Array}
    F --> |yes -> RichJSON Apply| A
    F --> |no| H
    H{Is RichJSON String}
    H --> |yes| I
    H --> |no| J
    I[Execute] --> J
    J[Next] --> E
    K[
        Executing If Existing:
        1. Key Commands
        2. Interfaces
    ] --> L
    L[Return Current Struct/Array]   

```