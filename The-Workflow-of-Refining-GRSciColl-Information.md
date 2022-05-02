### Content curatorial status of an institution

GRSciColl institution entities may be affiliated among themselves. For an affiliation group, each entity should be evaluated individually. As an example, for a department of forestry that hosts a herbarium, while both are GRSciColl institutional entities, the department of forestry should be evaluated without the capacity of the herbarium.

If "merging" of institutional entries happens, the status should be re-evaluated.

1. `status unknown`: It's not clear whether the institution manages its own collections.
2. `non-curatorial`: The institution doesn't manage its own collection, regardless the storage location of specimens. Staff engaging in sampling or curatorial activities make deposit in other institutions by which the ownership of the specimens is claimed.
3. `curatorial`: The institution manages its own collection, regardless the storage location of specimens. Staff engaging in sampling or curatorial activities make deposit in the assigned storage.
4. `inventories none`: The institution has specimens stored without an inventory.
5. `inventories incomplete`: The institution is in the process of constructing its inventories.
6. `has inventories`: The institution has complete lists of curated specimens.
7. `inventories on paper`: The institution has its inventories recorded in physical forms, such as cards, papers, books, etc.
8. `inventories electronic`: The institution uses spreadsheets or databases for its inventories.
9. `inventories with media`: The institution produces digital copies of specimens.
10. `inventories public`: The institution offers online access to its inventories, with or without associated digital copies.



### The workflow

The following the task structure are subjected to change.

1. **Find out if the information is complete and up to date**:

- [ ] Check the homepage if available or google the institution name in the country. Check if all collections for that institution are represented in GRSciColl.

  1. GBIF data publisher and GRSciColl insitition appear as the same organization but at different levels

     ➡︎ Don't need to update unless the instituion asks[.](https://gbif.slack.com/archives/C03A5HAS716/p1648709393672099?thread_ts=1648709313.537889&cid=C03A5HAS716)

  2. Fuzzy match tagged a different GBIF data publisher

     ➡︎ comment that the institution doesn’t have any registered publisher (and not put the “registered publisher” label)[.](https://gbif.slack.com/archives/C03A5HAS716/p1648805339356069)

  3. Fuzzy match tagged more than one GBIF data publishers

     ➡︎ No need to split the GRSciColl institution to match GBIF data publisher unless the instition asks. Update the GRSciColl entry to include information from both data publishers. Make sure occurrence records are properly linked[.](https://gbif.slack.com/archives/C03A5HAS716/p1649145879718409?thread_ts=1649144962.788739&cid=C03A5HAS716) See 1.vi and [How to link](https://github.com/gbif/collection-mobilization/wiki/How-to-Link-Occurrences-records-or-datasets-to-GRSciColl-entries%3F-Or-vise-versa).
  4. After adding a GRSciColl institution, or encourtered an institution entry missing on github

     ➡︎ Use the Registry link and create a github issue (currently via @ManonGros)
  5. An insitution entry appears to be a collection

     ➡︎ Use "⠇More → Conver to collection" and assign it to the hosting insitution by editing collection information[.](https://gbif.slack.com/archives/C03A5HAS716/p1649405857756759)

- [ ] Add missing collections/information to the institution on GRSciColl directly in the registry. If some collections are digitized, put the information in the GRSciColl `Notes` field[.](https://gbif.slack.com/archives/C03A5HAS716/p1649835832649169?thread_ts=1649835283.052209&cid=C03A5HAS716)

  6. Collection datasets from different GBIF data publishers under an GRSciColl institution

     ➡︎ Create corresponding collections under the (updated) GRSciColl institution[.](https://gbif.slack.com/archives/C03A5HAS716/p1649146259915159?thread_ts=1649144962.788739&cid=C03A5HAS716)
  
  7. Collection information is not found online but exists in GRSciColl
     ➡︎ `collection missing from GBIF` AND/OR `pending collection verification`[.](https://gbif.slack.com/archives/C03A5HAS716/p1650349995814579)
  
  8. Collections seem exist but is unclear what the Collection Code should be
  
     ➡︎ If there is only one, it's okay to use *Institution Code*
  
     ➡︎ If there are more than one, it's okay to invent for temporary use until further communication with the institution.
  
  9. In general, *merging* is better than *deleting* as it preserves the change of entity relationship[.](https://gbif.slack.com/archives/C03A5HAS716/p1649406015700349?thread_ts=1649405895.395959&cid=C03A5HAS716)
  10. The link between datasets and collections can be made at the record level (based on the collection and institution codes, and identifiers). As a result, one (big) dataset can refer to many (smaller) collections, and several publishers can publish specimens from the same collection[.](https://gbif.slack.com/archives/C03A5HAS716/p1649407097026249)

2. **Check if the data is also in GBIF**:

- [ ] If there are GBIF occurrence records linked, check from which dataset/publisher they come (add comments to the issue).
  - Is the institution a registered publisher?
  - Or do the records come from a third party publisher?
  - Are all the collections in GRSciColl also in GBIF? 
    11. If occurrences come from non-GRSciColl institution, like those from NCBI or Plazi
        ➡︎ `some specimens in GBIF` AND `published by 3rd party`[.](https://gbif.slack.com/archives/C03A5HAS716/p1650426525026509)
    12. `published by 3rd party` for even just a few records[.](https://gbif.slack.com/archives/C03A5HAS716/p1650871925329119)
    13. Principles of handling with IH synced entries:
        1. When we disconnect GRSciColl institution from its IH master source, the subsequent sync will only update the "herbarium" collection[;](https://gbif.slack.com/archives/C03A5HAS716/p1651236200516329)
        2. Collection level information is advised to let the institution to update through IH[.](https://gbif.slack.com/archives/C03A5HAS716/p1651061386399229)
- [ ] If no record is linked to GRSciColl, look for the institution name on the GBIF list of publishers (add comments to the issue).
  - Is there any corresponding publisher?
  - Have they published any data?
- [ ] If data has been published on GBIF but isn’t linked to GRSciColl, notify Marie (tag ManonGros), she can link the data.
- [ ] Translate outcome of your checks into labels. See guidelines here: https://github.com/gbif/collection-mobilization#readme
    * Add the `registered publisher` label if the institution is registered on GBIF.
    * Add the `some specimens in GBIF` label if the institution (or a third party) has already published some of the institution's specimens on GBIF.
        * Add the `published by third party` label if the institution has datasets that published by a third party.
    * Add the `outside of GBIF scope` label if the institution has only collections that wouldn't fit in GBIF (like geology or archeology collections)
    * Add the `pending collection verification` label if initial search shows no indication of collection curation.
    * Add the `collection missing from GBIF` label if some of the collections aren't available on GBIF yet.
    * Add the `some digitised specimens-metadata missing from GBIF` label if the institution has somthing almost like occurrences     (scientific name, location, date) available like a database or online inventory for their specimens.
        * Add the `media available` label if the institutions has specimen-related media or is in the process of getting media (e.g. capturing images).
