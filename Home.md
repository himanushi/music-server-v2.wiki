[chrome プラグイン](https://chrome.google.com/webstore/detail/mermaid-diagrams/phfcghedmopjadpojhmmaffjmfiakfil)を追加して以下の図を表示

# Entity Relationship Diagrams
## Music
```mermaid
erDiagram
    Artist }|--o{ Album : has
    Album }|--|{ Track : has
    Artist }|--o{ Track : has
    
    Artist ||--|{ AppleMusicArtist : has
    Album ||--|{ AppleMusicAlbum : has
    Track ||--|{ AppleMusicTrack : has

    Artist ||--o{ Tag : has
    Album ||--o{ Tag : has
    Track ||--o{ Tag : has

    Artist {
        string name
    }
    Album {
        string upc
    }
```

## User
```mermaid
erDiagram
    User ||--|{ AllowedAction : role
    User ||--o{ Session : has
    User ||--o{ Favorite : has
    User ||--o{ Playlist : has
    Playlist ||--o{ Track : items
```
