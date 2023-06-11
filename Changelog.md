# Peraines Mouth Wash (Peraines Mundwasser - Version 5)

* Added "Fall damage" in the energies pane. Open the details about life and other energies and open the dialog.
* Extra page to list all the **heroe's belongings**.
   * Sums up weight and the value of the character's assets.
* A dialogue that allows setting combat modifiers: you can specify the situation like enemy size or visibility. FE will use these settings to compute the proper bonus/penalty.
* Added floating holidays.
* The bazaar now explains the value of the money you spend.
* Added movement.
* FateExplorer not only indicates now which of the special abilities and (dis-)advantages it knows about. It tells you which of them it automatically factors in without the need to set any modifiers or other corrections.
* Support for special abilities and (dis-)advantages
   * Catch Blade (Klingenfänger),
   * Nimble (Flink),
   * (dis-) advantages de-/increased toughness/spirit,
   * and more.
* Display the number of allowed modifications for magic and karma skills.
* Botches and criticals: FateExplorer now praises heroes for a critical and insults them for a botch.
* Optimised the skill list incl some performance improvements.
* Show reload time for ranged weapons.
* Distinguish check results with a larger set of icons.

Fixes:
* Added more details about holidays.
* Users can load a character without switching to another page.
* Many ranged weapons are now considered as two-handed weapons. That means you cannot carry an extra weapon while you carry one of them.
* Fix: Mada phases were one day off.
* Fixed a rounding error when computing spirit or toughness.
* Fixed rounding error when computing AT/PA values.
* Some performance improvements.


# Phexens Sneeze Stimulus (Phexens Niesreiz - Version 4)

* Added a calendar showing 
   * the current date,
   * day of the week,
   * season,
   * moon phase
   * holidays
* Added the age of the character (requires the date of birth being set in a readable format)
* The travel purse helps you track the money you are carrying.
* Routine skill checks.
* Support of "Combat Style Special Abilities" Hruruzat.
* Improvised weapons.
* FE stores data locally so that you can pick up where you left off once you have loaded a character.
* Most of all: moved Fate Explorer from Shiny to Blazor.