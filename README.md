# geo-blocks

Every census block of the United States: all 50 states, Washington DC, Puerto Rico, Guam, the US Virgin Islands, American Samoa and the Northern Mariana Islands. 8,180,866 blocks with 2020 Census numbers, as map files a browser reads piece by piece.

## What is here

- One LFCP-geo map file per state or territory, named by its Census state code (`24.lfcg` is Maryland).
- `us-blocks.json`, the list of all 56 files: name, size, number of blocks, people, the area each covers, whether it is a territory, and where the index of each file lies, so a map opens it with one request.
- `sources.json` says which data each file was made from, with links, and its SHA-256 checksum.

Each file holds the block outlines, lines of counties, ZIP code areas and block groups, and these numbers per block: PEOPLE, ADULTS, WHITE, BLACK, ASIAN, HISPANIC, OTHER, HOMES, OCCUPIED, VACANT, LAND and WATER (square meters), URBAN (1 or 0), NAME, ZIP.

A map fetches only what is on screen: a view of a city 12 km across takes 0.6 to 0.8 MB.

## Good to know

- The Census publishes no people per block for Guam, the US Virgin Islands, American Samoa and the Northern Mariana Islands. Those files have outlines, land, water and the urban label only.
- The Census makes small random changes to the 2020 numbers to protect people. In a block, only the number of homes (HOMES) is exact. People, adults, race, and homes occupied or vacant can each be off, and a single block can look odd, such as people without a home. Add blocks up before drawing conclusions: the larger the area, the smaller the share of the change.
- A few Alaska blocks lie west of the date line. A box over that line is written with its west greater than its east.
- All 56 files were packed tighter on 2026.12.24: 777 MB in all, was 891 MB, with the same outlines and numbers. They need the LFCP-geo reader of 2026.12.24.1924 or later; an older reader stops with "damaged part".
- The file layout is still a trial and can change.

## Source and terms

US Census Bureau: 2020 Census redistricting data (PL 94-171), TIGER/Line outlines, and the 2020 urban and rural blocks. Public domain. The Census Bureau does not endorse this work.
