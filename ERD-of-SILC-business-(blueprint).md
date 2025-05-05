This is not a DB architecture but merely all relationships
```mermaid
erDiagram
    SALES ||--|{ INVESTORS : finds
    INVESTORS ||--o| INVESTOR_Individual : can_be
    INVESTORS ||--o| INVESTOR_Advisor : can_be
    INVESTORS ||--o| INVESTOR_Investment_manager : can_be
```