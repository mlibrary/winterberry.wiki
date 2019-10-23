Monograph processing steps include the following:
* [Merge EPUB Resource Caption and Alternative Text with Resource Metadata](https://github.com/mlibrary/winterberry/wiki/Merge-EPUB-Resource-Caption-and-Alternative-Text-with-Resource-Metadata).
* [Import Resources and Associated Metadata to Monograph](https://github.com/mlibrary/winterberry/wiki/Import-Resources-and-Associated-Metadata-to-Monograph).
* Process EPUB Resource References.
* Update Monograph EPUB.

The steps above refer to project scripts that require the location of monograph files that exist on the [University of Michigan Library](https://www.fulcrum.org) Fulcrum publishing platform. Currently, these files can be found on the library shared drive:

**FULCRUM_DRIVE**=//Sharedgroups/Information Management/Fulcrum

Below is a list of relative directories that contain monograph for specific publisher sites:
* [University of Michigan Press](https://www.fulcrum.org/michigan) - **${FULCRUM_DRIVE}/UMP**

The location of specific publisher monograph files can be specified to the project scripts either:
* with the environment variable **WINTERBERRY_FULCRUM_UMP_DIR**, or
* specified using the `-s` command line option, or
* the current working directory.
