The countries and regions manager allows management of countries and regions called subdivisions.

Countries can be grouped on continents as natural. The continents list is static and probably it will remain static for the next 200 millions years or until new tectonic changes may occur. 

The countries module purpose is to have/manage/translate a list of countries and regions.

The countries can be a particular list that will be used by the application.

The module contains a integration with geonames.org in case an import of all countries is needed.

## CMS Interface

The default page of the Country manager module is the list of the countries defined in the database.

Countries can be added one by one in case a specific list of countries is needed or to import a list of countries from the available geonames.org integration.

![Country manager](http://appsweb.ro/github_wiki/country_interface.png)

A country is described of the following information:
* Continent
* Country name
* ISO Code
* Capital
* Population
* Surface
* list of subdivisions

A country can be translated in all the available language packages of the application.

### Geonames.org integration
The entire list of countries can be imported if needed.
A "Import countries" button is visible in the header menu of the module. 
** It will override the database of countries and regions when used. **

This module will import the countries list with primary data and translations for each of the active language packages in the application database.

Each country has a button for Subdivisions. If any subdivisions are found, the button will trigger the display of the country subdivisions in a dialog popup.

If no subdivisions are found for a country, the click will trigger the import of these subdivisions from Geo Names database.

![Country manager](http://appsweb.ro/github_wiki/country_import.png)