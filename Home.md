# Functions

There are 4 functions in the code but you have to use the last function only. 

* `rpage` : Read a page
* `proc` : Chunk the raw data read for a single page in rows and columns
* `pulltab`: Combine the chunked data into a data table (rectangular shape
* `getpages`: Take an integer array as input and call the above three functions in a loop to generate the final merged table for all pages.
_Note: The output of first is piped to the second and then output of second is piped to the third._

As an example

`getpages(20:29,rows = 10,5,fname = "shivan02.txt") -> x1`

This will scrape pages 20 to 29 (of the Darpan webpage of Niti Aayog website) and write to a file named `shivani02.txt`. And also in parallel return the data.table that is saved to variable `x1`.

You can visualise the data.table in Rstudio by the command
`View(x1)`

If you see the table has correctly captured the rows and columns, by way of a few sample checks, you can execute on a larger set of pages.
Remember, as you increase the number of pages, the time taken will increase and if the command fails the work is lost. So it is better to slowly increase the number of pages, as the confidence increases. 





