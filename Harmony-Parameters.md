## [Harmony](https://harmony.pulsewidth.org.uk) has various URL parameters you can modify to control its behavior
Some sources for info 
 - [Metabrainz post](https://community.metabrainz.org/t/harmony-music-metadata-aggregator-and-musicbrainz-importer/698641/113?u=lioncat6)
 - [Other Metabrainz post](https://community.metabrainz.org/t/harmony-music-metadata-aggregator-and-musicbrainz-importer/698641/179?u=lioncat6)
### Harmony URL Formatting:
  - SAMBL's Usage: `https://harmony.pulsewidth.org.uk/release?url=` + `Spotify album url` + `paramerters`
  - Most URL parameters will be formatted as `param`=`value` separated by `&` *(with the exception of some not having a value)*

### Providers
* `&musicbrainz=`
* `&deezer=`
* `&itunes=`
* `&spotify=`
* `&tidal=`
* `&beatport=`
* [More provider info](https://harmony.pulsewidth.org.uk/about)
### Other
* `&region=`
   - Specify a region when searching
   - Complete code list: [Wikipedia](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements)
   - Common codes:
      - `CA` - Canada
      - `GB` - United Kingdom
      - `US` - United States
      - `FR` - France
      - `JP` - Japan
      - `CN` - China
      - `ES` - Spain
      - `MX` - Mexico
* `&category=`
   - Presets of selected providers
   - `default`
      - `Deezer`, `Itunes`, `Spotify`, and `Tidal`
   - `preferred` **Default for SAMBL**
      - Whatever the last **user selected** providers were in a search
      - In order to set this, you can simply tick your predered providers on any page
   - `all`
      - Enables all possible providers
### Search Parameters
*  **One of the following is required for all harmony searches**
* `url=`
   - The target Spotify album URL
* `gtin=`
   - The barcode of the release

### Examples
* `https://harmony.pulsewidth.org.uk/release?url=https%3A%2F%2Fopen.spotify.com%2Falbum%2F1mTM51rvOXPen3pVzekCf3&gtin=&region=GB&musicbrainz=&deezer=&itunes=&spotify=&tidal=`
  - Searching by URL for Spotify album `https://open.spotify.com/album/1mTM51rvOXPen3pVzekCf3`
  - Using providers `musicbrainz`, `deezer`, `itunes`, `spotify`, and `tidal`
  - Searching in region `GB`