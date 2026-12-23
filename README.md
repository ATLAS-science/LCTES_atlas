# LCTES (LCT-RTS) Authors Atlas

**Open the atlas: https://atlas-science.github.io/LCTES_atlas/**

A map of the people of **LCTES (LCT-RTS), the ACM SIGPLAN/SIGBED International Conference on Languages, Compilers, and Tools for Embedded Systems**: a meeting on programs for embedded systems: small computers inside cars, telephones and washing machines.

- Every circle is a person who took part in LCTES (LCT-RTS).
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at LCTES (LCT-RTS).
Type a name or a word of a title in the search box.

## Where it was held

LCTES (LCT-RTS) has its own organizers. It began as the Workshop on Languages, Compilers, and Tools for Real-Time Systems (LCT-RTS). It meets with PLDI; in 2010 and 2011 it met with CPSWeek, a week of conferences on computers that control machines.

| Host | Conference | Years in this atlas |
|---|---|---|
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 1995, 1998, 1999, 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008, 2009, 2012, 2013, 2014, 2015, 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026 |
| CPSWeek | The Cyber-Physical Systems and Internet of Things Week | 2010, 2011 |

## Where the data come from

- The papers and the names of the chairs come from dblp (https://dblp.org/db/conf/lctrts/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the first meetings of 1994 and 1997, and the keynotes of most years.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
