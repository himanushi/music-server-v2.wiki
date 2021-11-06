[chrome プラグイン](https://chrome.google.com/webstore/detail/mermaid-diagrams/phfcghedmopjadpojhmmaffjmfiakfil)を追加して以下の図を表示

# Entity Relationship Diagrams
```mermaid
erDiagram
    Artist ||--o{ ArtistHasAlbum : contains
    ORDER ||--|{ LINE-ITEM : contains
    CUSTOMER }|..|{ DELIVERY-ADDRESS : uses
```
