<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Meeting re SBS Braille tables](#meeting-re-sbs-braille-tables)
    - [Agenda](#agenda)
    - [Notes](#notes)
        - [accents](#accents)
        - [capsign](#capsign)
            - [begendcaps](#begendcaps)
        - [core6](#core6)
        - [core](#core)
        - [g1-core](#g1-core)
        - [letsign](#letsign)
        - [numsign](#numsign)
        - [wordsplit](#wordsplit)
        - [special.cti](#specialcti)
        - [special.mod](#specialmod)
        - [whitespace](#whitespace)
        - [Other?](#other)
    - [Tasks](#tasks)

<!-- markdown-toc end -->

# Meeting re SBS Braille tables
2021-01-19

## Agenda

-   sbs braille tables
-   Other?

## Notes

CW, MK and CE had a meeting on 2021-01-19 to pass the maintenance of
the SBS Braille tables from CW over to MK and CE.

We went trough the existing tables and discussed their purpose:

### accents

see [sbs-de-accents.mod](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-de-accents.mod), [sbs-de-accents-ch.mod](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-de-accents-ch.mod),
[sbs-de-accents-reduced.cti](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-de-accents-reduced.mod) and [sbs-de-accents.cti](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-de-accents.cti)

-   reduced
-   extended


### capsign

see [sbs-de-capsign.mod](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-de-capsign.mod) and [sbs-de-capsign-fake.mod](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-de-capsign-fake.mod)

-   used in v-form and abbrev
-   otherwise all lowercase
-   alternatively send all lowercase to liblouis


#### begendcaps

see [sbs-de-begendcaps.mod](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-de-begendcaps.mod)

-   probably not needed


### core6

see [sbs-de-core6.cti](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-de-core6.cti)

-   character definitions
-   apo as both punctuation and lowercase
    -   so we can have apo as part of a word


### core

see [sbs-de-core.mod](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-de-core.mod)

-   many of the corrects could use classes (like `puncAfterOrdinal`).
    They don't due to some historical constraint that might not be there
    anymore


### g1-core

see [sbs-de-g1-core.mod](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-de-g1-core.mod)

-   `nocross midendword ie 346`


### letsign

see [sbs-de-letsign.mod](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-de-letsign.mod)

-   letsign is used to define the letter indicator, i.e. what follows is
    a letter not a contraction


### numsign

see [sbs-numsign.mod](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-numsign.mod)

-   for dates you do not want a num sign for the month
-   hence tables w/o the numsign
-   also for foo<sup>3</sup> where the number is downshifted


### wordsplit

see [sbs-wordsplit.dis](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-wordsplit.dis)

-   needed for dict
-   show neutral accents (neither full nor reduced)


### special.cti

see [sbs-special.cti](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-special.cti)

-   are all the trennmarken still used?
    -   not all of them

### special.mod

see [sbs-special.mod](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-special.mod)

-   clean out special markers, virtual dots, etc


### whitespace

see [sbs-whitespace.mod](https://github.com/sbsdev/sbs-braille-tables/blob/master/tables/sbs-whitespace.mod)

-   why is it not integrated?
-   is this needed?
-   could be integrated in the core but that one is not used for dates
    -   Why?
    -   CW doesn't understand
    -   maybe historical reasons


### Other?


## Tasks

-   [ ] show how to use `lou_maketable`
-   [X] dump of global dict
-   [ ] run `lou_maketable`
-   [ ] upgrade to modern liblouis (see https://github.com/sbsdev/sbs-braille-tables/projects/1)
-   [X] needs tools on laptop
-   [X] install louis 3.10 on laptop
    -   bis 26.1.
-   [X] send mail re testing

