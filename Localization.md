# Localization
Localization gives the author of scripts the ability to create language packs for their script. Say you have an animal that's called a "fox" in english, but it's called a "Fuchs" in german. Well Localization allows the script the ability to show "fox" to english speakers, and "Fuchs" to German speakers.

## Command Format 
		
`UltimaPHP::localization(<file>, <lang>, <id>, [array(<argument 1>, <argument 2>, <argument 3>, ...)])`
		
		Command Arguments:
		
		$file is the base file name the localization is in.
		$lang is the three character abbreviation of the language.
		$id is the id of the localization
		The fourth unstated variable is called "Arguments" this 
		should be an array of arguments, if it is not, it will 
		automatically be converted to an array.
Example

`UltimaPHP::localization("scripts/cheese", [clients array][client]->language, 0, array("cheddar", "blue", "feta", "gouda", "mozzarella"))` (I don't know what the clients array is just yet, I'll figure that out later.)

Let say we have a language pack in the scripts folder named "cheese" with the extension "enu". And on line 0 the file has "We eat %1%, %4%, %3%, %2%, and %0% cheeses."

The resulting output would be a string that says "We eat blue, mozzarella, gouda, feta, and cheddar cheeses."
Since this string is a returned value it can be stored or passed on to another function for further processing. For the purposes of this tutorial we will save it to a variable like this...


`$string=UltimaPHP::localization("scripts/cheese", $client->language, 0, array("cheddar", "blue", "feta", "gouda", "mozzarella"))`

		
## Language Pack
In order to work, the author of a script must create language packs. This is easy to achieve. Create a file with what ever name you want, you will use this name again. Then attach ".deu" for German, or what ever three letter code associated with the language you want to use, on the end of the file name. Next enter the text you wish to use in the file. %0%, %1%, %3%, ect are arguments that the localization command will replace with arguments.
The file should look something like this...

>La commande n'a pas été reçue .<br>n'existe pas cette commande.<br>Vous n'avez pas le droit de le faire.<br>%0% est indéfini.

Our example comes from the french version of the ClientMessages language pack. Most of them do not have arguments, but that last line does. In this case %0% gets replaced with whatever someone tried to add to the game that doesn't actually exist.