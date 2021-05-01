__Fork__ is a part of [Utensil](https://www.github.com/Finxx1/utensil/wiki). It is a command line tool that analyses C-Style code and finds lines without an ending character. The program will make mistakes with comments unless they end with a semicolon.

# Usage
> utensil fork [FileName]
# Detection method
Fork first reads the file's data into an array. Then the array is transformed into a 2D array. Fork will then loop over all the lines and see if the line ends with any of these four characters: `>;{}`.