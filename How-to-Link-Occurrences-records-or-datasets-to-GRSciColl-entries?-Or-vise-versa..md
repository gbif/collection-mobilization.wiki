There are two ways to link occurrences to GRSciColl entries:
* through institution and collection codes and identifiers
* through the occurrence mapping

The [GRSciColl lookup service](https://www.gbif.org/developer/registry#lookup) is what is used to find and link GRSciColl collections and institutions to occurrences. Its algorithm is explained here: https://github.com/gbif/registry/blob/master/registry-service/README.md#grscicoll-lookup-explained. Anyone can use the lookup service to check institution and collection codes and identifiers in GRSciColl. During the occurrence interpretation, the system will use the publisher country to help choose a match in GRSciColl in cases where there are more than one candidate.

**NB**: Although the system attempts to link all the occurrences associated with institution and collection codes and identifiers, only spcimen-related occurrences are flagged. Those are the occurrences with the basis of record: `Preserved Specimen`, `Fossil Specimen`, `Living Specimen`, `Material Sample`.

### Linking occurrences to GRSciColl from the publisher side: `institutionCode`, `collectionCode`, `institutionID`, `collectionID`

This blogpost covers the issue as well as gives some background about GRSciColl: https://data-blog.gbif.org/post/grscicoll-flags/. Don't hesitate to forward it to data publishers.

Here is a part adapted from the blogpost mentioned above:

> The way to get and exact match to GRSciColl is to use identifiers in the `institutionID` and `collectionID` fields. Here is how to do it:
>
> 1. Check what kind of identifiers and codes are on the institution and collection pages.
> 3. In the dataset:
>     * Make sure that the values in the `collectionCode` and `institutionCode` fields correspond to codes or alternative codes on your institution and collection GRSciColl pages.
>     * Make sure that the values in the `collectionID` and `institutionID` fields correspond to the identifiers on your institution and collection GRSciColl pages.
> 4. Don't forget to push the changes to GBIF by publishing the changes you made in your dataset.
>
> The GRSciColl pages might have zero or many identifiers. **So which identifier should be choosen?** We have [an FAQ answering that question](https://www.gbif.org/faq?question=how-can-i-improve-the-matching-of-occurrence-records-with-grscicoll). Here is the relevant part:
> 
> > There can be several identifiers to choose from, and GBIF recommends in priority order:
> > 
> > 1. An in-house generated LSID if available (for example: urn:lsid:biocol.org:col:34984),
> > 
> > 2. A GRSciColl ID or GRSciColl URI (for example: http://grscicoll.org/institution/south-african-institute-aquatic-biodiversity)
> > 
> > 3. If no others exist, please use the GBIF UUID from the page URL (for example: a90ba963-9569-4b96-8d56-452aa7b83f75 for the URL https://www.gbif.org/grscicoll/institution/a90ba963-9569-4b96-8d56-452aa7b83f75)
>
>
> I am adding the screenshot below to illustrate where to find them.
> ![Where are the GRSciColl identifiers to choose](https://data-blog.gbif.org/post/2021-09-24-grscicoll-flags/SANBI_ID_example.png)
>
>
> I also made [a silent video](https://player.vimeo.com/video/625476118?h=e794d87abd) to illustrate the steps I mentioned above.
>
> **NB**: The version of GRSciColl that we use to interpret the occurrence record is refreshed once a week. This means that if you made any change in GRSciColl, you will have to wait a bit before it translates into a change in the occurrence interpretation.

Note that GBIF administrators can add default values to datasets. In this case, adding the relevant default values for the institution and collection identifiers, then reinterpreting the data will link the occurrences to GRSciColl.

### Linking occurrences to GRSciColl from the API-savvy GRSciColl mediator/editor side: `occurrenceMapping`

