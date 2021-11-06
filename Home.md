[chrome プラグイン](https://chrome.google.com/webstore/detail/mermaid-diagrams/phfcghedmopjadpojhmmaffjmfiakfil)を追加して以下の図を表示

# Entity Relationship Diagrams
```mermaid
erDiagram
    Artist }|--o{ Album : has
    Album }|--|{ Track : has
    Artist }|--o{ Track : has

    User }|--|{ Artist : favorite
    User }|--|{ Album : favorite
    User }|--|{ Track : favorite
    User }|--|{ Playlist : favorite
    User ||--|{ AllowedAction : role
    User ||--o{ Session : has
    User ||--o{ Playlist : has
    Playlist }|--o{ Track :items
```
