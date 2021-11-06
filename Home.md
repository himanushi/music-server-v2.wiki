[chrome プラグイン](https://chrome.google.com/webstore/detail/mermaid-diagrams/phfcghedmopjadpojhmmaffjmfiakfil)を追加して以下の図を表示

# Entity Relationship Diagrams
```mermaid
erDiagram
    Artist }|--|{ Album : has
    Album }|--|{ Track : has

    User ||--|{ AllowedAction : role
    User ||--|{ Session : has
```
