

You can contribute to our portal in two main ways, by proposing or adding new records or by providing a review/update of an already existing record.


Notify erroneous or missing information in an existing record

Please let us know if you spot any wrong or missing information in one of our records, we will evaluate your submission and correct/add to record where applicable.

## Contribute reviews of existing records

By review we mean any document, notebook, figures etc. which can add more information on the data, not elsewhere available in the listed record.
As for record corrections we will evaluate the new material and add it to the record if suitable.


## Contribute new records

To contribute new records to the portal you have two options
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

<img width="1358" alt="Screen Shot 2022-08-04 at 2 03 02 pm" src="https://user-images.githubusercontent.com/4155949/182760491-48baf2af-51a0-4c11-8342-1c543d7513fe.png">

There are some fields that are compulsory, they are usually highlighted by a red `*`.
We will start by listing them.

<img width="897" alt="Screen Shot 2022-08-04 at 2 06 44 pm" src="https://user-images.githubusercontent.com/4155949/182760848-44b0b6e6-730f-4cf5-833d-22d3daa42747.png">

**Files**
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


<img width="901" alt="Screen Shot 2022-08-04 at 2 14 43 pm" src="https://user-images.githubusercontent.com/4155949/182761850-1fc55906-7882-4a3f-9fc6-2cc2debc404f.png">


**DOI** 
As we are always listing existing data <ins>you should always select `Yes`</ins>.
If the data has never been published use a fake doi, as long as you start the doi with the prefix:  10.1234567/<whatever-you-want-here> it will be detected as a fake by the tool and not displayed in citations etc.
If the DOI is a pre-existing (i.e. if you selected “yes”) it can always be updated even for a  published record.
If you accidentally selected `No` and published the record, you will notice a new DOI has been created. This DOI is not a valid Datacite DOI, however it is till used in the DB as the main identifier for the record. Hence, it is not possible to edit it anymore, as the tool prevent substantial changes to potentially authoritative records. Let the administrators know, they can edit it directly via the DB.

<img width="931" alt="Screen Shot 2022-08-04 at 2 20 29 pm" src="https://user-images.githubusercontent.com/4155949/182762472-ab1e19bb-6aa7-4464-9462-b12caa3593e3.png">

Resource Type

This indicates what kind of resource is described by the record. This is one the field used to query records. Click on the side arrow to display them and scroll up and down to select one. The main categories are:
* Dataset
* Software
* Web service
For each one of them there are a few sub-categories like `Dataset-model output`
Try to choose the most relevant one, or `Other` as the last resource.
For full list and some explanation of the terms see our [Vocabularies List](https://docs.google.com/spreadsheets/d/1EwskocPDq_UI44vTBw12_i5zqKTszCvzdJFcgAjN7mw/edit#gid=415843847)

<img width="926" alt="Screen Shot 2022-08-04 at 2 27 18 pm" src="https://user-images.githubusercontent.com/4155949/182763163-e4deb359-96f4-4dac-84e8-8a8e43629648.png">

**Title**

The resource title, use the original/official title as much as possible, as this will be used to generate citations automatically. Clearly this is not as important if the resource is not published.
If an acronym or alternative title  is commonly used to refer to the resource use `Add titles` . Please note you need to select a title type, usually `alternative` is fine.
 
<img width="933" alt="Screen Shot 2022-08-04 at 2 27 54 pm" src="https://user-images.githubusercontent.com/4155949/182763227-ebc47ab5-7c10-47ba-9f9f-ecd1aa49455f.png">

**Publication date**

As for the title this is used to generate citations so it needs to be accurate (at least the year) if the record is published.
If the record is not published, for example for a data portal use creation date if known or simply leave the current date which is used as default.
For any date format is `YYYY-MM-DD` where both month and day can be omitted. If omitted 1st month and 1st day are assumed i.e 1980 is interpreted as 1980-01-01.
