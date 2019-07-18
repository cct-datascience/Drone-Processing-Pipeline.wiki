# Contents
- [Extractor JSON](#extractors)
  - [Sample JSON](#ex_sample)
  - [Major Keys](#ex_major_keys)
  - [Trigger Condition Keys](#ex_trigger_keys)
- [User JSON](#users)
  - [Major Keys](#us_major_keys)
  - [Extractor Keys](#us_extractor_keys)

# Workflow - Extractor JSON ** DRAFT ** <a name="extractors"/>
---------------------------
Each of the extractors needs configuration information that lets the workflow manager know when conditions are right for triggering that extractor.

This is necessary to provide the most flexibility in the workflows as possible. For example, it may be that a user needs to perform an outside action as part of the workflow, or needs to provide a file dependent upon the current state of processed data.

It is not intended to be used to cut through the mess that can be caused by dumping a bunch of un-managed data onto a system (for example, placing unrelated spreadsheets along with image data in the same folder).

## Extractor JSON Sample <a name="ex_sample"/>
    
    {
        "workflow": {
            "extractors: {
                "terra.stereo-rgb.bin2tif": [{
                    "download_files": false,
                    "extract_level": "dataset",
                    "trigger" : [
                        {
                            "file" : "_left.bin",
                            "match": "right",
                            "mandatory" : "true",
                        }, {
                            "file" : "_right.bin",
                            "match": "right",
                            "mandatory" : "true",
                        }, {
                            "metadata" : "@extractor.name",
                            "compare" : "not"
                        }, {
                            "sensor" : "stereoTop",
                            "opts" : "left",
                            "compare" : "not"
                        }, {
                            "sensor" : "stereoTop",
                            "opts" : "right",
                            "compare" : "not"
                        }
                    ]
                }], 
                "terra.multispectral.flir2tif": [{
                    "download_files": "false",
                    "extract_level": "dataset",
                    "version": "2.1",
                    "trigger": [
                        {
                            "file": "_ir.bin",
                            "match": "right",
                        }, {
                            "metadata" : "@extractor.name",
                            "version"  : "@extractor.version",
                            "compare"  : "not"
                        }, {
                            "sensor"  : "flirIrCamera",
                            "compare" : "not"
                        }, {
                            "sensor"  : "flirIrCamera",
                            "replace" : [{".png": ".tif"}]
                            "compare" : "not"
                        }
                    ]
                }],
                "terra.geotiff.fieldmosaic": [{
                    "download_files": "false",
                    "extract_level": "dataset",
                    "trigger": [
                        {
                            "callout": "check_fullfield"
                        }
                    ]
                }],
                "default": [{
                    "trigger": [
                        {
                            "callout": "default_check"
                        }
                    ]
                ]}
            }
        }
    }

The extractor JSON starts with the top level key of "extractors" which allows other JSON, not related to configuring extractors, to be included in the overall JSON.

Each extractor name, as identified in their *extractor_info.json* file, serves as the key for the extractor logic. If there are multiple entries under a single extractor, the first match made will trigger the extraction.

## Major Keys <a name="ex_major_keys"/>
### workflow ###
Indicates the start of the workflow JSON. Contains the sub-key 'extractors'.

### extractors ###
The start of the extractor section of workflows. Contains information relating to extractor configurations.

### default ###
Identifies a default handler for extractors that are not specified.

### download_files ###
Indicates whether or not files need to be downloaded before an extractor's trigger check can be made.

**Default value**: *false*

**Values:**

 - *true*: Files must be downloaded
 - *false* No files need to be downloaded before checking

### extract_level ###
Defines whether the extractor works with individual files or with a dataset.

**Default value**: *false*

**Values:**

 - *file*: The extractor works on a single file
 - *dataset*: The extractor works on a dataset

### version ###
Specifies the extractor version the entry belongs to. If this is not specified, the current extractor version is used.

**Values:**
The major and minor version number separated by a period ('.').

### trigger ###
Specifies the start of environmental configuration which is used to determine if an extractor can be triggered. See Trigger Condition Keys below

**Values:**
An array of conditions that need to be met before the extractor can be run. An empty or missing array of conditions will be considered a false condition, preventing the extractor from ever running.

## Trigger Condition Keys <a name="ex_trigger_keys"/>
These keys are used to determine if the environment for an extractor indicates that it is ready to be run.

In addition to the values defined for Trigger Condition Keys, it's possible to reference the values of Major JSON keys by using the "@extractor.<key>" notation, where *<key>* is replaced with appropriate key name. For example, a value of "@extractor.version" will be replaced with value associated with the "version" entry of that extractor. The special *<key>* of "name" will be replaced with the name of the extractor.

### callout ###
Uses the specified file name as an entry point to the code handling the extractor. This is useful when the determination of whether to handle an extractor or not is complex. The entry point is the same name as the file.

When loading the file, only the source directory of the executing script is searched. After the module has finished running, it is unloaded from the system.

`Note: del sys.modules["empty"];del empty;setattr(package, "empty", None)`

***[TBD]*** Add a checksum to prevent modified code from being loaded?

### compare ###
Applies a logical comparison to the condition state indicating success. 

**Default value**: *equal*

**Values:**

 - *not*: inverts the comparison state such that failure is considered success, and success is considered failure
 - *equal*: the result of the comparison is used without any transformation

### file ###
Specifies a portion of the name of an existing file to look for before the extractor will be run.

**Values:** A string containing part of the file name

### fileOrigin ###
The location in which to look for the file.

**Default value**: *dataset*

**Values:**

 - *dataset*: search the dataset file names
 - *triggering*: use the triggering file name

### mandatory ###
Indicate whether or not the trigger needs to be satisfied before the extractor can be run.

**Default value**: *true*

**Values:**

 - *true*: the condition must be satisfied for the extractor to be run
 - *false*: the extractor can be run even if the condition fails

### match ###
Portion of a string that needs to be an exact match for the conparison to succeed.

For *file* values, this only applies to the name of the file and not the path. 

**Default value**: *exact*

**Values:**

 - *exact*: the entire string must match exactly
 - *left*: the left portion of the string must match
 - *right*: the right portion of the string must match

### metadata ###
Checks if the metadata contains the string as a top level key.

**Values:** The name of the key to look for in the metadata

### opts ###
An array of optional parameters that are passed to the check.

**Values:** An array of strings to pass

### replace ###
Replaces portions of a string with another string.

**Values:** An array of dictionaries containing key/value pairs of search string and replacement string.

### sensor ###
Specifies a sensor-based file check.

**Values:** The name of the sensor used to generate the file name

### version ###
A check for a specific extractor version. Can be used to customize the Extractor JSON to specific versions of extractors

**Values:** The version to check the extractor against. 

## Workflow User JSON - **DRAFT** <a name="users">
-------------------
The definition for a single workflow is a JSON element containing an array of independent steps. This section defines the JSON that can be used for each step of a workflow.

The following code represents different key/value pairs for the workflow JSON. See below for definitions of keys and possible values. 

    {
        "name" : "My Workflow",
        "extractors" : [
            {
                "extractor" : "terra.stereo-rgb.bin2tif",
                "target_version": "2.1",
                "canSkip" : "False"
            }, {
                "extractor" : "terra.plotclipper",
                "canSkip" : "False",
                "follows": "terra.stereo-rgb.bin2tif"
            }, {
                "extractor" : "terra.geotiff.fieldmosaic",
                "canSkip" : "False",
                "follows": "terra.stereo-rgb.bin2tif"
                "version": "1.4"
            }
        ]
    }

The entry into a workflow can occur along any point of the workflow. If the conditions for that point are met, the workflow starts from that point. If a workflow is not entered at the beginning, it's not required that the steps previous to the entry point were run.

### Major Keys <a name="us_major_keys"/>
The keys that define the top level of a workflow are Major Keys.

#### name ####
A unique name for the workflow for that user.

**Values:** A string that represents the workflow

#### extractors ####
Keyword indicating the start of the extractor array that makes up the workflow.

**Values:** An array of objects defining the workflow.

### Extractor Keys <a name="us_extractor_keys"/>
Each extractor in the workflow will have a set of keys identifying the extractor and some conditional configurations.

#### extractor ####
The name of the extractor to run

**Values:** The name of a valid extractor

#### canSkip ####
Indicates if it's OK to skip this extractor if conditions prevent the extractor from running.

If set to *true* and the extractor is part of a group of downstream extractors, more than one attempt may be made to run the extractor while other extractors are running.

**Values:**

 - *true*: The extractor can be skipped if it can't execute when it's time for it to run
 - *false*: The extractor must be run for the workflow to continue

#### follows ####
The name of an extractor that's the parent in the workflow.

Speciyfing this key will "break" the default workflow path by inserting these entries directly after their parents. Un-follow-ing extractors, representing the default workflow, will then resume after the follow-ed extractors have completed running.

Any extractor can only follow one parent extractor. There isn't a limit on how many extractors can chain off a parent extractor. For example, `terra.stereo-rgb.bin2tif <- terra.plotclipper <- terra.geotiff.fieldmosaic <- etc`.

It's possible to specify multiple downstream extractors to follow the same parent. All downstream extractors that cannot be skipped must successfully complete before the workflow can advance. Refer to *canSkip* above for additional information.

#### version ####
Specifies the version of an extractor that must be run. If that extractor is not available, the workflow will error and stop execution.

