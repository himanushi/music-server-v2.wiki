[chrome プラグイン](https://chrome.google.com/webstore/detail/mermaid-diagrams/phfcghedmopjadpojhmmaffjmfiakfil)を追加して以下の図を表示

# Entity Relationship Diagrams
```mermaid
erDiagram
    Artist ||--|{ ArtistHasAlbum : albums
    ArtistHasAlbum }|--|| Album : artists

    Album ||--|{ AlbumTrack : tracks
    AlbumTrack }|--|| Track : albums

    User ||--|{ Role : role
```
