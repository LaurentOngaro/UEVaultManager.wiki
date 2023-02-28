PLEASE NOTE this WIKI content is extracted from the readme.md file of the project. 
Some informations could be slightly outdated because the readme file is more often updated during the development process.

***

# UEVaultManager

## A free and open-source Epic Games Assets Manager for Unreal Engine

_An Epic Launcher Asset management alternative available on all Platforms_

UEVaultManager is an open-source assets manager that can list assets and their data from the Epic Games Marketplace.
It's developed Python, so it can run on any platform that support this language.

Its main purpose is to list the assets (with or without user login), filter (optional) and save the list into a file that can be reused later as a
data source (for instance in an Excel sheet).

In future versions, this application will also offer a GUI, and will be able to read directly the result file, display and edit the assets list.

Please read the [config file](#config-file) and [cli usage](#usage) sections before creating an issue to avoid invalid issu reports.

### Notes: 

UEVaultManager is currently a CLI (command-line interface) application without a graphical user interface (GUI),
it has to be run from a terminal (e.g. a Linux Shell, a PowerShell or a Dos Console)

If you find a problem with this app, please note that it's a free app, and it 's made on my spare time. 
So be patient and comprehensive, you can try to solve it by your own means if possible.

If you're stuck, you can [create an issue on GitHub](https://github.com/LaurentOngaro/UEVaultManager/issues/new/choose), so I'll be aware of, and I'll try to fix it, as quick as I can.

_**All bug reports, PR, ideas, improvement suggestions, code correction... are welcome !**_

Released under [GNU General Public License v3.0](https://github.com/LaurentOngaro/UEVaultManager/blob/UEVaultManager/LICENSE)

**THIS TOOL IS PROVIDED AS IT IS. NO WARRANTY . AND, PLEASE, NO COMPLAIN . THANKS**

### Implemented Features:

- Authenticating with Epic's service
- Listing and getting data about assets
  - all the metadata that were already downloaded before by legendary: name, title, id, description, UE versions...
  - extras data grabbed from the marketplace page of an asset : price, review, purchased or not...
- Using a cache system to avoid getting data using API calls and web scrapping each time the app is run. The delay of cache conservation can
  be set in the configuration file
- Filtering the asset list by category before their listing (via the -fc | --filter-category optional arguments)
- Saving the resulting list in a csv or a json file (via the -o | --output optional arguments)
- Adding (and saving) comments, personal note... on each asset (NO GUI yet, must be done directly in the result files)
- Saving the metadata and the extras data in individual json files (one for each asset) in sub-folders of the config folder
- Persisting user data for each asset (see the [Output file](#the-output-file) section below)

### Planned Features

- Simple GUI for managing assets (WIP)
- editing all the assets data using a GUI (WIP)
- Install and download assets into Unreal VaultCache or projects folders

### Special thanks

At its start, this code was mainly a lighter and improved version of the [Legendary](https://github.com/derrod/legendary) tool code base, with some addition regarding the listing
and the management of unreal engine marketplace assets.
So Thanks to the Legendary team for the fantastic work on their tool !!

Till now, without it and its server REST API, This app won't be able to use the Epic API, specially the authentication part.
