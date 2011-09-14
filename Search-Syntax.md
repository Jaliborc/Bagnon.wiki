As in most search engines, typing plain text will leave Bagnon to understand what you are looking for, by perform a _smart search_. And, most of the times, that is all you need.

But there are situations were you may want to make more specific searches. For example, typing "banana" will find any item with "banana" in it's name, but typing "armor" will find both items that have "armor" in their name, as well any in the "armor" category.

### Specific Searching
* To find an item by type, subtype, or equip location, type t:search. "t:weapon" will find all weapons. "t:main" will find all main hand items.
* To find an item by quality, type q:quality."q:epic" will find all epic items. You can also use a quality number. "q:0" will find all grey items.
* To find an item by name, type n:name. "n:muffins" will find all items with names containing "muffins".
* To find items in an equipment set, type s:equipmentSet. "s:fire" will find all items in equipment sets you have with names that start with "fire".
*  Searches can be negated using "!". "!q:epic" will find all items that are NOT epic.
* A union of two searches can be performed using the | operator. Typing "q:epic|t:weapon" will find all items that are either epic OR weapons.
*  An intersection of two searches can be performed using the & operator. Typing "q:epic&t:weapon" will find all items that are epic AND weapons
* The following search keywords are also supported:
    
     _boe_ - Bind on equip items.

     _quest_ - Items with "quest item" in their tooltips.

     _bop_ - Bind on pickup items.

     _boa_ - Bind on account items.