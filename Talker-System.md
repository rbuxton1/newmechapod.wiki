# "Talker"
To make mechapod easier for me to write I abstracted the shit-posting algorithms into a class called Talker which takes care of all the dirty work for me. The Talker system is simple enough in that it only requires a couple text files to be able to work.
## Templates
Templates in the Talker system are the foundation of everything else. They are simple strings with keywords in them that will be replaced with the appropriate values on creation. These keywords are as follows:
* "!n" will be replaced with a random noun from the "nouns.txt" file.
* "!v" will be replaced with a random verb from the "verbs.txt" file.
* "!adj" will be replaced with a random adjective from the "adjs.txt" file.
* "!adv" will be replaced with a random adverb from the "advs.txt" file.
* "!#" will pick a random number from 0 to INTEGER.MAX_VALUE.
* "!%" will pick a random percentage.

Knowing this, we can now create an example template for mechapod. Either by entering ``[PREFIX] add template begone !n`` into a channel on a server that your mechapod instance is connected to or by simply entering ``begone !n`` into the ``templates.txt`` one can easily add new data into the Talker system. NOTE: using the Discord method is recommended because it causes a reload of all the data in the affected file into memory where as doing it through the file system requires the instance be restarted.

## Time to get creative!
The best part about this system is how it lends itself to making jokes out of ordinary sentences. Try your luck, once you get a couple good templates mixed in there everyone will be on the edge of their seat waiting to see what will come out of the funny little robot next!