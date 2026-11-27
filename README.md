# Ten Years in My Ears

**How my Spotify listening followed my life from São Paulo to Lund**

In August 2026 I moved from São Paulo to Lund to start a master's degree in Data Analytics and Business Economics. Looking back at my Spotify history, I noticed that Sweden had been showing up in my listening for years before I actually moved, so I used Python to read ten years of my own streaming data (May 2016 to September 2026) and tell that story with numbers.

This was my final report for **DABN22 Introduction to Programming** at Lund University School of Economics and Management (LUSEM), written as a single Jupyter notebook.

📄 [Read the full report (PDF)](report/Ten_Years_in_My_Ears.pdf) or open [the notebook](Ten_Years_in_My_Ears.ipynb) directly on GitHub.

## Questions

1. How did my listening change year by year, what were my musical "eras", when did podcasts take part of my time, and at what times of the week do I listen?
2. When did Swedish enter my ears, and how much Swedish had I heard before I arrived in Sweden?
3. Which artists was I most loyal to, measured as the longest run of consecutive days listening to them?

## What I found

The history moves through a *sertanejo* era in Brazil and a long Beyoncé era, with podcasts gradually taking a share of my time and a growing amount of Swedish from 2023 on, all inside a very regular weekly rhythm. More than 500 hours of Swedish content came before I even arrived in Lund, and in 2026 Scandinavian artists started appearing among my top artists too.

## How it is built

The course was about programming fundamentals, so the whole analysis deliberately uses plain Python (lists, dictionaries, sets, loops, functions and the standard `datetime` and `zoneinfo` modules) instead of pandas, with matplotlib for the charts. Along the way the notebook

- counts a play only when it lasted at least 30 seconds, the same threshold Spotify uses for a stream,
- converts every UTC timestamp to local time using the country of each play, so that a late night in São Paulo is not counted as the next morning,
- labels each play as music, Swedish podcast or other podcast,
- builds heatmaps of listening by weekday and hour, finds the point where Swedish listening passed 100 hours, and computes the longest daily streak per artist.

## Running it yourself

The data are not included in this repository because they are my personal listening history. You can run the notebook on your own history instead.

1. Request your **Extended streaming history** from Spotify (Account → Privacy settings → Download your data). It arrives by email as a set of JSON files.
2. Combine the files into one `spotify_history.json` next to the notebook. It should be a list of records with the fields below, where music plays carry `artist` and `track` and podcast plays carry `podcast` instead.

   | Field | Example |
   |---|---|
   | `ts` | `"2016-05-08T14:55:48Z"` (UTC, when the play ended) |
   | `ms_played` | `185526` |
   | `country` | `"BR"` |
   | `artist`, `track` | `"Cat Power"`, `"Metal Heart"` |
   | `podcast` | the show name |

   In the raw export these come from `ts`, `ms_played`, `conn_country`, `master_metadata_album_artist_name`, `master_metadata_track_name` and `episode_show_name`. I kept only these fields and dropped everything else, such as the IP address. The podcast labels and the time-zone lookup in the notebook are specific to my own history, so you will want to adapt them.
3. Install the one dependency and open the notebook.

   ```bash
   pip install -r requirements.txt
   jupyter notebook Ten_Years_in_My_Ears.ipynb
   ```

The notebook was written with Python 3.13 and needs at least Python 3.9 for `zoneinfo`.

## Related project

[What Makes Me Skip a Song?](https://github.com/medinavi/spotify-what-makes-me-skip-a-song) uses the same ten-year history in R and ggplot2 to study when and why I press "next".

---

Vivian Medina · MSc in Data Analytics and Business Economics, Lund University
