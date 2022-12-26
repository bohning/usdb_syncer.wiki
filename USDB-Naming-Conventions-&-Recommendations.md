# Disney songs

```
#ARTIST:Disney’s {MOVIETITLE}[ ({ARTIST})]
#TITLE:{SONGTITLE}
```

__Note:__ Mind the apostrophe `’`

Variables:

- `MOVIETITLE` ... title of the song's Disney movie in the language of the lyrics
- `ARTIST` ... (optional) artist name in case there is a specific artist known
- `SONGTITLE` ... title of the song, if no specific title is known, see [Generic title](#generic-title)

Examples:

- `Disney’s Aladdin - Ein Traum wird wahr`
- `Disney’s Aladdin - Arabian Nights`
- `Disney’s The Lion King - Hakuna Matata`
- `Disney’s Der König der Löwen - Hakuna Matata`
- `Disney’s Zoomania (Shakira) - Try Everything`
- `Disney’s DuckTales (Jeff Pescetto) - Theme`
- `Disney’s DuckTales (Jeff Pescetto) - Intro`

# Generic title

For songs where no exact song title is known (e.g. for TV Series) use a language specific generic song title:

- English: `Theme`
- German: `Intro`

# Equal artist and title in different languages

For songs where `#ARTIST` and `#TITLE` are exactly the same in different languages of the same song, append a space-separated language marker in parantheses to `#TITLE`:

- German: `#TITLE: {TITLE} (German)`
- English: `#TITLE: {TITLE} (English)`
