## Command line arguments
JpegByDate runs through the console by default. The following arguments can be set:

> __Example input:__ JpegByDate.exe -d ????-??-17 -r -f Pictures\*.\* -p c:\tmp -c

__-c__

    Display full path and name instead of just the simple name

__-d__ *YYYY-MM-DD*

    Set the date to filter the pictures
    Allowed are digits and ? as a wildcard

__-e__ *file*

    Stores EXIF parameters in specified file (comma-separated)
    File will be overwritten if it already exists

__-E__ *file*

    Stores EXIF parameters in specified file (semicolon-separated)
    File will be overwritten if it already exists

__-f__ *filepattern*

    Specify a pattern to filter filenames
    Use charcters or * (general wildcard) or ? (single character wildcard)

__-h__

    Display this help text

__-p__ *path*

    Specifiy a path to search for pictures (absolute or relative)

__-r__

    Enable recursive directory search

__-t__ *HH:MM:SS*

    Set the time to filter the pictures
    Allowed are digits and ? as a wildcard

__--minSize=__*number*

    Specify the minimum picture filesize

__--maxSize=__*number*

    Specify the maximum picture filesize

__--minWidth=__*number*

    Specify the minimum picture width

__--maxWidth=__*number*

    Specify the maximum picture width

__--minHeight=__*number*

    Specify the minimum picture height

__--maxHeight=__*number*

    Specify the maximum picture height

__--startDate=__*YYYY-MM-DD*

    Set the starting date to filter the pictures
    Allowed are only digits

__--finDate=__*YYYY-MM-DD*

    Set the finishing date to filter the pictures
    Allowed are only digits

__--startTime=__*HH:MM:SS*

    Set the starting time to filter the pictures
    Allowed are only digits

__--finTime=__*HH:MM:SS*

    Set the finishing time to filter the pictures
    Allowed are only digits

__--fileRegex=__*regex*

    Specify a pattern to filter filenames
    Use standard regular expression syntax to set the filter

__--rename__

    Renames all matching pictures. New filename will be YYYY-MM-DD-HH-MM-SS.EXT

__--debug__

    Displays debug information for parameters and pictures