<br>
Login and then start a new upload by clicking on the `+` sign next to your name or if you are in `My dashboard` page on the `New upload` button.
<br>

<br>
<img width="800" alt="Login box" src="https://user-images.githubusercontent.com/4155949/182763683-386f9d28-3432-4d4b-afca-43ccbe59736d.png">
<br><br>

**Add ACDG community**
<img align="left" width="300" alt="Select community" src="https://user-images.githubusercontent.com/4155949/200458161-8a675e05-5531-4a2a-b18e-aa9daa26af91.png"> As detailed in the [Communities page](https://github.com/ACDguide/invenioClim/wiki/Communities), all records should be submitted to the ACDG community for review. Clicking on the `select community` button will show you all available communities.
<br><br> 
 
<img align="left" width="450" alt="Select community panel" src="https://user-images.githubusercontent.com/4155949/200459004-c80f4193-81ed-44a8-9fed-92c7c3c8ef0a.png"> Select only `ACDG` , if you want the record to be also part of a different community please notify us, as currently only one community can be selected from the web interface.
<br><br><br><br><br><br><br><br><br>

<br>
<img align="left" width="500" alt="Community selected" src="https://user-images.githubusercontent.com/4155949/200459233-c7ba2f81-0832-479b-91fb-4fe1fad274e4.png"> This shows the community you selected, and the button to change/remove it, if you selected the wrong one.
<br><br>

<br>
<img width="700" alt="Files selection" src="https://user-images.githubusercontent.com/4155949/200418343-4b75179d-56b9-4cb1-9089-07a6ddc35850.png">
<br>

If you have a file related to the record you want to upload, you can do it at the top of the form, if not click the `metadata-only` option.<br>
As our storage is currently limited, please limit files to what is strictly essential and valuable.<br>
Examples are:<br>
* files containing additional information not available via official records
* reviews of the resource contributed by the community
* notebooks and other code related to a dataset
Files that are easily available via  a link, should be listed instead in the related information section at the bottom of the form.<br>
Before uploading any big ( > 0.5 GB ) file please let the admin know so we can make sure there is enough storage available<br>
Do not upload any data, we only add metadata to the records, never the actual data!<br> 
Also keep in mind that once you publish a record you need to create a new version to upload/remove files (see below Creating new version)
<br>

<img width="1000" alt="Basic information" src="https://user-images.githubusercontent.com/4155949/200417944-05ad4f92-1498-404b-a440-76c9382b5873.png">

**DOI**
<br>
<img width="908" alt="DOI" src="https://user-images.githubusercontent.com/4155949/200425857-68a1ef17-67c1-4ad2-b366-84adec267f1f.png">
<br>

As we are always listing existing data <ins>you should always select `Yes`</ins>.<br>
If the data has never been published use a fake doi, as long as you start the doi with the prefix:  10.1234567/<whatever-you-want-here> it will be detected as a fake by the tool and not displayed in citations etc.<br>
If the DOI is a pre-existing (i.e., if you selected “yes”) it can always be updated even for a  published record.<br>
If you accidentally selected `No` and published the record, you will notice a new DOI has been created. This DOI is not a valid Datacite DOI, however it is still used in the DB as the main identifier for the record. Hence, it is not possible to edit it anymore, as the tool prevents substantial changes to potentially authoritative records. Let the administrators know, they can edit it directly via the DB.
<br><br>

**Resource Type**
<br>
<img align="left" width="500" alt="Resource Type box" src="https://user-images.githubusercontent.com/4155949/182762472-ab1e19bb-6aa7-4464-9462-b12caa3593e3.png">This indicates what kind of resource is described by the record. This is one the field used to query records.
<br>

 Click on the side arrow to display them and scroll up and down to select one. The main categories are:<br>
* Dataset
* Software
* Web service
<br>
For each one of them there are a few sub-categories like `Dataset-model output`<br>
Try to choose the most relevant one, or `Other` as the last resource.<br>
For a full list and some explanation of the terms see our [Vocabularies Schema](https://docs.google.com/spreadsheets/d/1EwskocPDq_UI44vTBw12_i5zqKTszCvzdJFcgAjN7mw/edit#gid=415843847). 
<br><br>

**Title**
<br>
<img align="left" width="500" alt="Title field" src="https://user-images.githubusercontent.com/4155949/182763163-e4deb359-96f4-4dac-84e8-8a8e43629648.png">
<br>

The resource title, use the original/official title as much as possible, as this will be used to generate citations automatically. Clearly this is not as important if the resource is not published.<br>
If an acronym or alternative title  is commonly used to refer to the resource use `Add titles` . Please note you need to select a title type, usually `alternative` is fine.
<br>
<br>

**Publication date**
 <br>
<img align="left" width="400" alt="Publication date field" src="https://user-images.githubusercontent.com/4155949/182763227-ebc47ab5-7c10-47ba-9f9f-ecd1aa49455f.png">
<br>

As for the title this is used to generate citations so it needs to be accurate (at least the year) if the record is published.<br>
If the record is not published, for example for a data portal use creation date if known or simply leave the current date which is used as default.<br>
For any date format is `YYYY-MM-DD` where both month and day can be omitted. If omitted 1st month and 1st day are assumed i.e 1980 is interpreted as 1980-01-01.
<br>
<br>

**Creators**
<br>
<img align="left" width="300" alt="Creators section" src="https://user-images.githubusercontent.com/4155949/182764192-6ef968be-e776-4a88-b7c6-547c10272cc9.png">
<br>

Clicking on the `add creator` will open the `Add creator` form

<br>
<img align="left" width="600" alt="Add creator form" src="https://user-images.githubusercontent.com/4155949/182764107-b9b5df6f-1783-4fcf-9449-0fea0bc4b2ae.png">
<br>
<br>
All names added here will be considered authors, they can be both a person and/or an institution. At least one name needs to be provided.<br>
You can try to see if a name is already registered by starting typing it, as shown above.<br>
For name identifiers use the full url, so the scheme can be recognised. For example:<br>
`https://orcid.org/0000-0002-1234-5678` instead of `0000-0002-1234-5678`.<br>
Role is usually not necessary as all creators are automatically authors. However, if the creator is an organisation the `rights-holder` role might be appropriate.<br>
Also, if there are several authors use the `ContactPerson` role for the main contact, if known.<br>
As creators are used to build the citation add only the official authors in the correct order (creators rows can be swapped around).<br>
For other contributors use the contributor entry further down the form.
<br><br>
<br>

**Description**
<br>
<img width="700" alt="Description text box" src="https://user-images.githubusercontent.com/4155949/185517063-cfa37e4d-d9d5-4500-8e54-9672f5743ff1.png">
<br>

This is the main field where the resource can be described. Tips:<br>
* Start with a short summary of what the data is. 
* When the records are listed in the main page the first couple of paragraphs of the description are shown together with the title and authors. 
* Try to include a list of variables, the geospatial and temporal boundaries, resolution and frequency whenever applicable. 
* Add a reference to the related information you are going to link or files that might be uploaded, so a user understands their relationship to the record.<br>

Generally make sure that by reading this a user can get a good idea of what the resource is without having to download files. It is not uncommon for official metadata records to be quite lacking, so if you start from an existing description try to enhance it if possible.
<br>
<br>

**Additional descriptions**
<br>
<img width="700" alt="Additional description text box" src="https://user-images.githubusercontent.com/4155949/182765534-c4e5a530-f453-4d72-8a60-e461bf8d578d.png">
<br>

By default we add two `additional descriptions` as a reminder to include any available location of the data and relevant access information. If this is not applicable to your record feel free to remove them.<br>
The `location` is the path for the data on a local server, for example if the data is at NCI, you can list the url to access the project, and the path. If data is available online the url. <br>
Use the `access` description when there is a preferred citation, acknowledgement statements, or other special instructions in regard to the data access.<br>
<img align="left"  width="500" alt="Citation example" src="https://user-images.githubusercontent.com/4155949/186829542-5dd1d223-5a7f-40c2-8951-164958961929.png">
<br>
For example, as shown on the left, often data providers request data users to also cite a paper related to the data:<br>
Other types of additional description are also available, use them wherever you want to make some information more visible.
<br><br>
<br>

**License**
<br>
<img width="700" alt="License section" src="https://user-images.githubusercontent.com/4155949/182766503-540951bc-a95e-4db8-be47-1a097df09c71.png">
<br>

By default the tool will list a `Creative Commons Attribution 4.0 International` license. If the record has a different license you can remove this and click on `add standard` to browse ready to use licenses or `add custom` if the record has a custom license or one that is not included in the list.

<br>
<img align="left"  width="500" alt="Custom license box" src="https://user-images.githubusercontent.com/4155949/182767106-6b0af5e5-3547-401d-9675-1c37965f573c.png">
<br><br>

The custom license form includes a `title`, a ` description` for the license text, and a `link` if one is available.
<br><br>

<br><br><br>
<img width="1000" alt="Recommended information" src="https://user-images.githubusercontent.com/4155949/200426168-932d1d08-2e1e-4e03-9ebd-636d18c2c998.png">
<br>

**Contributors**
<br>
<img align="left" width="370" alt="Contributors" src="https://user-images.githubusercontent.com/4155949/200426494-825ef3b2-596d-481e-95bc-f4bdae90cc2e.png">
<br>
As for creators but this time the role is compulsory, for an explanation of roles meaning see the [Datacite Schema](https://docs.google.com/spreadsheets/d/1EwskocPDq_UI44vTBw12_i5zqKTszCvzdJFcgAjN7mw/edit#gid=748262747).
<br><br>
<br>

**Dates**
<br>
<img width="900" alt="Dates" src="https://user-images.githubusercontent.com/4155949/200417367-7ec8f65c-be31-4029-ad0b-5cf8f61b1f74.png">
<br>
There are different kind of dates available, for a complete list refer to the relevant tab in the [Datacite schema](https://docs.google.com/spreadsheets/d/1EwskocPDq_UI44vTBw12_i5zqKTszCvzdJFcgAjN7mw/edit#gid=195001817).<br>
Format for dates is: `DATE` or `DATE/DATE` where DATE is `YYYY` or `YYYY-MM` or `YYYY-MM-DD`<br>
We recommend for all datasets to add `from_date` and `to_date` whenever possible. Above it is shown an example on how to add them. If a dataset covers two separate temporal ranges, use their union to determine from/to dates.<br>
**NB** dates is not a required field, you can remove the date box appearing by default if there is no date you want to add.
<br><br>

**Version**
<br>
<img align="left"  width="400" alt="Version field" src="https://user-images.githubusercontent.com/4155949/185519220-204f3687-3187-49d8-bd24-b11ee43ba56c.png">
<br>This should indicate the version of the object you are describing in the record, not of the record itself.<br>
While `version` is an optional field you should always add where available as it will be used to form the citation field when present.
<br><br>

**Publisher**
<br>
<img align="left" width="400" alt="Publisher field" src="https://user-images.githubusercontent.com/4155949/185519052-fae18448-60db-46ed-b64d-e3d88eff4e6a.png">
<br>This is a required field as it is used to create the citation field, by default it will have a `Not available` value, which is ok for records that do not have a DOI. If adding a properly published record put here the organisation that minted the DOI, e.g. Zenodo, in a form which is suitable for a citation.
<br><br>

<img width="1000" alt="Keywords" src="https://user-images.githubusercontent.com/4155949/200423630-057ab795-14ea-4e89-ae88-a2894297c74e.png">

Keywords are important as they are used to query the records, so you should aim to add as many as possible but also to make sure they are descriptive of the record, if none of the available tags are suitable they're better left out.<br>
We created 5 custom fields to label our records:
* Geospatial resolution
* Frequency
* Region
* Variable realm
* Files format

<img align="left" width="450" alt="Custom fields" src="https://user-images.githubusercontent.com/4155949/200426643-d3e87dcc-3aeb-4790-b0a0-2aa50d7db2b8.png">Each custom field has its own [controlled vocabulary](https://github.com/ACDguide/invenioClim/tree/main/app_data/vocabularies).<br>
The available terms can be selected from a dropdown menu or you can start typing in the box to subset them, as shown below.<br clear="left"/><br>

**Subjects**
<br>
<img align="left" width="400" alt="Subject theme selection" src="https://user-images.githubusercontent.com/4155949/185516409-86ac9a65-f730-4e84-ad17-804773319706.png">As shown on the left subjects are divided in theme each with its own controlled vocabulary (link in keywords section). Currently we only have one theme a subset of the [ANZSRC Field Of Research 2020 codes](https://www.abs.gov.au/statistics/classifications/australian-and-new-zealand-standard-research-classification-anzsrc/latest-release)<br><br>

<br>
<img align="left" width="420" alt="Subject term selection" src="https://user-images.githubusercontent.com/4155949/185516400-0be7b9d7-0989-45ac-acc3-13079361e264.png">You can select a theme to limit the terms choices, or choose to select from all the themes available.
Once you selected a theme, you can choose from its terms by starting typing in the search box, as shown on the left.
<br clear="left"/><br>

```diff
- While it is possible to type a new term,
- please only choose from available ones!
```

If you want to add a new term, the correct procedure is to open an issue, so this can be discussed and eventually the term added to the most appropriate vocabulary.
<br><br>

 
<img width="1000" alt="Related works banner" src="https://user-images.githubusercontent.com/4155949/200433056-48a48856-74a0-4607-bc15-55c0875487ba.png">

<img width="700" alt="Related works section" src="https://user-images.githubusercontent.com/4155949/200435074-aee9cc8d-89e8-4eec-97f6-979fa7ef1b0c.png">
<br>
<br>
Related works is an optional but highly recommended field. You should add here any link to related resources. These could be a code repository, a dataset landing page, direct access to original data, documentation relating to the resource etc.<br>
* `identifier` is the actual link;
* `scheme

` is the link type (i.e., doi, url);
* `resource_type` indicates the kind of the linked resource, it uses and extended version of the `resource_type` vocabulary used for the record itself. See the original [Datacite metadata schema v4.4, pg 48](https://schema.datacite.org/meta/kernel-4.4/doc/DataCite-MetadataKernel_v4.4.pdf) for a full list of terms. <br>
It is really important to avoid confusion to clarify the relationship with the described resource as clearly as possible. We use the `Relation` terms defined by [Datacite](https://docs.google.com/spreadsheets/d/1EwskocPDq_UI44vTBw12_i5zqKTszCvzdJFcgAjN7mw/edit#gid=0) plus a generic term `IsRelatedTo` to use if nothing else is suitable. The table below also lists the appropriate usage for common relationships.<br>
The terms should be interpreted with the described resource as the subject, so for example using `IsCitedBy` and linking a published paper implies that the paper cites the described resource.


| **Resource** | **Suggested relationship** |
|:-- | :-- |
| the original metadata record, i.e. a geonetwork record for a dataset published by NCI | `IsIdenticalTo` or `IsVariantFormOf` depending on how different from original |
| the data portal record or repository for the described data/code | `IsMetadataFor` |
| documentation or training material | `IsDocumentedBy` |
| a review of the resource | `IsReviewedBy` |
| a dataset/code used as base for this resource | `IsDerivedFrom` | 
| a dataset/code derived from this resource | `IsSourceOf` |
| a dataset/code required to use this data/code | `Requires` |
| a dataset/code that is superceeded by the resource | `Obsoletes` |
| a paper or web page describing the resource | `IsDescribedBy` |

<br>

```warning
At a first look this and the next two fields might appear as required<br>
(i.e., with a red `*`), but they are optional fields. The `*` are<br>
indicating that what information is required if you add a related<br>
work record. Just close the tab if you don't want to add one.
```
<br>
<img width="1000" alt="Alternate identifier banner" src="https://user-images.githubusercontent.com/4155949/200432876-e523a4b3-fd53-4ac9-a0ea-0ed94440e812.png">
<br>

**Alternate identifiers**
<br>
<img width="700" alt="Alternate identifiers section" src="https://user-images.githubusercontent.com/4155949/200435689-b43ebaf1-4372-4480-9835-7d1cfdf6b73b.png">
<br>

Alternate identifiers are also optional, but should be used for other identifiers of the resource described in the record. This could be useful for resources that have been published with an identifier different from a doi, i.e., with a handle.<br>
Another possible use is for unpublished resources if you want to highlight their more authoritative source.
<br><br>

**Visibility**
<br>
<img align="left" width="200" alt="Visibility box" src="https://user-images.githubusercontent.com/4155949/185531730-a4e5821d-2b16-452d-88d3-52c1c4dd6dfc.png"> By default visibility is public and there is no embargo on the records. As we can use communities to impose a kind of embargo until the record is ready to be shared. There shouldn't be any need to change any of these settings.
<br clear="left"/> 

<br>

**Saving**
<br>
<img align="left" width="250" alt="Screen Shot 2022-08-04 at 2 40 21 pm" src="https://user-images.githubusercontent.com/4155949/182764590-0a53ecd9-44f2-4ddf-a53e-5f3078c569de.png"> The fields that are required for a record to be valid are highlighted by a red `*`.
You can still `save a draft` even if they are not filled, however the tool will print out
a warning and it will highlight in red all the fields that still need to be filled for the record to be valid.
<br clear="left"/>
<br>
<img align="left" width="250" alt="Screen Shot 2022-08-04 at 2 40 55 pm" src="https://user-images.githubusercontent.com/4155949/182765324-5d561629-ffbc-46d7-ab43-4a9f15ef419c.png"> Until you filled them you won't be able to publish the record.
<br clear="left"/><br>

You can `preview` the record page before going ahead and publish, NB some features might not be fully rendered in the preview.
<br><br>

**Publish**
When you are ready, ensuring you have clicked `Save draft`, simply click on the `Publish` button shown above, you will be asked to confirm. As once a record is published there are some fields that cannot anymore be changed without producing a new version, it is important to make sure the following fields are correct:
* DOI - double check you selected the DOI existing option and that DOI is correct!
* Files - if you have files you want to add do it now, once you publish you cannot add/remove files without creating a new version!
* Title - this can be changed without consequences but it might create confusion to users.


<br><br>
[HOME](https://github.com/ACDguide/invenioClim/wiki/ACDG-data-portal)
