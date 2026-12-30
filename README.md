# library-analytic-dashboards
api fetches analytic data from Alma or Primo, parses and displays data in graphs using google chart library


I was looking at developing analytic dashboards for public view. This project is based on the following orginal coding from ex libris developer network. 

This project was based on the code from Guy's project in the EX L developer network. 
Guy's OG project Library Analytics via Google Charts and Alma Analytics API:
https://developers.exlibrisgroup.com/blog/library-analytics-via-google-charts-and-alma-analytics-api/

Further updates from Weisman's blog post:
https://developers.exlibrisgroup.com/blog/alma-analytics-data-in-a-google-chart/

Kortick has a development project as well:
https://developers.exlibrisgroup.com/blog/using-google-developers-charts-to-create-a-pie-chart-and-bar-graph-with-alma-analytics-and-apis/

You will need to create an API read key at, this is free from Ex Libris:
https://developers.exlibrisgroup.com/manage/keys/

Over at Google Chart Library and API at:
https://developers.google.com/chart

You will be able to get all the wonderful documentation of the charts and graphs.

I would recommend ARC API REST Client for testing the api urls to the analytic reports:
https://install.advancedrestclient.com/

This will also enable the displaying for what columns are holding what type of information. This helped a lot in referencing the columns in the loading and parsing of the data. 

I cleaned up the files and also added notes to top-10-by-major.html. These notes should be the same accross all the files but I am lazy.

databases-and-search-totals.html uses the json-data-file -> nwccustats.json. This is a simple format json xml file that I have manually updated with stats from the nwccu and later the acrl/iped reports. 

removed apikey to load from env server side file due to increasing levels of AI hacking across the web. Usage of the reading of the API was increasing every day by a couple thousand, was unusually activity. Even though it was only reading, any exposed API Key for AI to get would be more dangerous. Not sure if the code will work to load the key in the header from the env file since I no longer have an active ex libris environment to test in and no longer work with their systems. 
