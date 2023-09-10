As minecraft resource pack only supports a-z0-9/._- character in path of location, we have to design a way to make the midi file name shown in the score more readable.

* only a-z0-9/._- character is allowed
* use '_' to replace ' '
* use "\_\_0\_\_" to replace '~'
* use "\_\_1\_\_" to replace '''
* use "\_\_2\_\_" to replace '"'
* use at most 2 -- to split name, author and section
* each string will be capitalized automatically according to general title capitalization rules
* you may use subfolder to group midi files

e.g. assets/romantictp/midi/teacon2023/east/akutagawa_ryuunosuke__1__s___2__kappa__2_____0___candid_friend--zun--piano.mid\r\n
->Akutagawa Ryuunosuke's "kappa" ~ Candid Friend\r\n
  Author: Zun\r\n
  Group: teacon2023/east\r\n
  Section: Piano