Monograph processing steps include the following:
* [Merge EPUB Resource Caption and Alternative Text with Resource Metadata](https://github.com/mlibrary/winterberry/wiki/Merge-EPUB-Resource-Caption-and-Alternative-Text-with-Resource-Metadata).
* [Import Resources and Associated Metadata to Monograph](https://github.com/mlibrary/winterberry/wiki/Import-Resources-and-Associated-Metadata-to-Monograph).
* [Process EPUB Resource References](https://github.com/mlibrary/winterberry/wiki/Process-EPUB-Resource-References).
* Update Monograph EPUB.

The steps above invoke project scripts that require the directory path for the specific publisher monographs that exist on the [University of Michigan Library](https://www.fulcrum.org) Fulcrum publishing platform. Currently, the publisher monograph directories reside on the shared drive:

**FULCRUM_DRIVE**=//Sharedgroups/Information Management/Fulcrum

Below is a list of relative directories that contain monograph files for specific publisher sites:
* [University of Michigan Press](https://www.fulcrum.org/michigan) - **${FULCRUM_DRIVE}/UMP**

The publisher site directory can be specified to the project scripts by either:
* using the `-p` command line option, or
* setting the current working directory to be the publisher site directory. 
