
The portal is open to anyone looking for climate datasets and other resource available in Australia.
We are striving to include as many resources as possible, we do not publish records only provide one place to list record published elsewhere. We are also listing resource not officially published like local replicas of climate datasets.
There is no need to create an account unless you want to [become a contributor](), as all available records are visible.

## Communities

Currently, there is one community `ACDG` that we use to review the records prior to make them available. Hence, all records are also listed under this community.
In the future we are planning to add more communities to group records in category to facilitate discovery.
As an example, a <Project> community could be set up to list all the records used by that specific project.
...

## Queries
 The portal allows a wide range of queries to subset the records.

### Free text search
<img width="310" alt="Screen Shot 2022-11-09 at 10 17 05 am" src="https://user-images.githubusercontent.com/4155949/200696613-47d90037-0a04-4f44-9b49-ad584125f7a7.png">

A free text search box is available on the main page and on the navigation bar on all other pages.
You can type any keyword you want to use, NB the query will only return exact matches, but you can use wildcards. To see some examples check the [search guide page](https://oneclimate.dmponline.cloud.edu.au/help/search) on the portal itself.
This covers the query mechanism in detail and provides examples you can use as a base for your own queries.

### Queries based on record attributes

You can use the search box also to pass on structured queries based on the record attributes.
The portal uses [OpenSearch](https://opensearch.org) to manage queries. The `search guide` on the portal shows some examples of structured queries. To exploit this kind of search fully you have to be familiar with the [record schema](https://github.com/ACDguide/invenioClim/wiki/Record-schema), some of the fields that can be used are:

* created (refers to the metadata record)
* metadata.creators.person_or_org.name
* metadata.dates.date (this can be different kind, see guide for examples)
* metadata.description
* metadata.publication_date
* metadata.publisher
* metadata.title
* status (published/unpublished)

### Filtering based on facets 
   
Queries can be also done, or refined, by using the facets listed on the left side bar.

<img align="left" width="345" alt="Screen Shot 2022-11-09 at 12 28 31 pm" src="https://user-images.githubusercontent.com/4155949/200717962-8e44c58b-2bcf-49e4-b648-8fc93503f526.png">
   * resource type: dataset, collection, software, web-services and their sub-types
   * regions and spatial resolution
   * realm
   * frequency
   * file format


<br><br>
[NEXT PAGE](https://github.com/ACDguide/invenioClim/wiki/How-to-query-the-portal)  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [HOME](https://github.com/ACDguide/invenioClim/wiki/ACDG-data-portal)