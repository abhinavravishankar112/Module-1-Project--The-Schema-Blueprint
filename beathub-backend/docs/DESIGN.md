# BeatHub Design Document

## 1. Data Relationships
- **Artist:** Parent entity storing creator information.
- **Album:** References Artist using ObjectId.
- **Song:** References both Album and Artist.
- **User:** Independent entity (authentication + identity).
- **Playlist:** References User and contains an array of Song references.

---

## 2. Design Decisions (Defend Your Code)

### Q: Why did you reference Songs in the Playlist instead of embedding them?
**A:** Referencing avoids data duplication. If a Song gets updated (like title, duration, or metadata), every playlist automatically reflects the change. If songs were embedded, we’d have to manually update every playlist containing that song, which is inefficient and error-prone.

### Q: Why did you reference the Artist in the Song model?
**A:** It enables faster and cleaner queries like “get all songs by Daft Punk” without needing to fetch albums first. It also supports edge cases like singles that may not belong to an album but still belong to an artist.
