The currency manager module is the right tool to define a list of currencies and define currency rates.


## CMS Interface

The default page of the currency manager is the list of the defined currencies.

New currencies can be added and the existing ones can be modified.

A active/inactive state can be used to separate all currencies from the currencies that will be used by the application.


![Currency manager](http://appsweb.ro/github_wiki/currency_interface.png)


The module can be configured to use BNR exchange rates service.

In this case, the module needs to have a automatic handler of the daily currency updates from the BNR website.

A developed tool is ready to be used to pull daily the ratings. 

A cron job must be configured with the daily frequency and this server URL:
"/bnr_jobs/store_current_rates"