# Needle Drop song list

`catalog.json` is the song list for Needle Drop, a home-made party game. A song plays, and teams name the song, the artist and every movie it was in. The app checks this file each time it opens and downloads it when the version number goes up.

## What a song looks like

```json
{
  "version": 4,
  "remove": [],
  "songs": [
    {
      "title": "Bohemian Rhapsody",
      "artist": "Queen",
      "id": "2JiDi0qAXsPwhPqA2qaKGt",
      "kind": "song",
      "level": 1,
      "aka": [],
      "genres": ["Comedy", "Drama"],
      "movies": [
        { "title": "Wayne's World", "year": 1992, "gross": 183, "genres": ["Comedy"] },
        { "title": "Bohemian Rhapsody", "year": 2018, "gross": 911, "genres": ["Drama"] }
      ]
    }
  ]
}
```

## The file

| Field | Needed? | What goes in it |
| --- | --- | --- |
| `version` | Yes | A whole number. **Raise it by 1 with every change**, or the phones won't download the update. |
| `remove` | No | Spotify ids of built-in songs to take out of the game. |
| `songs` | Yes | The full list, not only the new ones. |

## Each song

| Field | Needed? | What goes in it |
| --- | --- | --- |
| `title` | Yes | The song title. Anything in parentheses is optional for players to say. |
| `artist` | Yes | Who performs the recording heard in the movie. For a score, the composer. |
| `id` | Yes | The 22 characters after `/track/` in the Spotify link. No two songs share one. |
| `kind` | Yes | `song`, or `score` for music written for a movie, usually with no words. |
| `level` | Yes | `1`, `2` or `3`. See Difficulty below. |
| `genres` | Yes | Every genre its movies belong to. |
| `aka` | No | Other artist names that should count, like `CCR`. |
| `movies` | Yes | At least one. |

## Each movie

| Field | Needed? | What goes in it |
| --- | --- | --- |
| `title` | Yes | The movie's title. Leaving off the part after a colon already counts. |
| `year` | Yes | The year it came out. |
| `gross` | Yes | Worldwide box office in millions of US dollars. The biggest movie is worth 1 point, the next is worth 2, and so on. |
| `genres` | Yes | One to three from the list below. |
| `aka` | No | Other titles people would say, like `Rocky 4`. |

**Genres, spelled exactly like this:** Comedy, Drama, Action, Science Fiction, Animation, Thriller, Horror, Anime, Musicals, Fantasy, Adventure, Indie

## Difficulty

| Level | Name in the game | What it means |
| --- | --- | --- |
| 1 | Greatest Hits | Almost everyone knows the song and at least one of its movies. |
| 2 | B-Sides | You know the song, but the movie or the artist takes a second. |
| 3 | Deep Cuts | A lesser-known song, or a movie most people won't get. |

Players can also pick Shuffle, which mixes all three.

## Rules for adding a song

1. Only the exact recording counts. If the movie uses a cover, list the artist who did the cover.
2. It has to be heard in the movie itself, not only in a trailer or on a TV show.
3. Find a source for every movie. Don't go from memory.
4. List every movie you can find that uses the same recording. More movies make steals possible.
5. Use the original recording on Spotify, one that plays in the US. No live, karaoke, tribute, remix or re-recorded versions.
6. Explicit lyrics are fine. No pornographic movies.

One exception to rule 1: The Graduate counts for "Mrs. Robinson," even though the movie uses an early version.

## Before you save

- Raise `version` by 1.
- Paste the file into a JSON checker. One missing comma and the phones ignore the whole update and keep the songs they have.
