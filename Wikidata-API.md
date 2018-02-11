# Overview
**Wikidata** is a free, collaborative, multilingual, secondary database, collecting structured data to provide support for Wikipedia, Wikimedia Commons, the other wikis of the Wikimedia movement, and to anyone in the world.

In Wikidata, the focus is structured data. This makes it possible for humans and computers alike to use the data. The Wikidata repository consists mainly of _items_.

**Items**: Representations of knowledge. Items are flexible enough to represent abstract concepts like childhood, hunger, and weight as well as real-world objects like a television, a kayak, and a volcano. Each item has its own page—where all the data about it is collected—and a unique identifier. This identifier always looks similar to `Q123`.
In order to identify, represent and differentiate data, we have _items_.

# Data Model
Items in Wikidata consist of four main components:
1. _Label_: A label is like a page title (e.g Earth, London, cat, planet). An item can have only one label. 
1. _Description_: Provide more details about an item (e.g third planet in the Solar System). An item can have only one description in each language.
1. _Aliases_: Alternative names for Earth to the page. An item can have multiple aliases.
1. _Statements_: Concepts, topics, and objects related with an item is stored using statements. Statements are represented by property-value pairs (e.g `label: Earth, property: highest point, value: Mount Everest`). Properties have a P followed by a number, such as with _educated at_ `P69`.

![Wikidata Data Model](https://upload.wikimedia.org/wikipedia/commons/a/ae/Datamodel_in_Wikidata.svg)

# Data Access via API
Wikidata is a central storage repository that can be accessed by anyone. There are a number of ways to access Wikidata using built-in tools, external tools, or programming interfaces. We will focus mainly on the public API.

