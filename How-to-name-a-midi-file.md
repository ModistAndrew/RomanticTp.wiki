As minecraft resource pack only supports a-z0-9/._- character in path of location, we have to design a way to make the midi file name shown in the score more readable.

* only a-z0-9/._- character is allowed
* use '_' to replace ' '
* use "-ooo-" to present an octal ASCII
* use at most 2 -- to split name, author and section
* each string will be capitalized automatically according to general title capitalization rules
* you may use subfolder to group midi files

e.g.
> midi/teacon2023/east/akutagawa_ryuunosuke-047-s_-042-kappa-042-_-176-_candid_friend--zun--piano.mid

->

> Akutagawa Ryuunosuke's "kappa" ~ Candid Friend\
Author: Zun\
Group: teacon2023/east\
Section: Piano