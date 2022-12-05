# Meta Tags

In order for the USDB Syncer to automatically create usable song folders, more information
than what is usually available on USDB is required.
To this purpose it introduces the concept of meta tags. Txt files
on [USDB](http://usdb.animux.de) can include these tags to specify which online
resources, like sound and image files, are needed and how they should be processed to
make a complete song folder. Meta tags can also encode other information that would
normally be stripped when uploading to USDB.

## Creation

Under _Tools_ > _Create Meta Tags_ there is a dialog to help with the writing of meta tags.
It will guide you through all possible tag values as well as handle URL escaping and shortening.
It will also show if the resulting `#VIDEO` tag is too long and would be truncated by USDB.
If that's the case you will have to remove tags or switch to shorter URLs.
Consider using images from [fanart.tv](https://www.fanart.tv) or a URL shortener like [tinyurl](https://tinyurl.com/app).

## Format

Meta tags are stored inside the `#VIDEO` tag of a txt file and are a comma-separated
list of `key=value` pairs. If the `value` part has multiple components, they are separated
by `-`. The table below contains the currently recognized tags and
their allowed values.

| Tag                        | Key           | Allowed Values                                                                                                                | Examples                                                                                                                      |
| -------------------------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Audio resource             | `a`           | YouTube id (preferred) or URL (use audio from this source)                                                                    | `a=1k8craCGpgs`                                                                                                               |
| Video resource             | `v`           | YouTube id (preferred) or URL (if `a` is not present, use audio+video from this source, otherwise use video from this source) | `v=yCC_b5WHLX0`,<br />`v=vimeo.com/163118371`                                                                                 |
| Video cropping             | `v-crop`      | Integers: `left-right-top-bottom`                                                                                             | `v-crop=0-0-120-120` (e.g. remove top and bottom black bars),<br />`v-crop=50-50-0-0` (e.g. remove left and right black bars) |
| Cover resource             | `co`          | fanart.tv id (preferred) or URL                                                                                               | `co=dont-stop-believin-60c8e39272ab9.jpg`                                                                                     |
| Protocol of cover URL      | `co-protocol` | `http`                                                                                                                        | `co-protocol=http`                                                                                                            |
| Cover rotation             | `co-rotate`   | Decimal number (angle in degrees, counterclockwise)                                                                           | `co-rotate=-0.3`                                                                                                              |
| Cover cropping             | `co-crop`     | Integers (Pixels): `left-top-width-height`                                                                                    | `co-crop=0-200-1000-1000` (e.g. crop 200 px from the top and 800 px from the bottom of a 1000 x 2000 px image)                |
| Cover resizing             | `co-resize`   | Integer (new width and height in pixels)                                                                                      | `co-resize=1920`                                                                                                              |
| Cover contrast             | `co-contrast` | `auto` or a decimal number                                                                                                    | `co-contrast=1.2`                                                                                                             |
| Background resource        | `bg`          | fanart.tv id (preferred) or URL                                                                                               | `bg=journey-510f62efe4879.jpg`                                                                                                |
| Protocol of background URL | `bg-protocol` | `http`                                                                                                                        | `bg-protocol=http`                                                                                                            |
| Background cropping        | `bg-crop`     | Integers (Pixels): `left-upper-width-height` ([see below](#cropping))                                                         | `bg-crop=10-10-1920-1080`                                                                                                     |
| Background resizing        | `bg-resize`   | Integers (Pixels): `width-height`                                                                                             | `bg-resize=1920-1080`                                                                                                         |
| Name of 1. singer (duets)  | `p1`          | Name or e.g. P1                                                                                                               | `p1=Elton John`                                                                                                               |
| Name of 2. singer (duets)  | `p2`          | Name or e.g. P2                                                                                                               | `p2=Kiki Dee`                                                                                                                 |
| Preview start              | `preview`     | Decimal number (seconds)                                                                                                      | `preview=12.3`                                                                                                                |
| Medley                     | `medley`      | Integers (beats): `start-end`                                                                                                 | `medley=1512-2789`                                                                                                            |

Since some characters have a special meaning (`#`, `:`, `,`) and there is a maximum
line length (~170 characters), there are certain conventions:

1. URLs must not contain the protocol name. E.g. if the URL is `https://www.wikipedia.org`,
   the tag value should be `www.wikipedia.org`. The assumed protocol is `https`. If the
   URL should require a different one, the `-protocol` tags can be used, e.g.
   `co-protocol=http`.
2. Links to videos from YouTube and images from <https://fanart.tv> only require an id.
   E.g. if the video URL is `https://www.youtube.com/watch?v=dQw4w9WgXcQ`,
   `v=dQw4w9WgXcQ` would be sufficient as a tag.
3. Special characters must be escaped according to the table below.

| Character | Replacement |
| --------- | ----------- |
| `:`       | `%3A`       |
| `#`       | `%23`       |
| `,`       | `%2C`       |

## Examples

Lots of songs on USDB already have meta tags. You can look at
[these](http://usdb.animux.de/index.php?link=list&user=334) for example, to see how they
work in practice (requires login).
