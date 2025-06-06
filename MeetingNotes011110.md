# January 11, 2010

The TLC will meet by teleconference on January 11, 2010 at 2:45 PM EST. To join the teleconference, call 877-421-0038 and use passcode 2646852 (COINTLC). 

## Agenda

1. A simplified introduction to submissions. Please see: https://projects.coin-or.org/CoinTLC/wiki/GuidelinesForProspecitveProjectManagers. I'd like to move that a link to this page be sent as a response to new submissions.
2. CoinAll 1.4
3. CoinBazaar update
4. Progress on nightly testing summaries with Hudson: [Hudson test server](https://software.sandia.gov/hudson/)
   * See [here](TEST-cbc.xml) for an example for the XML test results file that is recognized by Hudson.
5. Update on [efforts related to build system](BuildSystemUsingPkgConfig)

## Notes

1. Leo has undertaken to develop a simplified introduction to submissions. There was a lengthy discussion on the things that are unclear in the current procedures and it was decided that the TLC should undertake to update all of the existing guidelines, including the [contributions page](http://www.coin-or.org/contributions.html) on www.coin-or.org and possibly the project management policy and procedures as well. The starting point will be to copy the existing pages from www.coin-or.org to the TLC wiki and edit them there.
2. CoinAll stable version 1.4 had been created. [CoinAll](CoinAll) 1.4 will not include the new capabilities in the build system (i.e., using pkf-config, etc.). These will be out off until version 1.5.
3. The [CoinBazaar](https://projects.coin-or.org/CoinBazaar) is now up and running. It has not yet been announced and still needs an XML file. Ted promised to post instructions on how to update a project's XML file.
4. Bill and Matt are still working on getting Hudson up and running on the COIN-OR server.
5. Stefan now has the changes with pkg-config working with CoinUtils and Clp. The option to build using the old style without the presence of pkg-config is also now implemented. Next will be to try to convert Osi and to then make our way further up the project hierarchy.

Respectfully submitted,

Ted Ralphs, TLC Chair

 