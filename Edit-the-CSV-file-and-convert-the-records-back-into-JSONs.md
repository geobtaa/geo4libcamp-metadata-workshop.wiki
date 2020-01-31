# Activity 2a

## Part 1: Edit the CSV

#### 1.)  Open the newly created CSV file in a spreadsheet editor. Note the following:

* The metadata element names are the column headers
* Cells with multiple values are separated by **|** (pipe)
* Some of the element names start with `b1g_`. This indicates a custom element for the Big Ten project.

### Spell out an acronym
> Scenario: Your team decides that all acronyms in titles should be spelled out 

   * Look for titles that start with the acronym **PLSS**

   * Change the titles to begin with the phrase **Public Land Survey System (PLSS)**

### Normalize a value
> Scenario: This metadata has several variations for spelling out the USGS

   * Look for records with a value under `dc_creator_sm` of **USGS**

   * Change these values from **USGS** to **U.S. Geological Survey**

### Consider other scenarios
> At this point, additional edits could be performed, such as fixing a broken link, updating selected values, or adding new fields

#### 2.) Save the file as `02a-01_edited.csv`


***


## Part 2: Convert the CSV back to GeoBlacklight JSONs

#### 1.)  Return to the Dashboard, navigate to `gblCsv_to_gblJson.ipynb`, and open it

> Notes 
> * it does not include all of the fields in the CSV. These can be manually configured in the dictionaries. 
> * it provides a default value for the GeoBlacklight Schema version
> * it inserts the current date and time

### Change a field name
> Scenario: The name of an element in your local metadata profile is different

   * Find the second cell with the dictionary named `single_dict`
   * Find the key:value pair for `"b1g_code_s":["b1g_code_s"],`
   * Change the first term in the pair so that it reads: `"b1g_collection_sm":["b1g_code_s"],`


#### 2.  Make sure the filename specified in the 5th code cell matches the name you used for the edited CSV file.

#### 3.  Click on **Cell -> Run All** to run the script.

#### 4.  Return to the Dashboard and look for the new folder called json. Open one of the JSONs in the Notebook and scan the content and check for errors.