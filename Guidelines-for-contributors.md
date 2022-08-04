There are two main ways contribute to this portal: 

* providing a review/update of an already existing record;
* proposing or adding new records; 


## Contribute reviews of existing records

This includes notifying us of erroneous or missing information in an existing record or providing extra information to improve the record.

If you spot any wrong or missing information in one of our records:
* First check if anyone else has already [flagged the issue](https://github.com/ACDguide/invenioClim/labels/Record%20issue) with us 
* If not, let us know by [creating an issue](https://github.com/ACDguide/invenioClim/issues/new/choose) on our invenioClim repository.
* We will evaluate your submission and correct/add to record where applicable.

A different kind of contribution is providing additional documentation to add value to the record. By review we mean any document, notebook, figures etc. which can add more information on the data, not elsewhere available in the listed record.
As for record corrections we will evaluate the new material and add it to the record if suitable.


## Contribute new records

To contribute new records to the portal you have two options: put in a request for the record to be added or joining the contributors group to add the record yourself.

### Request for a record to be added 
You can ask us to add a dataset and/or services that we have not yet included in the portal by creating an issue on our [invenioClim repository](https://github.com/ACDguide/invenioClim/issues/new/choose).
* [open an issue](https://github.com/ACDguide/invenioClim/issues/new/choose)
* add the label `Record request` so it's more visible
* add as much detail you can to in the issue description about the resource, and links to any related documentation
We will review your request and use the issue to ask updates and communication

### Become a portal contributor
If you are interested you can contribute one or more records to the portal directly yourself. To do so:
* contact paola.petrelli-at-utas.edu.au and ask to be added as a volunteer
* we will create an account for you and get in touch to explain the process
* check the detailed step by step guidance below to add a new record

### Communities 


## Adding a record step by step


Login and then start a new upload by clicking on the `+` sign next to your name or if you are in `My dashboard` page on the `New upload` button.

<img width="1307" alt="Screen Shot 2022-08-04 at 2 31 49 pm" src="https://user-images.githubusercontent.com/4155949/182763683-386f9d28-3432-4d4b-afca-43ccbe59736d.png">

**Files**

<img width="897" alt="Screen Shot 2022-08-04 at 2 06 44 pm" src="https://user-images.githubusercontent.com/4155949/182760848-44b0b6e6-730f-4cf5-833d-22d3daa42747.png">

If you have a file related to the record you want to upload, you can do it at the top of the form, if not click the `metadata-only` option.
As our storage is currently limited, please limit files to what is strictly essential and valuable.
Examples are:
* files containing additional information not available via official records
* reviews of the resource contributed by the community
* notebooks and other code related to a dataset
Files that are easily available via  a link, should be listed instead in the related information section at the bottom of the form.
Before uploading any big ( > 0.5 GB ) file please let the admin know so we can make sure there is enough storage available
Do not upload any data, we only add metadata to the records, never the actual data! 
Also keep in mind that once you publish a record you need to create a new version to upload/remove files (see below Creating new version)

**DOI**

<img width="901" alt="Screen Shot 2022-08-04 at 2 14 43 pm" src="https://user-images.githubusercontent.com/4155949/182761850-1fc55906-7882-4a3f-9fc6-2cc2debc404f.png">

As we are always listing existing data <ins>you should always select `Yes`</ins>.
If the data has never been published use a fake doi, as long as you start the doi with the prefix:  10.1234567/<whatever-you-want-here> it will be detected as a fake by the tool and not displayed in citations etc.
If the DOI is a pre-existing (i.e. if you selected “yes”) it can always be updated even for a  published record.
If you accidentally selected `No` and published the record, you will notice a new DOI has been created. This DOI is not a valid Datacite DOI, however it is till used in the DB as the main identifier for the record. Hence, it is not possible to edit it anymore, as the tool prevent substantial changes to potentially authoritative records. Let the administrators know, they can edit it directly via the DB.

**Resource Type**

<img width="931" alt="Screen Shot 2022-08-04 at 2 20 29 pm" src="https://user-images.githubusercontent.com/4155949/182762472-ab1e19bb-6aa7-4464-9462-b12caa3593e3.png">

This indicates what kind of resource is described by the record. This is one the field used to query records. Click on the side arrow to display them and scroll up and down to select one. The main categories are:
* Dataset
* Software
* Web service
For each one of them there are a few sub-categories like `Dataset-model output`
Try to choose the most relevant one, or `Other` as the last resource.
For full list and some explanation of the terms see our [Vocabularies Schema](https://docs.google.com/spreadsheets/d/1EwskocPDq_UI44vTBw12_i5zqKTszCvzdJFcgAjN7mw/edit#gid=415843847)



**Title**

<img width="926" alt="Screen Shot 2022-08-04 at 2 27 18 pm" src="https://user-images.githubusercontent.com/4155949/182763163-e4deb359-96f4-4dac-84e8-8a8e43629648.png">

The resource title, use the original/official title as much as possible, as this will be used to generate citations automatically. Clearly this is not as important if the resource is not published.
If an acronym or alternative title  is commonly used to refer to the resource use `Add titles` . Please note you need to select a title type, usually `alternative` is fine.

**Publication date**
 
<img width="933" alt="Screen Shot 2022-08-04 at 2 27 54 pm" src="https://user-images.githubusercontent.com/4155949/182763227-ebc47ab5-7c10-47ba-9f9f-ecd1aa49455f.png">

As for the title this is used to generate citations so it needs to be accurate (at least the year) if the record is published.
If the record is not published, for example for a data portal use creation date if known or simply leave the current date which is used as default.
For any date format is `YYYY-MM-DD` where both month and day can be omitted. If omitted 1st month and 1st day are assumed i.e 1980 is interpreted as 1980-01-01.

**Creators**

<img width="362" alt="Screen Shot 2022-08-04 at 2 36 27 pm" src="https://user-images.githubusercontent.com/4155949/182764192-6ef968be-e776-4a88-b7c6-547c10272cc9.png">

Clicking on the `add creator` will open the `Add creator` form

<img width="834" alt="Screen Shot 2022-08-04 at 2 35 03 pm" src="https://user-images.githubusercontent.com/4155949/182764107-b9b5df6f-1783-4fcf-9449-0fea0bc4b2ae.png">

<br>
All names added here will be considered authors, they can be both a person and/or an institution. At least one name needs to be provided.
You can try to see if a name is already registered by starting typing it, as shown above.
For name identifiers use the full url, so the scheme can be recognised. For example:
`https://orcid.org/0000-0002-1234-5678` instead of `0000-0002-1234-5678`.
Role is usually not necessary as all creators are automatically authors. However, if the creator is an organisation the `rights-holder` role might be appropriate.
Also, if there are several authors use the `ContactPerson` role for the main contact, if known.
As creators are used to build the citation add only the official authors in the correct order (creators rows can be swapped around).
For other contributors use the contributor entry further down the form.

**Description**

<img width="627" alt="Screen Shot 2022-08-04 at 2 40 55 pm" src="https://user-images.githubusercontent.com/4155949/182768904-32bdecaa-d660-4c51-bb04-25f57942edc4.png">

This is the main field where the resource can be described. Tips:
start with a short summary of what the data is. When the records are listed in the main page the first couple of paragraphs of the description are shown together with the title and authors. 
try to include a list of variables, the geospatial and temporal boundaries, resolution and frequency whenever applicable. Add a reference to the related information you are going to link or files that might be uploaded. So a user understand what is their relationship to the record
Generally make sure that by reading this a user can get a good idea of what the resource is without having to download files. It is not uncommon for official metadata record to be quite lacking, so if you start from an existing description try to enhance it if possible.


This is the main field where the resource can be described. Tips:
start with a short summary of what the data is. When the records are listed in the main page the first couple of paragraphs of the description are shown together with the title and authors. 
try to include a list of variables, the geospatial and temporal boundaries, resolution and frequency whenever applicable. Add a reference to the related information you are going to link or files that might be uploaded. So a user understand what is their relationship to the record
Generally make sure that by reading this a user can get a good idea of what the resource is without having to download files. It is not uncommon for official metadata record to be quite lacking, so if you start from an existing description try to enhance it if possible.

**Additional descriptions**

<img width="915" alt="Screen Shot 2022-08-04 at 2 49 20 pm" src="https://user-images.githubusercontent.com/4155949/182765534-c4e5a530-f453-4d72-8a60-e461bf8d578d.png">

By default we add two `additional descriptions` as a reminder to include any available location of the data and relevant access information. If this is not applicable to your record feel free to remove them. 
An example of location: for data at NCI project and possibly path on the local server. If data is available online the url. 
Use the `access` description when there is a preferred citation, acknowledgement statements, or other special instructions in regard to the data access.
Other types of additional description are also available, use them wherever you want to make some information more visible.

**License**

<img width="903" alt="Screen Shot 2022-08-04 at 2 58 40 pm" src="https://user-images.githubusercontent.com/4155949/182766503-540951bc-a95e-4db8-be47-1a097df09c71.png">

By default the tool will list a `Creative Commons Attribution 4.0 International` license. If the record has a different license you can remove this and click on `add standard` to browse ready to use licenses or `add custom` if the record has a custom license or one that is not included in the list.

<img width="831" alt="Screen Shot 2022-08-04 at 3 03 16 pm" src="https://user-images.githubusercontent.com/4155949/182767106-6b0af5e5-3547-401d-9675-1c37965f573c.png">

The custom license form includes a `title`, a ` description` for the license text, and a `link` if one is available.

**Contributors**

As for creators but this time the role is compulsory, for an explanation of roles meaning see the [Vocabularies Schema](https://docs.google.com/spreadsheets/d/1EwskocPDq_UI44vTBw12_i5zqKTszCvzdJFcgAjN7mw/edit#gid=748262747).

Subjects

Languages

Dates

Version

**Saving**

The fields that are required for a record to be valid are highlighted by a red `*`.
You can still `save a draft` even if they are not filled, however the tool will print out
a warning

<img width="429" alt="Screen Shot 2022-08-04 at 2 40 21 pm" src="https://user-images.githubusercontent.com/4155949/182764590-0a53ecd9-44f2-4ddf-a53e-5f3078c569de.png">

and it will highlight in red all the fields that still need to be filled for the record to be valid.

<img width="627" alt="Screen Shot 2022-08-04 at 2 40 55 pm" src="https://user-images.githubusercontent.com/4155949/182765324-5d561629-ffbc-46d7-ab43-4a9f15ef419c.png">

Until you filled them you won't be able to publish the record.