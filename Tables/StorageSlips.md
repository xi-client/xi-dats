# Storage slips

Each Porter Moogle storage slip can hold the items listed below. The lists are script data in the zone event files; [ZoneEvents](../Formats/ZoneEvents.md#storage-slip-table) describes where they are and how the client reads them.

All 18 Porter Moogle event files contain the same table. Item names are the English names from the item files (file IDs 73 to 77 and 55667 to 55671). To read these lists from the event files, use the [extraction example](../Formats/ZoneEvents.md#extracting-the-table), with its [assumptions](../Formats/ZoneEvents.md#assumptions) and [validation](../Formats/ZoneEvents.md#validation).

`Entry` is the entry index `k` in the slip's 192-entry list. The client shows entry `k` for bit `k`: bit `k & 31` of event number `k >> 5`, which is bit `k & 7` of byte `k >> 3` when the six event numbers are read as 24 little-endian bytes. Entry `k` keeps its position, including empty slots, and is read only when bit `k` is set ([entry-to-bit mapping](../Formats/ZoneEvents.md#proven-mapping)). When the player picks an item, the client sends its 0-based ordinal among the set bits in bit order (`(page - 1) * 16 + row - 1`), not `k`. Entries not listed are empty (value 0); the Porter Moogle script skips them. The `Item ID` of each slip comes from the Porter Moogle block's own table of slip items.

| Slip | Item ID | Items | Holds |
|---|---|---|---|
| [Storage Slip 01](#slip-01) | 29312 | 168 | Salvage, Nyzul Isle, Einherjar, or Assault equipment |
| [Storage Slip 02](#slip-02) | 29313 | 155 | Abjuration, Tu'Lia, Lumoria, Limbus, or Unity equipment |
| [Storage Slip 03](#slip-03) | 29314 | 152 | Campaign, Zeni, Voidwatch, Abyssea, The Voracious Resurgence, or high quality item level 119 equipment |
| [Storage Slip 04](#slip-04) | 29315 | 138 | Artifact equipment |
| [Storage Slip 05](#slip-05) | 29316 | 105 | Artifact +1 equipment |
| [Storage Slip 06](#slip-06) | 29317 | 120 | Relic equipment |
| [Storage Slip 07](#slip-07) | 29318 | 100 | Relic +1 equipment |
| [Storage Slip 08](#slip-08) | 29319 | 160 | Empyrean Armor |
| [Storage Slip 09](#slip-09) | 29320 | 100 | Empyrean +1 Armor |
| [Storage Slip 10](#slip-10) | 29321 | 100 | Empyrean +2 Armor |
| [Storage Slip 11](#slip-11) | 29322 | 192 | scenario reward equipment |
| [Storage Slip 12](#slip-12) | 29323 | 100 | damaged Relic armor |
| [Storage Slip 13](#slip-13) | 29324 | 100 | Relic +2 armor |
| [Storage Slip 14](#slip-14) | 29325 | 125 | Salvage II, Nyzul Isle II, Einherjar II, or Domain Invasion armor |
| [Storage Slip 15](#slip-15) | 29326 | 105 | Item Level 109 Artifact equipment |
| [Storage Slip 16](#slip-16) | 29327 | 115 | Item Level 119 Artifact equipment |
| [Storage Slip 17](#slip-17) | 29328 | 110 | Item Level 109 Relic equipment |
| [Storage Slip 18](#slip-18) | 29329 | 110 | Item Level 119 Relic equipment |
| [Storage Slip 19](#slip-19) | 29330 | 192 | scenario reward II equipment |
| [Storage Slip 20](#slip-20) | 29331 | 110 | Item Level 109 Empyrean equipment |
| [Storage Slip 21](#slip-21) | 29332 | 110 | Item Level 119 Empyrean equipment |
| [Storage Slip 22](#slip-22) | 29333 | 192 | scenario reward III equipment |
| [Storage Slip 23](#slip-23) | 29334 | 177 | Ambuscade equipment |
| [Storage Slip 24](#slip-24) | 29335 | 115 | item level 119 +2 artifact equipment |
| [Storage Slip 25](#slip-25) | 29336 | 115 | item level 119 +3 artifact equipment |
| [Storage Slip 26](#slip-26) | 29337 | 110 | item level 119 +2 relic equipment |
| [Storage Slip 27](#slip-27) | 29338 | 110 | item level 119 +3 relic equipment |
| [Storage Slip 28](#slip-28) | 29339 | 71 | Ambuscade II equipment |
| [Storage Slip 29](#slip-29) | 29340 | 110 | item level 119 +2 empyrean equipment |
| [Storage Slip 30](#slip-30) | 29341 | 110 | item level 119 +3 empyrean equipment |
| [Storage Slip 31](#slip-31) | 29342 | 91 | scenario reward IV equipment |
| [Storage Slip 32](#slip-32) | 29343 | 115 | item level 119 +4 artifact equipment |
| [Storage Slip 33](#slip-33) | 29344 | 110 | item level 119 +4 relic equipment |

## Slip 01

Storage Slip 01, item ID 29312, 168 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 16084 | Ares' Mask |
| 1 | 14546 | Ares' Cuirass |
| 2 | 14961 | Ares' Gauntlets |
| 3 | 15625 | Ares' Flanchard |
| 4 | 15711 | Ares' Sollerets |
| 5 | 16085 | Enyo's Mask |
| 6 | 14547 | Enyo's Brstplate |
| 7 | 14962 | Enyo's Gauntlets |
| 8 | 15626 | Enyo's Cuisses |
| 9 | 15712 | Enyo's Leggings |
| 10 | 16086 | Phobos's Mask |
| 11 | 14548 | Phobos's Cuirass |
| 12 | 14963 | Phobos's Gnt. |
| 13 | 15627 | Phobos's Cuisses |
| 14 | 15713 | Phobos's Sabat. |
| 15 | 16087 | Deimos's Mask |
| 16 | 14549 | Deimos's Cuirass |
| 17 | 14964 | Deimos's Gnt. |
| 18 | 15628 | Deimos's Cuisses |
| 19 | 15714 | Deimos's Leggings |
| 20 | 16088 | Skadi's Visor |
| 21 | 14550 | Skadi's Cuirie |
| 22 | 14965 | Skadi's Bazubands |
| 23 | 15629 | Skadi's Chausses |
| 24 | 15715 | Skadi's Jambeaux |
| 25 | 16089 | Njord's Mask |
| 26 | 14551 | Njord's Jerkin |
| 27 | 14966 | Njord's Gloves |
| 28 | 15630 | Njord's Trousers |
| 29 | 15716 | Njord's Ledelsens |
| 30 | 16090 | Freyr's Mask |
| 31 | 14552 | Freyr's Jerkin |
| 32 | 14967 | Freyr's Gloves |
| 33 | 15631 | Freyr's Trousers |
| 34 | 15717 | Freyr's Ledelsens |
| 35 | 16091 | Freya's Mask |
| 36 | 14553 | Freya's Jerkin |
| 37 | 14968 | Freya's Gloves |
| 38 | 15632 | Freya's Trousers |
| 39 | 15718 | Freya's Ledelsens |
| 40 | 16092 | Usukane Somen |
| 41 | 14554 | Usukane Haramaki |
| 42 | 14969 | Usukane Gote |
| 43 | 15633 | Usukane Hizayoroi |
| 44 | 15719 | Usukane Sune-Ate |
| 45 | 16093 | H.kazu Hachimaki |
| 46 | 14555 | Hoshikazu Gi |
| 47 | 14970 | Hoshikazu Tekko |
| 48 | 15634 | Hoshikazu Hakama |
| 49 | 15720 | H.kazu Kyahan |
| 50 | 16094 | T.kazu Jinpachi |
| 51 | 14556 | Tsukikazu Togi |
| 52 | 14971 | Tsukikazu Gote |
| 53 | 15635 | Tsukikazu Haidate |
| 54 | 15721 | T.kazu Sune-Ate |
| 55 | 16095 | Hikazu Kabuto |
| 56 | 14557 | Hikazu Hara-Ate |
| 57 | 14972 | Hikazu Gote |
| 58 | 15636 | Hikazu Hakama |
| 59 | 15722 | Hikazu Sune-Ate |
| 60 | 16096 | Marduk's Tiara |
| 61 | 14558 | Marduk's Jubbah |
| 62 | 14973 | Marduk's Dastanas |
| 63 | 15637 | Marduk's Shalwar |
| 64 | 15723 | Marduk's Crackows |
| 65 | 16097 | Anu's Tiara |
| 66 | 14559 | Anu's Doublet |
| 67 | 14974 | Anu's Gages |
| 68 | 15638 | Anu's Brais |
| 69 | 15724 | Anu's Gaiters |
| 70 | 16098 | Ea's Tiara |
| 71 | 14560 | Ea's Doublet |
| 72 | 14975 | Ea's Dastanas |
| 73 | 15639 | Ea's Brais |
| 74 | 15725 | Ea's Crackows |
| 75 | 16099 | Enlil's Tiara |
| 76 | 14561 | Enlil's Gambison |
| 77 | 14976 | Enlil's Kolluks |
| 78 | 15640 | Enlil's Brayettes |
| 79 | 15726 | Enlil's Crackows |
| 80 | 16100 | Morrigan's Coron. |
| 81 | 14562 | Morrigan's Robe |
| 82 | 14977 | Morrigan's Cuffs |
| 83 | 15641 | Morrigan's Slops |
| 84 | 15727 | Morrigan's Pgch. |
| 85 | 16101 | Nemain's Crown |
| 86 | 14563 | Nemain's Robe |
| 87 | 14978 | Nemain's Cuffs |
| 88 | 15642 | Nemain's Slops |
| 89 | 15728 | Nemain's Sabots |
| 90 | 16102 | Bodb's Crown |
| 91 | 14564 | Bodb's Robe |
| 92 | 14979 | Bodb's Cuffs |
| 93 | 15643 | Bodb's Slops |
| 94 | 15729 | Bodb's Pigaches |
| 95 | 16103 | Macha's Crown |
| 96 | 14565 | Macha's Coat |
| 97 | 14980 | Macha's Cuffs |
| 98 | 15644 | Macha's Slops |
| 99 | 15730 | Macha's Pigaches |
| 100 | 16106 | Askar Zucchetto |
| 101 | 14568 | Askar Korazin |
| 102 | 14983 | Askar Manopolas |
| 103 | 15647 | Askar Dirs |
| 104 | 15733 | Askar Gambieras |
| 105 | 16107 | Denali Bonnet |
| 106 | 14569 | Denali Jacket |
| 107 | 14984 | Denali Wristbands |
| 108 | 15648 | Denali Kecks |
| 109 | 15734 | Denali Gamashes |
| 110 | 16108 | Goliard Chapeau |
| 111 | 14570 | Goliard Saio |
| 112 | 14985 | Goliard Cuffs |
| 113 | 15649 | Goliard Trews |
| 114 | 15735 | Goliard Clogs |
| 115 | 16602 | Perdu Sword |
| 116 | 17741 | Perdu Hanger |
| 117 | 18425 | Perdu Blade |
| 118 | 18491 | Perdu Voulge |
| 119 | 18588 | Perdu Staff |
| 120 | 18717 | Perdu Bow |
| 121 | 18718 | Perdu Crossbow |
| 122 | 18850 | Perdu Wand |
| 123 | 18943 | Perdu Sickle |
| 124 | 16069 | Pln. Qalansuwa |
| 125 | 14530 | Pln. Khazagand |
| 126 | 14940 | Pln. Dastanas |
| 127 | 15609 | Pln. Seraweels |
| 128 | 15695 | Pln. Crackows |
| 129 | 16062 | Amir Puggaree |
| 130 | 14525 | Amir Korazin |
| 131 | 14933 | Amir Kolluks |
| 132 | 15604 | Amir Dirs |
| 133 | 15688 | Amir Boots |
| 134 | 16064 | Yigit Turban |
| 135 | 14527 | Yigit Gomlek |
| 136 | 14935 | Yigit Gages |
| 137 | 15606 | Yigit Seraweels |
| 138 | 15690 | Yigit Crackows |
| 139 | 18685 | Imperial Kaman |
| 140 | 18065 | Storm Zaghnal |
| 141 | 17851 | Storm Fife |
| 142 | 18686 | Imperial Gun |
| 143 | 18025 | Khanjar |
| 144 | 18435 | Hotarumaru |
| 145 | 18113 | Imperial Neza |
| 146 | 17951 | Storm Tabar |
| 147 | 17715 | Storm Tulwar |
| 148 | 18485 | Imperial Bhuj |
| 149 | 18408 | Yigit Bulawa |
| 150 | 18365 | Pahluwan Patas |
| 151 | 18583 | Imperial Pole |
| 152 | 18417 | Sayosamonji |
| 153 | 18388 | Doombringer |
| 154 | 16267 | Ritter Gorget |
| 155 | 16268 | Kubira Beads |
| 156 | 16269 | Morgana's Choker |
| 157 | 16228 | Aslan Cape |
| 158 | 16229 | Gleeman's Cape |
| 159 | 15911 | Buccaneer's Belt |
| 160 | 15799 | Iota Ring |
| 161 | 15800 | Omega Ring |
| 162 | 15990 | Delta Earring |
| 163 | 17745 | Hofud |
| 164 | 18121 | Valkyrie's Fork |
| 165 | 16117 | Valhalla Helm |
| 166 | 14577 | Valhalla Brstplate |
| 167 | 17857 | Animator +1 |

## Slip 02

Storage Slip 02, item ID 29313, 155 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 12421 | Koenig Schaller |
| 1 | 12549 | Koenig Cuirass |
| 2 | 12677 | Kng. Handschuhs |
| 3 | 12805 | Koenig Diechlings |
| 4 | 12933 | Koenig Schuhs |
| 5 | 13911 | Kaiser Schaller |
| 6 | 14370 | Kaiser Cuirass |
| 7 | 14061 | Kaiser Handschuhs |
| 8 | 14283 | Kaiser Diechlings |
| 9 | 14163 | Kaiser Schuhs |
| 10 | 12429 | Adaman Celata |
| 11 | 12557 | Adaman Hauberk |
| 12 | 12685 | Adaman Mufflers |
| 13 | 12813 | Adaman Breeches |
| 14 | 12941 | Adaman Sollerets |
| 15 | 13924 | Armada Celata |
| 16 | 14371 | Armada Hauberk |
| 17 | 14816 | Armada Mufflers |
| 18 | 14296 | Armada Breeches |
| 19 | 14175 | Armada Sollerets |
| 20 | 13934 | Shr.Znr.Kabuto |
| 21 | 14387 | Shura Togi |
| 22 | 14821 | Shura Kote |
| 23 | 14303 | Shura Haidate |
| 24 | 14184 | Shura Sune-Ate |
| 25 | 13935 | Shr.Znr.Kabuto +1 |
| 26 | 14388 | Shura Togi +1 |
| 27 | 14822 | Shura Kote +1 |
| 28 | 14304 | Shura Haidate +1 |
| 29 | 14185 | Shr. Sune-Ate +1 |
| 30 | 13876 | Zenith Crown |
| 31 | 13787 | Dalmatica |
| 32 | 14006 | Zenith Mitts |
| 33 | 14247 | Zenith Slacks |
| 34 | 14123 | Zenith Pumps |
| 35 | 13877 | Zenith Crown +1 |
| 36 | 13788 | Dalmatica +1 |
| 37 | 14007 | Zenith Mitts +1 |
| 38 | 14248 | Zenith Slacks +1 |
| 39 | 14124 | Zenith Pumps +1 |
| 40 | 13908 | Crimson Mask |
| 41 | 14367 | Crm. Scale Mail |
| 42 | 14058 | Crimson Fng. Gnt. |
| 43 | 14280 | Crimson Cuisses |
| 44 | 14160 | Crimson Greaves |
| 45 | 13909 | Blood Mask |
| 46 | 14368 | Blood Scale Mail |
| 47 | 14059 | Blood Fng. Gnt. |
| 48 | 14281 | Blood Cuisses |
| 49 | 14161 | Blood Greaves |
| 50 | 16113 | Shadow Helm |
| 51 | 14573 | Shadow Brstplate |
| 52 | 14995 | Shadow Gauntlets |
| 53 | 15655 | Shadow Cuishes |
| 54 | 15740 | Shadow Sabatons |
| 55 | 16115 | Shadow Hat |
| 56 | 14575 | Shadow Coat |
| 57 | 14997 | Shadow Cuffs |
| 58 | 15657 | Shadow Trews |
| 59 | 15742 | Shadow Clogs |
| 60 | 16114 | Valkyrie's Helm |
| 61 | 14574 | Valk. Breastplate |
| 62 | 14996 | Valk. Gauntlets |
| 63 | 15656 | Valkyrie's Cuishes |
| 64 | 15741 | Valk. Sabatons |
| 65 | 16116 | Valkyrie's Hat |
| 66 | 14576 | Valkyrie's Coat |
| 67 | 14998 | Valkyrie's Cuffs |
| 68 | 15658 | Valkyrie's Trews |
| 69 | 15743 | Valkyrie's Clogs |
| 70 | 12818 | Byakko's Haidate |
| 71 | 18198 | Byakko's Axe |
| 72 | 12946 | Suzaku's Sune-Ate |
| 73 | 18043 | Suzaku's Scythe |
| 74 | 12690 | Seiryu's Kote |
| 75 | 17659 | Seiryu's Sword |
| 76 | 12296 | Genbu's Shield |
| 77 | 12434 | Genbu's Kabuto |
| 78 | 15471 | Merciful Cape |
| 79 | 15472 | Altruistic Cape |
| 80 | 15473 | Astute Cape |
| 81 | 15508 | Justice Torque |
| 82 | 15509 | Hope Torque |
| 83 | 15510 | Prudence Torque |
| 84 | 15511 | Fortitude Torque |
| 85 | 15512 | Faith Torque |
| 86 | 15513 | Temp. Torque |
| 87 | 15514 | Love Torque |
| 88 | 17710 | Justice Sword |
| 89 | 17595 | Hope Staff |
| 90 | 18397 | Prudence Rod |
| 91 | 18360 | Faith Baghnakhs |
| 92 | 18222 | Fortitude Axe |
| 93 | 17948 | Temperance Axe |
| 94 | 18100 | Love Halberd |
| 95 | 15475 | Charger Mantle |
| 96 | 15476 | Jaeger Mantle |
| 97 | 15477 | Boxer's Mantle |
| 98 | 15488 | Gunner's Mantle |
| 99 | 15961 | Musical Earring |
| 100 | 14815 | Stealth Earring |
| 101 | 14812 | Loquac. Earring |
| 102 | 14813 | Brutal Earring |
| 103 | 15244 | Flawless Ribbon |
| 104 | 15240 | Homam Zucchetto |
| 105 | 14488 | Homam Corazza |
| 106 | 14905 | Homam Manopolas |
| 107 | 15576 | Homam Cosciales |
| 108 | 15661 | Homam Gambieras |
| 109 | 15241 | Nashira Turban |
| 110 | 14489 | Nashira Manteel |
| 111 | 14906 | Nashira Gages |
| 112 | 15577 | Nashira Seraweels |
| 113 | 15662 | Nashira Crackows |
| 114 | 13927 | Hecatomb Cap |
| 115 | 14378 | Hecatomb Harness |
| 116 | 14076 | Hecatomb Mittens |
| 117 | 14308 | Hecatomb Subligar |
| 118 | 14180 | Hct. Leggings |
| 119 | 13928 | Hecatomb Cap +1 |
| 120 | 14379 | Hct. Harness +1 |
| 121 | 14077 | Hct. Mittens +1 |
| 122 | 14309 | Hct. Subligar +1 |
| 123 | 14181 | Hct. Leggings +1 |
| 124 | 10438 | Enif Zucchetto |
| 125 | 10276 | Enif Corazza |
| 126 | 10320 | Enif Manopolas |
| 127 | 10326 | Enif Cosciales |
| 128 | 10367 | Enif Gambieras |
| 129 | 10439 | Adhara Turban |
| 130 | 10277 | Adhara Manteel |
| 131 | 10321 | Adhara Gages |
| 132 | 10327 | Adhara Seraweels |
| 133 | 10368 | Adhara Crackows |
| 134 | 10440 | Murzim Zucchetto |
| 135 | 10278 | Murzim Corazza |
| 136 | 10322 | Murzim Manopolas |
| 137 | 10328 | Murzim Cosciales |
| 138 | 10369 | Murzim Gambieras |
| 139 | 10441 | Shedir Turban |
| 140 | 10279 | Shedir Manteel |
| 141 | 10323 | Shedir Gages |
| 142 | 10329 | Shedir Seraweels |
| 143 | 10370 | Shedir Crackows |
| 144 | 25734 | Pieuje Unity Shirt |
| 145 | 25735 | Ayame Unity Shirt |
| 146 | 25736 | I. Shield Unity Shirt |
| 147 | 25737 | Apururu Unity Shirt |
| 148 | 25738 | Maat Unity Shirt |
| 149 | 25739 | Aldo Unity Shirt |
| 150 | 25740 | Jakoh Unity Shirt |
| 151 | 25741 | Naja Unity Shirt |
| 152 | 25742 | Flaviria Unity Shirt |
| 153 | 25743 | Yoran Unity Shirt |
| 154 | 25744 | Sylvie Unity Shirt |

## Slip 03

Storage Slip 03, item ID 29314, 152 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 16155 | Aurum Armet |
| 1 | 11282 | Aurum Cuirass |
| 2 | 15021 | Aurum Gauntlets |
| 3 | 16341 | Aurum Cuisses |
| 4 | 11376 | Aurum Sabatons |
| 5 | 16156 | Oracle's Cap |
| 6 | 11283 | Oracle's Robe |
| 7 | 15022 | Oracle's Gloves |
| 8 | 16342 | Oracle's Braconi |
| 9 | 11377 | Oracle's Pigaches |
| 10 | 16157 | Enkidu's Cap |
| 11 | 11284 | Enkidu's Harness |
| 12 | 15023 | Enkidu's Mittens |
| 13 | 16343 | Enkidu's Subligar |
| 14 | 11378 | Enkidu's Leggings |
| 15 | 16148 | Cobra Cap |
| 16 | 14590 | Cobra Harness |
| 17 | 15011 | Cobra Mittens |
| 18 | 16317 | Cobra Subligar |
| 19 | 15757 | Cobra Leggings |
| 20 | 16143 | Cobra Hat |
| 21 | 14591 | Cobra Robe |
| 22 | 15012 | Cobra Gloves |
| 23 | 16318 | Cobra Trews |
| 24 | 15758 | Cobra Crackows |
| 25 | 16146 | Iron Ram Sallet |
| 26 | 14588 | Iron Ram Hauberk |
| 27 | 15009 | I.R. Dastanas |
| 28 | 16315 | Iron Ram Hose |
| 29 | 15755 | Iron Ram Greaves |
| 30 | 16147 | Fourth Haube |
| 31 | 14589 | Fourth Brunne |
| 32 | 15010 | Fourth Hentzes |
| 33 | 16316 | Fourth Schoss |
| 34 | 15756 | Fourth Schuhs |
| 35 | 15966 | Silver Fox Earring |
| 36 | 15967 | Temple Earring |
| 37 | 19041 | Rose Strap |
| 38 | 17684 | Griffinclaw |
| 39 | 17685 | Lex Talionis |
| 40 | 11636 | R.K. Sigil Ring |
| 41 | 15844 | Patronus Ring |
| 42 | 15934 | Crimson Belt |
| 43 | 16258 | Arrestor Mantle |
| 44 | 18735 | Sonia's Plectrum |
| 45 | 18734 | Sturm's Report |
| 46 | 16291 | Shield Collar |
| 47 | 16292 | Bull Necklace |
| 48 | 19042 | Ariesian Grip |
| 49 | 15935 | Capricornian Rope |
| 50 | 16293 | Cougar Pendant |
| 51 | 16294 | Crocodile Collar |
| 52 | 15936 | Earthy Belt |
| 53 | 18618 | Samudra |
| 54 | 11588 | Mrc.Mjr. Charm |
| 55 | 11545 | Fourth Mantle |
| 56 | 16158 | Gnadbhod's Helm |
| 57 | 16159 | Zha'Go's Barbut |
| 58 | 16160 | Ree's Headgear |
| 59 | 16149 | Cobra Cloche |
| 60 | 14583 | Cobra Coat |
| 61 | 15007 | Cobra Cuffs |
| 62 | 16314 | Cobra Slops |
| 63 | 15751 | Cobra Pigaches |
| 64 | 16141 | Iron Ram Helm |
| 65 | 14581 | I.R. Chainmail |
| 66 | 15005 | Iron Ram Mufflers |
| 67 | 16312 | I.R. Breeches |
| 68 | 15749 | I.R. Sollerets |
| 69 | 16142 | Fourth Armet |
| 70 | 14582 | Fourth Cuirass |
| 71 | 15006 | Fourth Gauntlets |
| 72 | 16313 | Fourth Cuisses |
| 73 | 15750 | Fourth Sabatons |
| 74 | 10876 | Ogier's Helm |
| 75 | 10450 | Ogier's Surcoat |
| 76 | 10500 | Ogier's Gauntlets |
| 77 | 11969 | Ogier's Breeches |
| 78 | 10600 | Ogier's Leggings |
| 79 | 10877 | Athos's Chapeau |
| 80 | 10451 | Athos's Tabard |
| 81 | 10501 | Athos's Gloves |
| 82 | 11970 | Athos's Tights |
| 83 | 10601 | Athos's Boots |
| 84 | 10878 | Rubeus Bandeau |
| 85 | 10452 | Rubeus Jacket |
| 86 | 10502 | Rubeus Gloves |
| 87 | 11971 | Rubeus Spats |
| 88 | 10602 | Rubeus Boots |
| 89 | 19132 | Twilight Knife |
| 90 | 18551 | Twilight Scythe |
| 91 | 11798 | Twilight Helm |
| 92 | 11362 | Twilight Mail |
| 93 | 11363 | Twilight Cloak |
| 94 | 11625 | Twilight Torque |
| 95 | 15959 | Twilight Belt |
| 96 | 16259 | Twilight Cape |
| 97 | 22299 | Per. Lucky Egg |
| 98 | 26414 | Twinned Shield |
| 99 | 21623 | Twinned Blade |
| 100 | 26219 | Naji's Loop |
| 101 | 21886 | Iapetus |
| 102 | 23792 | Ziamet Khud |
| 103 | 23793 | Ziamet Peti |
| 104 | 23794 | Ziamet Bazubands |
| 105 | 23795 | Ziamet Salvars |
| 106 | 23796 | Ziamet Nails |
| 107 | 22032 | Thunder Hammer |
| 108 | 22043 | Apkallu Scepter |
| 109 | 21530 | Tokkosho |
| 110 | 22044 | Tengu War Fan |
| 111 | 26273 | Tengu Shawl |
| 112 | 25415 | Rep. Plat. Medal |
| 113 | 25416 | Sibyl Scarf |
| 114 | 25414 | Elite Royal Collar |
| 115 | 22050 | Chac-chacs |
| 116 | 22302 | Oshasha's Treatise |
| 117 | 26365 | Cornelia's Belt |
| 118 | 26366 | Plat. Mog. Belt |
| 119 | 23862 | Boudox's Masque |
| 120 | 23863 | Boudox's Suit |
| 121 | 23864 | Magh Bihu's Masque |
| 122 | 23865 | Magh Bihu's Suit |
| 123 | 21536 | Dazbog's Knuckles |
| 124 | 24276 | CS Tunic +1 |
| 125 | 24283 | CSM Gloves +1 |
| 126 | 24290 | CS Slacks +1 |
| 127 | 24297 | CSM Boots +1 |
| 128 | 24277 | CS Vest +1 |
| 129 | 24284 | CSF Gloves +1 |
| 130 | 24291 | CS Pants +1 |
| 131 | 24298 | CSF Boots +1 |
| 132 | 24278 | MG Jerkin +1 |
| 133 | 24285 | MG Gauntlets +1 |
| 134 | 24292 | MGM Chausses +1 |
| 135 | 24299 | MGM Ledelsens +1 |
| 136 | 24279 | MG Bodice +1 |
| 137 | 24286 | MG Gloves +1 |
| 138 | 24293 | MGF Chausses +1 |
| 139 | 24300 | MGF Ledelsens +1 |
| 140 | 24280 | WN Kaftan +1 |
| 141 | 24287 | WN Mittens +1 |
| 142 | 24294 | WN Braccae +1 |
| 143 | 24301 | WN Clomps +1 |
| 144 | 24281 | SV Separates +1 |
| 145 | 24288 | SV Gauntlets +1 |
| 146 | 24295 | SV Loincloth +1 |
| 147 | 24302 | SV Gaiters +1 |
| 148 | 24282 | EL Surcoat +1 |
| 149 | 24289 | EL Bracers +1 |
| 150 | 24296 | EL Braguette +1 |
| 151 | 24303 | EL Sandals +1 |

## Slip 04

Storage Slip 04, item ID 29315, 138 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 12511 | Fighter's Mask |
| 1 | 12638 | Fighter's Lorica |
| 2 | 13961 | Fighter's Mufflers |
| 3 | 14214 | Fighter's Cuisses |
| 4 | 14089 | Fighter's Calligae |
| 5 | 12512 | Temple Crown |
| 6 | 12639 | Temple Cyclas |
| 7 | 13962 | Temple Gloves |
| 8 | 14215 | Temple Hose |
| 9 | 14090 | Temple Gaiters |
| 10 | 13855 | Healer's Cap |
| 11 | 12640 | Healer's Bliaut |
| 12 | 13963 | Healer's Mitts |
| 13 | 14216 | Healer's Pantaln. |
| 14 | 14091 | Healer's Duckbills |
| 15 | 13856 | Wizard's Petasos |
| 16 | 12641 | Wizard's Coat |
| 17 | 13964 | Wizard's Gloves |
| 18 | 14217 | Wizard's Tonban |
| 19 | 14092 | Wizard's Sabots |
| 20 | 12513 | Warlock's Chapeau |
| 21 | 12642 | Warlock's Tabard |
| 22 | 13965 | Warlock's Gloves |
| 23 | 14218 | Warlock's Tights |
| 24 | 14093 | Warlock's Boots |
| 25 | 12514 | Rogue's Bonnet |
| 26 | 12643 | Rogue's Vest |
| 27 | 13966 | Rogue's Armlets |
| 28 | 14219 | Rogue's Culottes |
| 29 | 14094 | Rogue's Poulaines |
| 30 | 12515 | Gallant Coronet |
| 31 | 12644 | Gallant Surcoat |
| 32 | 13967 | Gallant Gauntlets |
| 33 | 14220 | Gallant Breeches |
| 34 | 14095 | Gallant Leggings |
| 35 | 12516 | Chaos Burgeonet |
| 36 | 12645 | Chaos Cuirass |
| 37 | 13968 | Chaos Gauntlets |
| 38 | 14221 | Chaos Flanchard |
| 39 | 14096 | Chaos Sollerets |
| 40 | 12517 | Beast Helm |
| 41 | 12646 | Beast Jackcoat |
| 42 | 13969 | Beast Gloves |
| 43 | 14222 | Beast Trousers |
| 44 | 14097 | Beast Gaiters |
| 45 | 13857 | Choral Roundlet |
| 46 | 12647 | Choral Jstcorps |
| 47 | 13970 | Choral Cuffs |
| 48 | 14223 | Choral Cannions |
| 49 | 14098 | Choral Slippers |
| 50 | 12518 | Hunter's Beret |
| 51 | 12648 | Hunter's Jerkin |
| 52 | 13971 | Hunter's Bracers |
| 53 | 14224 | Hunter's Braccae |
| 54 | 14099 | Hunter's Socks |
| 55 | 13868 | Myochin Kabuto |
| 56 | 13781 | Myochin Domaru |
| 57 | 13972 | Myochin Kote |
| 58 | 14225 | Myochin Haidate |
| 59 | 14100 | Myochin Sune-Ate |
| 60 | 13869 | Ninja Hatsuburi |
| 61 | 13782 | Ninja Chainmail |
| 62 | 13973 | Ninja Tekko |
| 63 | 14226 | Ninja Hakama |
| 64 | 14101 | Ninja Kyahan |
| 65 | 12519 | Drachen Armet |
| 66 | 12649 | Drachen Mail |
| 67 | 13974 | Drachen Fng. Gnt. |
| 68 | 14227 | Drachen Brais |
| 69 | 14102 | Drachen Greaves |
| 70 | 12520 | Evoker's Horn |
| 71 | 12650 | Evoker's Doublet |
| 72 | 13975 | Evoker's Bracers |
| 73 | 14228 | Evoker's Spats |
| 74 | 14103 | Evoker's Pigaches |
| 75 | 15265 | Magus Keffiyeh |
| 76 | 14521 | Magus Jubbah |
| 77 | 14928 | Magus Bazubands |
| 78 | 15600 | Magus Shalwar |
| 79 | 15684 | Magus Charuqs |
| 80 | 15266 | Corsair's Tricorne |
| 81 | 14522 | Corsair's Frac |
| 82 | 14929 | Corsair's Gants |
| 83 | 15601 | Corsair's Culottes |
| 84 | 15685 | Corsair's Bottes |
| 85 | 15267 | Pup. Taj |
| 86 | 14523 | Pup. Tobe |
| 87 | 14930 | Pup. Dastanas |
| 88 | 15602 | Pup. Churidars |
| 89 | 15686 | Pup. Babouches |
| 90 | 16138 | Dancer's Tiara |
| 91 | 14578 | Dancer's Casaque |
| 92 | 15002 | Dancer's Bangles |
| 93 | 15659 | Dancer's Tights |
| 94 | 15746 | Dancer's Toe Shoes |
| 95 | 16139 | Dancer's Tiara |
| 96 | 14579 | Dancer's Casaque |
| 97 | 15003 | Dancer's Bangles |
| 98 | 15660 | Dancer's Tights |
| 99 | 15747 | Dancer's Toe Shoes |
| 100 | 16140 | Scholar's M.board |
| 101 | 14580 | Scholar's Gown |
| 102 | 15004 | Scholar's Bracers |
| 103 | 16311 | Scholar's Pants |
| 104 | 15748 | Scholar's Loafers |
| 105 | 16678 | Razor Axe |
| 106 | 17478 | Beat Cesti |
| 107 | 17422 | Blessed Hammer |
| 108 | 17423 | Casting Wand |
| 109 | 16829 | Fencing Degen |
| 110 | 16764 | Marauder's Knife |
| 111 | 17643 | Honor Sword |
| 112 | 16798 | Raven Scythe |
| 113 | 16680 | Barbaroi Axe |
| 114 | 16766 | Paper Knife |
| 115 | 17188 | Sniping Bow |
| 116 | 17812 | Magoroku |
| 117 | 17771 | Anju |
| 118 | 17772 | Zushio |
| 119 | 16887 | Peregrine |
| 120 | 17532 | Kukulcan's Staff |
| 121 | 17717 | Immortal's Scimitar |
| 122 | 18702 | Trump Gun |
| 123 | 17858 | Turbo Animator |
| 124 | 19203 | War Hoop |
| 125 | 21461 | Filiae Bell |
| 126 | 21124 | Dowser's Wand |
| 127 | 20776 | Beorc Sword |
| 128 | 27786 | Geomancy Galero |
| 129 | 27926 | Geomancy Tunic |
| 130 | 28066 | Geomancy Mitaines |
| 131 | 28206 | Geomancy Pants |
| 132 | 28346 | Geomancy Sandals |
| 133 | 27787 | Runeist Bandeau |
| 134 | 27927 | Runeist Coat |
| 135 | 28067 | Runeist Mitons |
| 136 | 28207 | Runeist Trousers |
| 137 | 28347 | Runeist Bottes |

## Slip 05

Storage Slip 05, item ID 29316, 105 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 15225 | Ftr. Mask +1 |
| 1 | 14473 | Ftr. Lorica +1 |
| 2 | 14890 | Ftr. Mufflers +1 |
| 3 | 15561 | Ftr. Cuisses +1 |
| 4 | 15352 | Ftr. Calligae +1 |
| 5 | 15226 | Tpl. Crown +1 |
| 6 | 14474 | Tpl. Cyclas +1 |
| 7 | 14891 | Tpl. Gloves +1 |
| 8 | 15562 | Tpl. Hose +1 |
| 9 | 15353 | Tpl. Gaiters +1 |
| 10 | 15227 | Hlr. Cap +1 |
| 11 | 14475 | Hlr. Bliaut +1 |
| 12 | 14892 | Hlr. Mitts +1 |
| 13 | 15563 | Hlr. Pantaln. +1 |
| 14 | 15354 | Hlr. Duckbills +1 |
| 15 | 15228 | Wzd. Petasos +1 |
| 16 | 14476 | Wzd. Coat +1 |
| 17 | 14893 | Wzd. Gloves +1 |
| 18 | 15564 | Wzd. Tonban +1 |
| 19 | 15355 | Wzd. Sabots +1 |
| 20 | 15229 | Wlk. Chapeau +1 |
| 21 | 14477 | Wlk. Tabard +1 |
| 22 | 14894 | Wlk. Gloves +1 |
| 23 | 15565 | Wlk. Tights +1 |
| 24 | 15356 | Wlk. Boots +1 |
| 25 | 15230 | Rog. Bonnet +1 |
| 26 | 14478 | Rog. Vest +1 |
| 27 | 14895 | Rog. Armlets +1 |
| 28 | 15566 | Rog. Culottes +1 |
| 29 | 15357 | Rog. Poulaines +1 |
| 30 | 15231 | Glt. Coronet +1 |
| 31 | 14479 | Glt. Surcoat +1 |
| 32 | 14896 | Glt. Gauntlets +1 |
| 33 | 15567 | Glt. Breeches +1 |
| 34 | 15358 | Glt. Leggings +1 |
| 35 | 15232 | Chs. Burgeonet +1 |
| 36 | 14480 | Chs. Cuirass +1 |
| 37 | 14897 | Chs. Gauntlets +1 |
| 38 | 15568 | Chs. Flanchard +1 |
| 39 | 15359 | Chs. Sollerets +1 |
| 40 | 15233 | Bst. Helm +1 |
| 41 | 14481 | Bst. Jackcoat +1 |
| 42 | 14898 | Bst. Gloves +1 |
| 43 | 15569 | Bst. Trousers +1 |
| 44 | 15360 | Bst. Gaiters +1 |
| 45 | 15234 | Chl. Roundlet +1 |
| 46 | 14482 | Chl. Jstcorps +1 |
| 47 | 14899 | Chl. Cuffs +1 |
| 48 | 15570 | Chl. Cannions +1 |
| 49 | 15361 | Chl. Slippers +1 |
| 50 | 15235 | Htr. Beret +1 |
| 51 | 14483 | Htr. Jerkin +1 |
| 52 | 14900 | Htr. Bracers +1 |
| 53 | 15571 | Htr. Braccae +1 |
| 54 | 15362 | Htr. Socks +1 |
| 55 | 15236 | Myn. Kabuto +1 |
| 56 | 14484 | Myn. Domaru +1 |
| 57 | 14901 | Myn. Kote +1 |
| 58 | 15572 | Myn. Haidate +1 |
| 59 | 15363 | Myn. Sune-Ate +1 |
| 60 | 15237 | Nin. Hatsuburi +1 |
| 61 | 14485 | Nin. Chainmail +1 |
| 62 | 14902 | Nin. Tekko +1 |
| 63 | 15573 | Nin. Hakama +1 |
| 64 | 15364 | Nin. Kyahan +1 |
| 65 | 15238 | Drn. Armet +1 |
| 66 | 14486 | Drn. Mail +1 |
| 67 | 14903 | Drn. Fng. Gnt. +1 |
| 68 | 15574 | Drn. Brais +1 |
| 69 | 15365 | Drn. Greaves +1 |
| 70 | 15239 | Evk. Horn +1 |
| 71 | 14487 | Evk. Doublet +1 |
| 72 | 14904 | Evk. Bracers +1 |
| 73 | 15575 | Evk. Spats +1 |
| 74 | 15366 | Evk. Pigaches +1 |
| 75 | 11464 | Magus Keffiyeh +1 |
| 76 | 11291 | Magus Jubbah +1 |
| 77 | 15024 | Mag. Bazubands +1 |
| 78 | 16345 | Magus Shalwar +1 |
| 79 | 11381 | Magus Charuqs +1 |
| 80 | 11467 | Cor. Tricorne +1 |
| 81 | 11294 | Corsair's Frac +1 |
| 82 | 15027 | Corsair's Gants +1 |
| 83 | 16348 | Cor. Culottes +1 |
| 84 | 11384 | Cor. Bottes +1 |
| 85 | 11470 | Puppetry Taj +1 |
| 86 | 11297 | Pup. Tobe +1 |
| 87 | 15030 | Pup. Dastanas +1 |
| 88 | 16351 | Pup. Churidars +1 |
| 89 | 11387 | Pup. Babouches +1 |
| 90 | 11475 | Dancer's Tiara +1 |
| 91 | 11302 | Dnc. Casaque +1 |
| 92 | 15035 | Dnc. Bangles +1 |
| 93 | 16357 | Dancer's Tights +1 |
| 94 | 11393 | Dnc. Toe Shoes +1 |
| 95 | 11476 | Dancer's Tiara +1 |
| 96 | 11303 | Dnc. Casaque +1 |
| 97 | 15036 | Dnc. Bangles +1 |
| 98 | 16358 | Dancer's Tights +1 |
| 99 | 11394 | Dnc. Toe Shoes +1 |
| 100 | 11477 | Sch. M.board +1 |
| 101 | 11304 | Scholar's Gown +1 |
| 102 | 15037 | Sch. Bracers +1 |
| 103 | 16359 | Scholar's Pants +1 |
| 104 | 11395 | Sch. Loafers +1 |

## Slip 06

Storage Slip 06, item ID 29317, 120 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 15072 | Warrior's Mask |
| 1 | 15087 | Warrior's Lorica |
| 2 | 15102 | Warrior's Mufflers |
| 3 | 15117 | Warrior's Cuisses |
| 4 | 15132 | Warrior's Calligae |
| 5 | 15871 | Warrior's Stone |
| 6 | 15073 | Melee Crown |
| 7 | 15088 | Melee Cyclas |
| 8 | 15103 | Melee Gloves |
| 9 | 15118 | Melee Hose |
| 10 | 15133 | Melee Gaiters |
| 11 | 15478 | Melee Cape |
| 12 | 15074 | Cleric's Cap |
| 13 | 15089 | Cleric's Bliaut |
| 14 | 15104 | Cleric's Mitts |
| 15 | 15119 | Cleric's Pantaln. |
| 16 | 15134 | Cleric's Duckbills |
| 17 | 15872 | Cleric's Belt |
| 18 | 15075 | Sorcerer's Petas. |
| 19 | 15090 | Sorcerer's Coat |
| 20 | 15105 | Sorcerer's Gloves |
| 21 | 15120 | Sorcerer's Tonban |
| 22 | 15135 | Sorcerer's Sabots |
| 23 | 15874 | Sorcerer's Belt |
| 24 | 15076 | Duelist's Chapeau |
| 25 | 15091 | Duelist's Tabard |
| 26 | 15106 | Duelist's Gloves |
| 27 | 15121 | Duelist's Tights |
| 28 | 15136 | Duelist's Boots |
| 29 | 15873 | Duelist's Belt |
| 30 | 15077 | Assassin's Bonnet |
| 31 | 15092 | Assassin's Vest |
| 32 | 15107 | Assassin's Armlets |
| 33 | 15122 | Assassin's Culottes |
| 34 | 15137 | Assassin's Pouln. |
| 35 | 15480 | Assassin's Cape |
| 36 | 15078 | Valor Coronet |
| 37 | 15093 | Valor Surcoat |
| 38 | 15108 | Valor Gauntlets |
| 39 | 15123 | Valor Breeches |
| 40 | 15138 | Valor Leggings |
| 41 | 15481 | Valor Cape |
| 42 | 15079 | Abyss Burgeonet |
| 43 | 15094 | Abyss Cuirass |
| 44 | 15109 | Abyss Gauntlets |
| 45 | 15124 | Abyss Flanchard |
| 46 | 15139 | Abyss Sollerets |
| 47 | 15479 | Abyss Cape |
| 48 | 15080 | Monster Helm |
| 49 | 15095 | Monster Jackcoat |
| 50 | 15110 | Monster Gloves |
| 51 | 15125 | Monster Trousers |
| 52 | 15140 | Monster Gaiters |
| 53 | 15875 | Monster Belt |
| 54 | 15081 | Bard's Roundlet |
| 55 | 15096 | Bard's Jstcorps |
| 56 | 15111 | Bard's Cuffs |
| 57 | 15126 | Bard's Cannions |
| 58 | 15141 | Bard's Slippers |
| 59 | 15482 | Bard's Cape |
| 60 | 15082 | Scout's Beret |
| 61 | 15097 | Scout's Jerkin |
| 62 | 15112 | Scout's Bracers |
| 63 | 15127 | Scout's Braccae |
| 64 | 15142 | Scout's Socks |
| 65 | 15876 | Scout's Belt |
| 66 | 15083 | Saotome Kabuto |
| 67 | 15098 | Saotome Domaru |
| 68 | 15113 | Saotome Kote |
| 69 | 15128 | Saotome Haidate |
| 70 | 15143 | Saotome Sune-Ate |
| 71 | 15879 | Sao. Koshi-Ate |
| 72 | 15084 | Koga Hatsuburi |
| 73 | 15099 | Koga Chainmail |
| 74 | 15114 | Koga Tekko |
| 75 | 15129 | Koga Hakama |
| 76 | 15144 | Koga Kyahan |
| 77 | 15877 | Koga Sarashi |
| 78 | 15085 | Wyrm Armet |
| 79 | 15100 | Wyrm Mail |
| 80 | 15115 | Wyrm Fng.Gnt. |
| 81 | 15130 | Wyrm Brais |
| 82 | 15145 | Wyrm Greaves |
| 83 | 15878 | Wyrm Belt |
| 84 | 15086 | Summoner's Horn |
| 85 | 15101 | Summoner's Dblt. |
| 86 | 15116 | Summoner's Brcr. |
| 87 | 15131 | Summoner's Spats |
| 88 | 15146 | Summoner's Pgch. |
| 89 | 15484 | Summoner's Cape |
| 90 | 11465 | Mirage Keffiyeh |
| 91 | 11292 | Mirage Jubbah |
| 92 | 15025 | Mirage Bazubands |
| 93 | 16346 | Mirage Shalwar |
| 94 | 11382 | Mirage Charuqs |
| 95 | 16244 | Mirage Mantle |
| 96 | 11468 | Comm. Tricorne |
| 97 | 11295 | Commodore Frac |
| 98 | 15028 | Commodore Gants |
| 99 | 16349 | Comm. Trews |
| 100 | 11385 | Comm. Bottes |
| 101 | 15920 | Commodore Belt |
| 102 | 11471 | Pantin Taj |
| 103 | 11298 | Pantin Tobe |
| 104 | 15031 | Pantin Dastanas |
| 105 | 16352 | Pantin Churidars |
| 106 | 11388 | Pantin Babouches |
| 107 | 16245 | Pantin Cape |
| 108 | 11478 | Etoile Tiara |
| 109 | 11305 | Etoile Casaque |
| 110 | 15038 | Etoile Bangles |
| 111 | 16360 | Etoile Tights |
| 112 | 11396 | Etoile Toe Shoes |
| 113 | 16248 | Etoile Cape |
| 114 | 11480 | Argute M.board |
| 115 | 11307 | Argute Gown |
| 116 | 15040 | Argute Bracers |
| 117 | 16362 | Argute Pants |
| 118 | 11398 | Argute Loafers |
| 119 | 15925 | Argute Belt |

## Slip 07

Storage Slip 07, item ID 29318, 100 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 15245 | War. Mask +1 |
| 1 | 14500 | War. Lorica +1 |
| 2 | 14909 | War. Mufflers +1 |
| 3 | 15580 | War. Cuisses +1 |
| 4 | 15665 | War. Calligae +1 |
| 5 | 15246 | Mel. Crown +1 |
| 6 | 14501 | Mel. Cyclas +1 |
| 7 | 14910 | Mel. Gloves +1 |
| 8 | 15581 | Mel. Hose +1 |
| 9 | 15666 | Mel. Gaiters +1 |
| 10 | 15247 | Clr. Cap +1 |
| 11 | 14502 | Clr. Bliaut +1 |
| 12 | 14911 | Clr. Mitts +1 |
| 13 | 15582 | Clr. Pantaln. +1 |
| 14 | 15667 | Clr. Duckbills +1 |
| 15 | 15248 | Src. Petasos +1 |
| 16 | 14503 | Src. Coat +1 |
| 17 | 14912 | Src. Gloves +1 |
| 18 | 15583 | Src. Tonban +1 |
| 19 | 15668 | Src. Sabots +1 |
| 20 | 15249 | Dls. Chapeau +1 |
| 21 | 14504 | Dls. Tabard +1 |
| 22 | 14913 | Dls. Gloves +1 |
| 23 | 15584 | Dls. Tights +1 |
| 24 | 15669 | Dls. Boots +1 |
| 25 | 15250 | Asn. Bonnet +1 |
| 26 | 14505 | Asn. Vest +1 |
| 27 | 14914 | Asn. Armlets +1 |
| 28 | 15585 | Asn. Culottes +1 |
| 29 | 15670 | Asn. Poulaines +1 |
| 30 | 15251 | Vlr. Coronet +1 |
| 31 | 14506 | Vlr. Surcoat +1 |
| 32 | 14915 | Vlr. Gauntlets +1 |
| 33 | 15586 | Vlr. Breeches +1 |
| 34 | 15671 | Vlr. Leggings +1 |
| 35 | 15252 | Abs. Burgeonet +1 |
| 36 | 14507 | Abs. Cuirass +1 |
| 37 | 14916 | Abs. Gauntlets +1 |
| 38 | 15587 | Abs. Flanchard +1 |
| 39 | 15672 | Abs. Sollerets +1 |
| 40 | 15253 | Mst. Helm +1 |
| 41 | 14508 | Mst. Jackcoat +1 |
| 42 | 14917 | Mst. Gloves +1 |
| 43 | 15588 | Mst. Trousers +1 |
| 44 | 15673 | Mst. Gaiters +1 |
| 45 | 15254 | Brd. Roundlet +1 |
| 46 | 14509 | Brd. Jstcorps +1 |
| 47 | 14918 | Brd. Cuffs +1 |
| 48 | 15589 | Brd. Cannions +1 |
| 49 | 15674 | Brd. Slippers +1 |
| 50 | 15255 | Sct. Beret +1 |
| 51 | 14510 | Sct. Jerkin +1 |
| 52 | 14919 | Sct. Bracers +1 |
| 53 | 15590 | Sct. Braccae +1 |
| 54 | 15675 | Sct. Socks +1 |
| 55 | 15256 | Sao. Kabuto +1 |
| 56 | 14511 | Sao. Domaru +1 |
| 57 | 14920 | Sao. Kote +1 |
| 58 | 15591 | Sao. Haidate +1 |
| 59 | 15676 | Sao. Sune-Ate +1 |
| 60 | 15257 | Kog. Hatsuburi +1 |
| 61 | 14512 | Kog. Chainmail +1 |
| 62 | 14921 | Kog. Tekko +1 |
| 63 | 15592 | Kog. Hakama +1 |
| 64 | 15677 | Kog. Kyahan +1 |
| 65 | 15258 | Wym. Armet +1 |
| 66 | 14513 | Wym. Mail +1 |
| 67 | 14922 | Wym. Fng. Gnt. +1 |
| 68 | 15593 | Wym. Brais +1 |
| 69 | 15678 | Wym. Greaves +1 |
| 70 | 15259 | Smn. Horn +1 |
| 71 | 14514 | Smn. Doublet +1 |
| 72 | 14923 | Smn. Bracers +1 |
| 73 | 15594 | Smn. Spats +1 |
| 74 | 15679 | Smn. Pigaches +1 |
| 75 | 11466 | Mirage Keffiyeh +1 |
| 76 | 11293 | Mirage Jubbah +1 |
| 77 | 15026 | Mrg. Bazubands +1 |
| 78 | 16347 | Mirage Shalwar +1 |
| 79 | 11383 | Mirage Charuqs +1 |
| 80 | 11469 | Comm. Tricorne +1 |
| 81 | 11296 | Comm. Frac +1 |
| 82 | 15029 | Comm. Gants +1 |
| 83 | 16350 | Comm. Trews +1 |
| 84 | 11386 | Comm. Bottes +1 |
| 85 | 11472 | Pantin Taj +1 |
| 86 | 11299 | Pantin Tobe +1 |
| 87 | 15032 | Pantin Dastanas +1 |
| 88 | 16353 | Ptn. Churidars +1 |
| 89 | 11389 | Ptn. Babouches +1 |
| 90 | 11479 | Etoile Tiara +1 |
| 91 | 11306 | Etoile Casaque +1 |
| 92 | 15039 | Etoile Bangles +1 |
| 93 | 16361 | Etoile Tights +1 |
| 94 | 11397 | Etoile Toe Shoes +1 |
| 95 | 11481 | Argute M.board +1 |
| 96 | 11308 | Argute Gown +1 |
| 97 | 15041 | Argute Bracers +1 |
| 98 | 16363 | Argute Pants +1 |
| 99 | 11399 | Argute Loafers +1 |

## Slip 08

Storage Slip 08, item ID 29319, 160 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 12008 | Ravager's Mask |
| 1 | 12028 | Ravager's Lorica |
| 2 | 12048 | Ravager's Mufflers |
| 3 | 12068 | Ravager's Cuisses |
| 4 | 12088 | Ravager's Calligae |
| 5 | 11591 | Ravager's Gorget |
| 6 | 19253 | Ravager's Orb |
| 7 | 12009 | Tantra Crown |
| 8 | 12029 | Tantra Cyclas |
| 9 | 12049 | Tantra Gloves |
| 10 | 12069 | Tantra Hose |
| 11 | 12089 | Tantra Gaiters |
| 12 | 11592 | Tantra Necklace |
| 13 | 19254 | Tantra Tathlum |
| 14 | 12010 | Orison Cap |
| 15 | 12030 | Orison Bliaut |
| 16 | 12050 | Orison Mitts |
| 17 | 12070 | Orison Pantaloons |
| 18 | 12090 | Orison Duckbills |
| 19 | 11615 | Orison Locket |
| 20 | 11554 | Orison Cape |
| 21 | 12011 | Goetia Petasos |
| 22 | 12031 | Goetia Coat |
| 23 | 12051 | Goetia Gloves |
| 24 | 12071 | Goetia Chausses |
| 25 | 12091 | Goetia Sabots |
| 26 | 11593 | Goetia Chain |
| 27 | 16203 | Goetia Mantle |
| 28 | 12012 | Estq. Chappel |
| 29 | 12032 | Estoqueur's Sayon |
| 30 | 12052 | Estq. Gantherots |
| 31 | 12072 | Estq. Fuseau |
| 32 | 12092 | Estq. Houseaux |
| 33 | 11594 | Estoqueur's Collar |
| 34 | 16204 | Estoqueur's Cape |
| 35 | 12013 | Raider's Bonnet |
| 36 | 12033 | Raider's Vest |
| 37 | 12053 | Raider's Armlets |
| 38 | 12073 | Raider's Culottes |
| 39 | 12093 | Raider's Poulaines |
| 40 | 11736 | Raider's Belt |
| 41 | 19260 | Raider's Bmrng. |
| 42 | 12014 | Creed Armet |
| 43 | 12034 | Creed Cuirass |
| 44 | 12054 | Creed Gauntlets |
| 45 | 12074 | Creed Cuisses |
| 46 | 12094 | Creed Sabatons |
| 47 | 11595 | Creed Collar |
| 48 | 11750 | Creed Baudrier |
| 49 | 12015 | Bale Burgeonet |
| 50 | 12035 | Bale Cuirass |
| 51 | 12055 | Bale Gauntlets |
| 52 | 12075 | Bale Flanchard |
| 53 | 12095 | Bale Sollerets |
| 54 | 11616 | Bale Choker |
| 55 | 11737 | Bale Belt |
| 56 | 12016 | Ferine Cabasset |
| 57 | 12036 | Ferine Gausape |
| 58 | 12056 | Ferine Manoplas |
| 59 | 12076 | Ferine Quijotes |
| 60 | 12096 | Ferine Ocreae |
| 61 | 11617 | Ferine Necklace |
| 62 | 11555 | Ferine Mantle |
| 63 | 12017 | Aoidos' Calot |
| 64 | 12037 | Aoidos' Hongreline |
| 65 | 12057 | Aoidos' Mnchtte. |
| 66 | 12077 | Aoidos' Rhingrave |
| 67 | 12097 | Aoidos' Cothurnes |
| 68 | 11618 | Aoidos' Matinee |
| 69 | 11738 | Aoidos' Belt |
| 70 | 12018 | Sylvan Gapette |
| 71 | 12038 | Sylvan Caban |
| 72 | 12058 | Syl. Glovelettes |
| 73 | 12078 | Sylvan Bragues |
| 74 | 12098 | Sylvan Bottillons |
| 75 | 11596 | Sylvan Scarf |
| 76 | 16205 | Sylvan Chlamys |
| 77 | 12019 | Unkai Kabuto |
| 78 | 12039 | Unkai Domaru |
| 79 | 12059 | Unkai Kote |
| 80 | 12079 | Unkai Haidate |
| 81 | 12099 | Unkai Sune-Ate |
| 82 | 11597 | Unkai Nodowa |
| 83 | 16206 | Unkai Sugemino |
| 84 | 12020 | Iga Zukin |
| 85 | 12040 | Iga Ningi |
| 86 | 12060 | Iga Tekko |
| 87 | 12080 | Iga Hakama |
| 88 | 12100 | Iga Kyahan |
| 89 | 11598 | Iga Erimaki |
| 90 | 16207 | Iga Dochugappa |
| 91 | 12021 | Lancer's Mezail |
| 92 | 12041 | Lncr. Plackart |
| 93 | 12061 | Lancer's Vambraces |
| 94 | 12081 | Lancer's Cuissots |
| 95 | 12101 | Lncr. Schynbalds |
| 96 | 11599 | Lancer's Torque |
| 97 | 16208 | Lancer's Pelerine |
| 98 | 12022 | Caller's Horn |
| 99 | 12042 | Caller's Doublet |
| 100 | 12062 | Caller's Bracers |
| 101 | 12082 | Caller's Spats |
| 102 | 12102 | Caller's Pigaches |
| 103 | 11619 | Caller's Pendant |
| 104 | 11739 | Caller's Sash |
| 105 | 12023 | Mavi Kavuk |
| 106 | 12043 | Mavi Mintan |
| 107 | 12063 | Mavi Bazubands |
| 108 | 12083 | Mavi Tayt |
| 109 | 12103 | Mavi Basmak |
| 110 | 11600 | Mavi Scarf |
| 111 | 19255 | Mavi Tathlum |
| 112 | 12024 | Navarch's Tricorne |
| 113 | 12044 | Navarch's Frac |
| 114 | 12064 | Navarch's Gants |
| 115 | 12084 | Navarch's Culottes |
| 116 | 12104 | Navarch's Bottes |
| 117 | 11601 | Navarch's Choker |
| 118 | 16209 | Navarch's Mantle |
| 119 | 12025 | Cirque Cappello |
| 120 | 12045 | Cirque Farsetto |
| 121 | 12065 | Cirque Guanti |
| 122 | 12085 | Cirque Pantaloni |
| 123 | 12105 | Cirque Scarpe |
| 124 | 11602 | Cirque Necklace |
| 125 | 11751 | Cirque Sash |
| 126 | 12026 | Charis Tiara |
| 127 | 12046 | Charis Casaque |
| 128 | 12066 | Charis Bangles |
| 129 | 12086 | Charis Tights |
| 130 | 12106 | Charis Toe Shoes |
| 131 | 11603 | Charis Necklace |
| 132 | 19256 | Charis Feather |
| 133 | 12027 | Savant's Bonnet |
| 134 | 12047 | Savant's Gown |
| 135 | 12067 | Savant's Bracers |
| 136 | 12087 | Savant's Pants |
| 137 | 12107 | Savant's Loafers |
| 138 | 11620 | Savant's Chain |
| 139 | 19247 | Savant's Treatise |
| 140 | 11703 | Ravager's Earring |
| 141 | 11704 | Tantra Earring |
| 142 | 11705 | Orison Earring |
| 143 | 11706 | Goetia Earring |
| 144 | 11707 | Estq. Earring |
| 145 | 11708 | Raider's Earring |
| 146 | 11709 | Creed Earring |
| 147 | 11710 | Bale Earring |
| 148 | 11711 | Ferine Earring |
| 149 | 11712 | Aoidos' Earring |
| 150 | 11713 | Sylvan Earring |
| 151 | 11714 | Unkai Mimikazari |
| 152 | 11715 | Iga Mimikazari |
| 153 | 11716 | Lancer's Earring |
| 154 | 11717 | Caller's Earring |
| 155 | 11718 | Mavi Earring |
| 156 | 11719 | Navarch's Earring |
| 157 | 11720 | Cirque Earring |
| 158 | 11721 | Charis Earring |
| 159 | 11722 | Savant's Earring |

## Slip 09

Storage Slip 09, item ID 29320, 100 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 11164 | Ravager's Mask +1 |
| 1 | 11184 | Rvg. Lorica +1 |
| 2 | 11204 | Rvg. Mufflers +1 |
| 3 | 11224 | Rvg. Cuisses +1 |
| 4 | 11244 | Rvg. Calligae +1 |
| 5 | 11165 | Tantra Crown +1 |
| 6 | 11185 | Tantra Cyclas +1 |
| 7 | 11205 | Tantra Gloves +1 |
| 8 | 11225 | Tantra Hose +1 |
| 9 | 11245 | Tantra Gaiters +1 |
| 10 | 11166 | Orison Cap +1 |
| 11 | 11186 | Orison Bliaut +1 |
| 12 | 11206 | Orison Mitts +1 |
| 13 | 11226 | Orsn. Pantaln. +1 |
| 14 | 11246 | Orsn. Duckbills +1 |
| 15 | 11167 | Goetia Petasos +1 |
| 16 | 11187 | Goetia Coat +1 |
| 17 | 11207 | Goetia Gloves +1 |
| 18 | 11227 | Goet. Chausses +1 |
| 19 | 11247 | Goetia Sabots +1 |
| 20 | 11168 | Estq. Chappel +1 |
| 21 | 11188 | Estq. Sayon +1 |
| 22 | 11208 | Estq. Ganthrt. +1 |
| 23 | 11228 | Estqr. Fuseau +1 |
| 24 | 11248 | Estq. Houseaux +1 |
| 25 | 11169 | Raid. Bonnet +1 |
| 26 | 11189 | Raider's Vest +1 |
| 27 | 11209 | Raid. Armlets +1 |
| 28 | 11229 | Raid. Culottes +1 |
| 29 | 11249 | Raid. Poulaines +1 |
| 30 | 11170 | Creed Armet +1 |
| 31 | 11190 | Creed Cuirass +1 |
| 32 | 11210 | Crd. Gauntlets +1 |
| 33 | 11230 | Creed Cuisses +1 |
| 34 | 11250 | Creed Sabatons +1 |
| 35 | 11171 | Bale Burgeonet +1 |
| 36 | 11191 | Bale Cuirass +1 |
| 37 | 11211 | Bale Gauntlets +1 |
| 38 | 11231 | Bale Flanchard +1 |
| 39 | 11251 | Bale Sollerets +1 |
| 40 | 11172 | Ferine Cabasset +1 |
| 41 | 11192 | Ferine Gausape +1 |
| 42 | 11212 | Frn. Manoplas +1 |
| 43 | 11232 | Ferine Quijotes +1 |
| 44 | 11252 | Ferine Ocreae +1 |
| 45 | 11173 | Aoidos' Calot +1 |
| 46 | 11193 | Aoidos' Hngrln. +1 |
| 47 | 11213 | Ad. Mnchtte. +1 |
| 48 | 11233 | Aoidos' Rhing. +1 |
| 49 | 11253 | Aoidos' Cothrn. +1 |
| 50 | 11174 | Sylvan Gapette +1 |
| 51 | 11194 | Sylvan Caban +1 |
| 52 | 11214 | Syl. Glvltte. +1 |
| 53 | 11234 | Sylvan Bragues +1 |
| 54 | 11254 | Sylvan Bottln. +1 |
| 55 | 11175 | Unkai Kabuto +1 |
| 56 | 11195 | Unkai Domaru +1 |
| 57 | 11215 | Unkai Kote +1 |
| 58 | 11235 | Unkai Haidate +1 |
| 59 | 11255 | Unkai Sune-Ate +1 |
| 60 | 11176 | Iga Zukin +1 |
| 61 | 11196 | Iga Ningi +1 |
| 62 | 11216 | Iga Tekko +1 |
| 63 | 11236 | Iga Hakama +1 |
| 64 | 11256 | Iga Kyahan +1 |
| 65 | 11177 | Lancer's Mezail +1 |
| 66 | 11197 | Lncr. Plackart +1 |
| 67 | 11217 | Lncr. Vmbrc. +1 |
| 68 | 11237 | Lncr. Cuissots +1 |
| 69 | 11257 | Lncr. Schynbld. +1 |
| 70 | 11178 | Caller's Horn +1 |
| 71 | 11198 | Caller's Doublet +1 |
| 72 | 11218 | Caller's Bracers +1 |
| 73 | 11238 | Caller's Spats +1 |
| 74 | 11258 | Caller's Pgch. +1 |
| 75 | 11179 | Mavi Kavuk +1 |
| 76 | 11199 | Mavi Mintan +1 |
| 77 | 11219 | Mv. Bazubands +1 |
| 78 | 11239 | Mavi Tayt +1 |
| 79 | 11259 | Mavi Basmak +1 |
| 80 | 11180 | Nvrch. Tricorne +1 |
| 81 | 11200 | Navarch's Frac +1 |
| 82 | 11220 | Nvrch. Gants +1 |
| 83 | 11240 | Nvrch. Culottes +1 |
| 84 | 11260 | Nvrch. Bottes +1 |
| 85 | 11181 | Cirque Cappello +1 |
| 86 | 11201 | Cirque Farsetto +1 |
| 87 | 11221 | Cirque Guanti +1 |
| 88 | 11241 | Cirq. Pantaloni +1 |
| 89 | 11261 | Cirque Scarpe +1 |
| 90 | 11182 | Charis Tiara +1 |
| 91 | 11202 | Charis Casaque +1 |
| 92 | 11222 | Charis Bangles +1 |
| 93 | 11242 | Charis Tights +1 |
| 94 | 11262 | Charis Toe Shoes +1 |
| 95 | 11183 | Svnt. Bonnet +1 |
| 96 | 11203 | Savant's Gown +1 |
| 97 | 11223 | Svnt. Bracers +1 |
| 98 | 11243 | Savant's Pants +1 |
| 99 | 11263 | Svnt. Loafers +1 |

## Slip 10

Storage Slip 10, item ID 29321, 100 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 11064 | Ravager's Mask +2 |
| 1 | 11084 | Rvg. Lorica +2 |
| 2 | 11104 | Rvg. Mufflers +2 |
| 3 | 11124 | Rvg. Cuisses +2 |
| 4 | 11144 | Rvg. Calligae +2 |
| 5 | 11065 | Tantra Crown +2 |
| 6 | 11085 | Tantra Cyclas +2 |
| 7 | 11105 | Tantra Gloves +2 |
| 8 | 11125 | Tantra Hose +2 |
| 9 | 11145 | Tantra Gaiters +2 |
| 10 | 11066 | Orison Cap +2 |
| 11 | 11086 | Orison Bliaut +2 |
| 12 | 11106 | Orison Mitts +2 |
| 13 | 11126 | Orsn. Pantaln. +2 |
| 14 | 11146 | Orsn. Duckbills +2 |
| 15 | 11067 | Goetia Petasos +2 |
| 16 | 11087 | Goetia Coat +2 |
| 17 | 11107 | Goetia Gloves +2 |
| 18 | 11127 | Goet. Chausses +2 |
| 19 | 11147 | Goetia Sabots +2 |
| 20 | 11068 | Estq. Chappel +2 |
| 21 | 11088 | Estq. Sayon +2 |
| 22 | 11108 | Estq. Ganthrt. +2 |
| 23 | 11128 | Estqr. Fuseau +2 |
| 24 | 11148 | Estq. Houseaux +2 |
| 25 | 11069 | Raid. Bonnet +2 |
| 26 | 11089 | Raider's Vest +2 |
| 27 | 11109 | Raid. Armlets +2 |
| 28 | 11129 | Raid. Culottes +2 |
| 29 | 11149 | Raid. Poulaines +2 |
| 30 | 11070 | Creed Armet +2 |
| 31 | 11090 | Creed Cuirass +2 |
| 32 | 11110 | Crd. Gauntlets +2 |
| 33 | 11130 | Creed Cuisses +2 |
| 34 | 11150 | Creed Sabatons +2 |
| 35 | 11071 | Bale Burgeonet +2 |
| 36 | 11091 | Bale Cuirass +2 |
| 37 | 11111 | Bale Gauntlets +2 |
| 38 | 11131 | Bale Flanchard +2 |
| 39 | 11151 | Bale Sollerets +2 |
| 40 | 11072 | Ferine Cabasset +2 |
| 41 | 11092 | Ferine Gausape +2 |
| 42 | 11112 | Frn. Manoplas +2 |
| 43 | 11132 | Ferine Quijotes +2 |
| 44 | 11152 | Ferine Ocreae +2 |
| 45 | 11073 | Aoidos' Calot +2 |
| 46 | 11093 | Aoidos' Hngrln. +2 |
| 47 | 11113 | Ad. Mnchtte. +2 |
| 48 | 11133 | Aoidos' Rhing. +2 |
| 49 | 11153 | Aoidos' Cothrn. +2 |
| 50 | 11074 | Sylvan Gapette +2 |
| 51 | 11094 | Sylvan Caban +2 |
| 52 | 11114 | Syl. Glvltte. +2 |
| 53 | 11134 | Sylvan Bragues +2 |
| 54 | 11154 | Sylvan Bottln. +2 |
| 55 | 11075 | Unkai Kabuto +2 |
| 56 | 11095 | Unkai Domaru +2 |
| 57 | 11115 | Unkai Kote +2 |
| 58 | 11135 | Unkai Haidate +2 |
| 59 | 11155 | Unkai Sune-Ate +2 |
| 60 | 11076 | Iga Zukin +2 |
| 61 | 11096 | Iga Ningi +2 |
| 62 | 11116 | Iga Tekko +2 |
| 63 | 11136 | Iga Hakama +2 |
| 64 | 11156 | Iga Kyahan +2 |
| 65 | 11077 | Lancer's Mezail +2 |
| 66 | 11097 | Lncr. Plackart +2 |
| 67 | 11117 | Lncr. Vmbrc. +2 |
| 68 | 11137 | Lncr. Cuissots +2 |
| 69 | 11157 | Lncr. Schynbld. +2 |
| 70 | 11078 | Caller's Horn +2 |
| 71 | 11098 | Call. Doublet +2 |
| 72 | 11118 | Call. Bracers +2 |
| 73 | 11138 | Caller's Spats +2 |
| 74 | 11158 | Caller's Pgch. +2 |
| 75 | 11079 | Mavi Kavuk +2 |
| 76 | 11099 | Mavi Mintan +2 |
| 77 | 11119 | Mv. Bazubands +2 |
| 78 | 11139 | Mavi Tayt +2 |
| 79 | 11159 | Mavi Basmak +2 |
| 80 | 11080 | Nvrch. Tricorne +2 |
| 81 | 11100 | Nvrch. Frac +2 |
| 82 | 11120 | Nvrch. Gants +2 |
| 83 | 11140 | Nvrch. Culottes +2 |
| 84 | 11160 | Nvrch. Bottes +2 |
| 85 | 11081 | Cirque Cappello +2 |
| 86 | 11101 | Cirque Farsetto +2 |
| 87 | 11121 | Cirque Guanti +2 |
| 88 | 11141 | Cirq. Pantaloni +2 |
| 89 | 11161 | Cirque Scarpe +2 |
| 90 | 11082 | Charis Tiara +2 |
| 91 | 11102 | Charis Casaque +2 |
| 92 | 11122 | Charis Bangles +2 |
| 93 | 11142 | Charis Tights +2 |
| 94 | 11162 | Charis Toe Shoes +2 |
| 95 | 11083 | Svnt. Bonnet +2 |
| 96 | 11103 | Savant's Gown +2 |
| 97 | 11123 | Svnt. Bracers +2 |
| 98 | 11143 | Savant's Pants +2 |
| 99 | 11163 | Svnt. Loafers +2 |

## Slip 11

Storage Slip 11, item ID 29322, 192 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 15297 | Rabbit Belt |
| 1 | 15298 | Worm Belt |
| 2 | 15299 | Mandragora Belt |
| 3 | 15919 | Drover's Belt |
| 4 | 15929 | Goblin Belt |
| 5 | 15921 | Detonator Belt |
| 6 | 18871 | Kitty Rod |
| 7 | 16273 | Pullus Torque |
| 8 | 18166 | Happy Egg |
| 9 | 18167 | Fortune Egg |
| 10 | 18256 | Orphic Egg |
| 11 | 13216 | Gold Mog. Belt |
| 12 | 13217 | Silver Mog. Belt |
| 13 | 13218 | Bronze Mog. Belt |
| 14 | 15455 | Red Sash |
| 15 | 15456 | Dash Sash |
| 16 | 181 | San d'Orian Flag |
| 17 | 182 | Bastokan Flag |
| 18 | 183 | Windurstian Flag |
| 19 | 184 | Jeunoan Flag |
| 20 | 129 | Imperial Standard |
| 21 | 11499 | Trainee's Specs. |
| 22 | 18502 | Trainee Axe |
| 23 | 18855 | Trainee Hammer |
| 24 | 19274 | Trainee Burin |
| 25 | 18763 | Trainee Scissors |
| 26 | 19110 | Trainee's Needle |
| 27 | 15008 | Trainee Gloves |
| 28 | 17764 | Trainee Sword |
| 29 | 19101 | Trainee Knife |
| 30 | 365 | Poele Classique |
| 31 | 366 | Kanonenofen |
| 32 | 367 | Pot Topper |
| 33 | 15860 | Gyokuto Obi |
| 34 | 272 | A.Angel HM Stat. |
| 35 | 273 | A.Angel EV Stat. |
| 36 | 274 | A.Angel TT Stat. |
| 37 | 275 | A.Angel MR Stat. |
| 38 | 276 | A.Angel GK Stat. |
| 39 | 11853 | Novennial Coat |
| 40 | 11956 | Novennial Hose |
| 41 | 11854 | Novennial Dress |
| 42 | 11957 | Novennial Boots |
| 43 | 11811 | Destrier Beret |
| 44 | 11812 | Charity Cap |
| 45 | 11861 | Hikogami Yukata |
| 46 | 11862 | Himegami Yukata |
| 47 | 3676 | Celestial Globe |
| 48 | 18879 | Rounsey Wand |
| 49 | 3647 | Spook-a-Swirl |
| 50 | 3648 | Choc. Grumpkin |
| 51 | 3649 | Harvest Horror |
| 52 | 3677 | Spinet |
| 53 | 18880 | Maestro's Baton |
| 54 | 18863 | Dream Bell |
| 55 | 18864 | Dream Bell +1 |
| 56 | 15178 | Dream Hat |
| 57 | 14519 | Dream Robe |
| 58 | 10382 | Dream Mittens |
| 59 | 11965 | Dream Trousers |
| 60 | 11967 | Dream Pants |
| 61 | 15752 | Dream Boots |
| 62 | 15179 | Dream Hat +1 |
| 63 | 14520 | Dream Robe +1 |
| 64 | 10383 | Dream Mittens +1 |
| 65 | 11966 | Dream Trousers +1 |
| 66 | 11968 | Dream Pants +1 |
| 67 | 15753 | Dream Boots +1 |
| 68 | 10875 | Snowman Cap |
| 69 | 3619 | Cour. des Etoiles |
| 70 | 3620 | Silberkranz |
| 71 | 3621 | Leafberry Wreath |
| 72 | 3650 | Prinseggstarta |
| 73 | 3652 | Memorial Cake |
| 74 | 10430 | Decennial Crown |
| 75 | 10251 | Decennial Coat |
| 76 | 10593 | Decennial Tights |
| 77 | 10431 | Decennial Tiara |
| 78 | 10252 | Decennial Dress |
| 79 | 10594 | Decennial Hose |
| 80 | 10432 | Decennial Crown +1 |
| 81 | 10253 | Decennial Coat +1 |
| 82 | 10595 | Decennial Tights +1 |
| 83 | 10433 | Decennial Tiara +1 |
| 84 | 10254 | Decennial Dress +1 |
| 85 | 10596 | Decennial Hose +1 |
| 86 | 10429 | Moogle Masque |
| 87 | 10250 | Moogle Suit |
| 88 | 17031 | Shell Scepter |
| 89 | 17032 | Gobbie Gavel |
| 90 | 10807 | Mandraguard |
| 91 | 18881 | Melomane Mallet |
| 92 | 10256 | Marine Gilet |
| 93 | 10330 | Marine Boxers |
| 94 | 10257 | Marine Top |
| 95 | 10331 | Marine Shorts |
| 96 | 10258 | Woodsy Gilet |
| 97 | 10332 | Woodsy Boxers |
| 98 | 10259 | Woodsy Top |
| 99 | 10333 | Woodsy Shorts |
| 100 | 10260 | Creek Maillot |
| 101 | 10334 | Creek Boxers |
| 102 | 10261 | Creek Top |
| 103 | 10335 | Creek Shorts |
| 104 | 10262 | River Top |
| 105 | 10336 | River Shorts |
| 106 | 10263 | Dune Gilet |
| 107 | 10337 | Dune Boxers |
| 108 | 10264 | Marine Gilet +1 |
| 109 | 10338 | Marine Boxers +1 |
| 110 | 10265 | Marine Top +1 |
| 111 | 10339 | Marine Shorts +1 |
| 112 | 10266 | Woodsy Gilet +1 |
| 113 | 10340 | Woodsy Boxers +1 |
| 114 | 10267 | Woodsy Top +1 |
| 115 | 10341 | Woodsy Shorts +1 |
| 116 | 10268 | Creek Maillot +1 |
| 117 | 10342 | Creek Boxers +1 |
| 118 | 10269 | Creek Top +1 |
| 119 | 10343 | Creek Shorts +1 |
| 120 | 10270 | River Top +1 |
| 121 | 10344 | River Shorts +1 |
| 122 | 10271 | Dune Gilet +1 |
| 123 | 10345 | Dune Boxers +1 |
| 124 | 10446 | Ahriman Cap |
| 125 | 10447 | Pyracmon Cap |
| 126 | 426 | Orchestrion |
| 127 | 10808 | Janus Guard |
| 128 | 3654 | Tender Bouquet |
| 129 | 265 | Adamant. Statue |
| 130 | 266 | Behemoth Statue |
| 131 | 267 | Fafnir Statue |
| 132 | 269 | S. Lord Statue |
| 133 | 270 | Odin Statue |
| 134 | 271 | Alexander Statue |
| 135 | 18464 | Ark Tachi |
| 136 | 18545 | Ark Tabar |
| 137 | 18563 | Ark Scythe |
| 138 | 18912 | Ark Saber |
| 139 | 18913 | Ark Sword |
| 140 | 10293 | Chocobo Shirt |
| 141 | 10809 | Moogle Guard |
| 142 | 10810 | Moogle Guard +1 |
| 143 | 10811 | Chocobo Shield |
| 144 | 10812 | Choco. Shield +1 |
| 145 | 27803 | Rustic Maillot |
| 146 | 28086 | Rustic Trunks |
| 147 | 27804 | Shoal Maillot |
| 148 | 28087 | Shoal Trunks |
| 149 | 27805 | Rustic Maillot +1 |
| 150 | 28088 | Rustic Trunks +1 |
| 151 | 27806 | Shoal Maillot +1 |
| 152 | 28089 | Shoal Trunks +1 |
| 153 | 27765 | Chocobo Masque |
| 154 | 27911 | Chocobo Suit |
| 155 | 27760 | Chocobo Masque +1 |
| 156 | 27906 | Chocobo Suit +1 |
| 157 | 27759 | Korrigan Beret |
| 158 | 28661 | Glinting Shield |
| 159 | 286 | Nanaa Mihgo Statue |
| 160 | 27757 | Bomb Masque |
| 161 | 27758 | Bomb Masque +1 |
| 162 | 287 | Nanaa Mihgo S. II |
| 163 | 27899 | Alliance Shirt |
| 164 | 28185 | Alliance Pants |
| 165 | 28324 | Alliance Boots |
| 166 | 27898 | Alliance Shirt +1 |
| 167 | 28655 | Slime Shield |
| 168 | 27756 | Slime Cap |
| 169 | 28511 | Slime Earring |
| 170 | 21118 | G. Spriggan Club |
| 171 | 27902 | G. Spriggan Coat |
| 172 | 100 | Okadomatsu |
| 173 | 21117 | Hagoita |
| 174 | 87 | Kadomatsu |
| 175 | 20953 | Escritorio |
| 176 | 21280 | Decazoom Mk-XI |
| 177 | 28652 | Hatchling Shield |
| 178 | 28650 | She-Slime Shield |
| 179 | 27726 | She-Slime Hat |
| 180 | 28509 | She-Slime Earring |
| 181 | 28651 | Metal Slime Shield |
| 182 | 27727 | Metal Slime Hat |
| 183 | 28510 | M. Slime Earring |
| 184 | 27872 | P. Spriggan Coat |
| 185 | 21113 | P. Sprig. Club |
| 186 | 27873 | R. Spriggan Coat |
| 187 | 21114 | R. Sprig. Club |
| 188 | 20532 | Worm Feelers |
| 189 | 20533 | Worm Feelers +1 |
| 190 | 27717 | Worm Masque |
| 191 | 27718 | Worm Masque +1 |

## Slip 12

Storage Slip 12, item ID 29323, 100 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 2033 | War. Mask -1 |
| 1 | 2034 | War. Lorica -1 |
| 2 | 2035 | War. Mufflers -1 |
| 3 | 2036 | War. Cuisses -1 |
| 4 | 2037 | War. Calligae -1 |
| 5 | 2038 | Mel. Crown -1 |
| 6 | 2039 | Mel. Cyclas -1 |
| 7 | 2040 | Mel. Gloves -1 |
| 8 | 2041 | Mel. Hose -1 |
| 9 | 2042 | Mel. Gaiters -1 |
| 10 | 2043 | Clr. Cap -1 |
| 11 | 2044 | Clr. Bliaut -1 |
| 12 | 2045 | Clr. Mitts -1 |
| 13 | 2046 | Clr. Pantaln. -1 |
| 14 | 2047 | Clr. Duckbills -1 |
| 15 | 2048 | Src. Petasos -1 |
| 16 | 2049 | Src. Coat -1 |
| 17 | 2050 | Src. Gloves -1 |
| 18 | 2051 | Src. Tonban -1 |
| 19 | 2052 | Src. Sabots -1 |
| 20 | 2053 | Dls. Chapeau -1 |
| 21 | 2054 | Dls. Tabard -1 |
| 22 | 2055 | Dls. Gloves -1 |
| 23 | 2056 | Dls. Tights -1 |
| 24 | 2057 | Dls. Boots -1 |
| 25 | 2058 | Asn. Bonnet -1 |
| 26 | 2059 | Asn. Vest -1 |
| 27 | 2060 | Asn. Armlets -1 |
| 28 | 2061 | Asn. Culotte -1 |
| 29 | 2062 | Asn. Poulaines -1 |
| 30 | 2063 | Vlr. Coronet -1 |
| 31 | 2064 | Vlr. Surcoat -1 |
| 32 | 2065 | Vlr. Gauntlets -1 |
| 33 | 2066 | Vlr. Breeches -1 |
| 34 | 2067 | Vlr. Leggings -1 |
| 35 | 2068 | Abs. Burgeonet -1 |
| 36 | 2069 | Abs. Cuirass -1 |
| 37 | 2070 | Abs. Gauntlets -1 |
| 38 | 2071 | Abs. Flanchard -1 |
| 39 | 2072 | Abs. Sollerets -1 |
| 40 | 2073 | Mst. Helm -1 |
| 41 | 2074 | Mst. Jackcoat -1 |
| 42 | 2075 | Mst. Gloves -1 |
| 43 | 2076 | Mst. Trousers -1 |
| 44 | 2077 | Mst. Gaiters -1 |
| 45 | 2078 | Brd. Roundlet -1 |
| 46 | 2079 | Brd. Jstcorps -1 |
| 47 | 2080 | Brd. Cuffs -1 |
| 48 | 2081 | Brd. Cannions -1 |
| 49 | 2082 | Brd. Slippers -1 |
| 50 | 2083 | Sct. Beret -1 |
| 51 | 2084 | Sct. Jerkin -1 |
| 52 | 2085 | Sct. Bracers -1 |
| 53 | 2086 | Sct. Braccae -1 |
| 54 | 2087 | Sct. Socks -1 |
| 55 | 2088 | Sao. Kabuto -1 |
| 56 | 2089 | Sao. Domaru -1 |
| 57 | 2090 | Sao. Kote -1 |
| 58 | 2091 | Sao. Haidate -1 |
| 59 | 2092 | Sao. Sune-Ate -1 |
| 60 | 2093 | Kog. Hatsuburi -1 |
| 61 | 2094 | Kog. Chainmail -1 |
| 62 | 2095 | Kog. Tekko -1 |
| 63 | 2096 | Kog. Hakama -1 |
| 64 | 2097 | Kog. Kyahan -1 |
| 65 | 2098 | Wym. Armet -1 |
| 66 | 2099 | Wym. Mail -1 |
| 67 | 2100 | Wym. Fng. Gnt. -1 |
| 68 | 2101 | Wym. Brais -1 |
| 69 | 2102 | Wym. Greaves -1 |
| 70 | 2103 | Smn. Horn -1 |
| 71 | 2104 | Smn. Doublet -1 |
| 72 | 2105 | Smn. Bracers -1 |
| 73 | 2106 | Smn. Spats -1 |
| 74 | 2107 | Smn. Pigaches -1 |
| 75 | 2662 | Mirage Keffiyeh -1 |
| 76 | 2663 | Mirage Jubbah -1 |
| 77 | 2664 | Mrg. Bazubands -1 |
| 78 | 2665 | Mirage Shalwar -1 |
| 79 | 2666 | Mirage Charuqs -1 |
| 80 | 2667 | Comm. Tricorne -1 |
| 81 | 2668 | Comm. Frac -1 |
| 82 | 2669 | Comm. Gants -1 |
| 83 | 2670 | Comm. Trews -1 |
| 84 | 2671 | Comm. Bottes -1 |
| 85 | 2672 | Pantin Taj -1 |
| 86 | 2673 | Pantin Tobe -1 |
| 87 | 2674 | Ptn. Dastanas -1 |
| 88 | 2675 | Ptn. Churidars -1 |
| 89 | 2676 | Ptn. Babouches -1 |
| 90 | 2718 | Etoile Tiara -1 |
| 91 | 2719 | Etoile Casaque -1 |
| 92 | 2720 | Etoile Bangles -1 |
| 93 | 2721 | Etoile Tights -1 |
| 94 | 2722 | Etoile Toe Shoes -1 |
| 95 | 2723 | Argute M.board -1 |
| 96 | 2724 | Argute Gown -1 |
| 97 | 2725 | Argute Bracers -1 |
| 98 | 2726 | Argute Pants -1 |
| 99 | 2727 | Argute Loafers -1 |

## Slip 13

Storage Slip 13, item ID 29324, 100 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 10650 | War. Mask +2 |
| 1 | 10670 | War. Lorica +2 |
| 2 | 10690 | War. Mufflers +2 |
| 3 | 10710 | War. Cuisses +2 |
| 4 | 10730 | War. Calligae +2 |
| 5 | 10651 | Mel. Crown +2 |
| 6 | 10671 | Mel. Cyclas +2 |
| 7 | 10691 | Mel. Gloves +2 |
| 8 | 10711 | Mel. Hose +2 |
| 9 | 10731 | Mel. Gaiters +2 |
| 10 | 10652 | Clr. Cap +2 |
| 11 | 10672 | Clr. Bliaut +2 |
| 12 | 10692 | Clr. Mitts +2 |
| 13 | 10712 | Clr. Pantaln. +2 |
| 14 | 10732 | Clr. Duckbills +2 |
| 15 | 10653 | Src. Petasos +2 |
| 16 | 10673 | Src. Coat +2 |
| 17 | 10693 | Src. Gloves +2 |
| 18 | 10713 | Src. Tonban +2 |
| 19 | 10733 | Src. Sabots +2 |
| 20 | 10654 | Dls. Chapeau +2 |
| 21 | 10674 | Dls. Tabard +2 |
| 22 | 10694 | Dls. Gloves +2 |
| 23 | 10714 | Dls. Tights +2 |
| 24 | 10734 | Dls. Boots +2 |
| 25 | 10655 | Asn. Bonnet +2 |
| 26 | 10675 | Asn. Vest +2 |
| 27 | 10695 | Asn. Armlets +2 |
| 28 | 10715 | Asn. Culottes +2 |
| 29 | 10735 | Asn. Poulaines +2 |
| 30 | 10656 | Vlr. Coronet +2 |
| 31 | 10676 | Vlr. Surcoat +2 |
| 32 | 10696 | Vlr. Gauntlets +2 |
| 33 | 10716 | Vlr. Breeches +2 |
| 34 | 10736 | Vlr. Leggings +2 |
| 35 | 10657 | Abs. Burgeonet +2 |
| 36 | 10677 | Abs. Cuirass +2 |
| 37 | 10697 | Abs. Gauntlets +2 |
| 38 | 10717 | Abs. Flanchard +2 |
| 39 | 10737 | Abs. Sollerets +2 |
| 40 | 10658 | Mst. Helm +2 |
| 41 | 10678 | Mst. Jackcoat +2 |
| 42 | 10698 | Mst. Gloves +2 |
| 43 | 10718 | Mst. Trousers +2 |
| 44 | 10738 | Mst. Gaiters +2 |
| 45 | 10659 | Brd. Roundlet +2 |
| 46 | 10679 | Brd. Jstcorps +2 |
| 47 | 10699 | Brd. Cuffs +2 |
| 48 | 10719 | Brd. Cannions +2 |
| 49 | 10739 | Brd. Slippers +2 |
| 50 | 10660 | Sct. Beret +2 |
| 51 | 10680 | Sct. Jerkin +2 |
| 52 | 10700 | Sct. Bracers +2 |
| 53 | 10720 | Sct. Braccae +2 |
| 54 | 10740 | Sct. Socks +2 |
| 55 | 10661 | Sao. Kabuto +2 |
| 56 | 10681 | Sao. Domaru +2 |
| 57 | 10701 | Sao. Kote +2 |
| 58 | 10721 | Sao. Haidate +2 |
| 59 | 10741 | Sao. Sune-Ate +2 |
| 60 | 10662 | Kog. Hatsuburi +2 |
| 61 | 10682 | Kog. Chainmail +2 |
| 62 | 10702 | Kog. Tekko +2 |
| 63 | 10722 | Kog. Hakama +2 |
| 64 | 10742 | Kog. Kyahan +2 |
| 65 | 10663 | Wym. Armet +2 |
| 66 | 10683 | Wym. Mail +2 |
| 67 | 10703 | Wym. Fng. Gnt. +2 |
| 68 | 10723 | Wym. Brais +2 |
| 69 | 10743 | Wym. Greaves +2 |
| 70 | 10664 | Smn. Horn +2 |
| 71 | 10684 | Smn. Doublet +2 |
| 72 | 10704 | Smn. Bracers +2 |
| 73 | 10724 | Smn. Spats +2 |
| 74 | 10744 | Smn. Pigaches +2 |
| 75 | 10665 | Mirage Keffiyeh +2 |
| 76 | 10685 | Mirage Jubbah +2 |
| 77 | 10705 | Mrg. Bazubands +2 |
| 78 | 10725 | Mirage Shalwar +2 |
| 79 | 10745 | Mirage Charuqs +2 |
| 80 | 10666 | Comm. Tricorne +2 |
| 81 | 10686 | Comm. Frac +2 |
| 82 | 10706 | Comm. Gants +2 |
| 83 | 10726 | Comm. Trews +2 |
| 84 | 10746 | Comm. Bottes +2 |
| 85 | 10667 | Pantin Taj +2 |
| 86 | 10687 | Pantin Tobe +2 |
| 87 | 10707 | Pantin Dastanas +2 |
| 88 | 10727 | Ptn. Churidars +2 |
| 89 | 10747 | Ptn. Babouches +2 |
| 90 | 10668 | Etoile Tiara +2 |
| 91 | 10688 | Etoile Casaque +2 |
| 92 | 10708 | Etoile Bangles +2 |
| 93 | 10728 | Etoile Tights +2 |
| 94 | 10748 | Etoile Toe Shoes +2 |
| 95 | 10669 | Argute M.board +2 |
| 96 | 10689 | Argute Gown +2 |
| 97 | 10709 | Argute Bracers +2 |
| 98 | 10729 | Argute Pants +2 |
| 99 | 10749 | Argute Loafers +2 |

## Slip 14

Storage Slip 14, item ID 29325, 125 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 10901 | Phorcys Salade |
| 1 | 10474 | Phorcys Korazin |
| 2 | 10523 | Phorcys Mitts |
| 3 | 10554 | Phorcys Dirs |
| 4 | 10620 | Phorcys Schuhs |
| 5 | 10906 | Thaumas Hat |
| 6 | 10479 | Thaumas Coat |
| 7 | 10528 | Thaumas Gloves |
| 8 | 10559 | Thaumas Kecks |
| 9 | 10625 | Thaumas Nails |
| 10 | 10911 | Nares Cap |
| 11 | 10484 | Nares Saio |
| 12 | 10533 | Nares Cuffs |
| 13 | 10564 | Nares Trews |
| 14 | 10630 | Nares Clogs |
| 15 | 19799 | Herja's Fork |
| 16 | 18916 | Heimdall's Doom |
| 17 | 10442 | Laeradr Helm |
| 18 | 10280 | Laeradr Breastplate |
| 19 | 27648 | Ares' Mask +1 |
| 20 | 27788 | Ares' Cuirass +1 |
| 21 | 27928 | Ares' Gauntlets +1 |
| 22 | 28071 | Ares' Flanchard +1 |
| 23 | 28208 | Ares' Sollerets +1 |
| 24 | 27649 | Skadi's Visor +1 |
| 25 | 27789 | Skadi's Cuirie +1 |
| 26 | 27929 | Skd. Bazubands +1 |
| 27 | 28072 | Skd. Chausses +1 |
| 28 | 28209 | Skd. Jambeaux +1 |
| 29 | 27650 | Usk. Somen +1 |
| 30 | 27790 | Usk. Haramaki +1 |
| 31 | 27930 | Usk. Gote +1 |
| 32 | 28073 | Usk. Hizayoroi +1 |
| 33 | 28210 | Usk. Sune-Ate +1 |
| 34 | 27651 | Marduk's Tiara +1 |
| 35 | 27791 | Marduk's Jubbah +1 |
| 36 | 27931 | Mdk. Dastanas +1 |
| 37 | 28074 | Mdk. Shalwar +1 |
| 38 | 28211 | Mdk. Crackows +1 |
| 39 | 27652 | Mor. Coronal +1 |
| 40 | 27792 | Morrigan's Robe +1 |
| 41 | 27932 | Morrigan's Cuffs +1 |
| 42 | 28075 | Morrigan's Slops +1 |
| 43 | 28212 | Morrigan's Pgch. +1 |
| 44 | 27653 | Ker's Mask |
| 45 | 27793 | Ker's Cuirass |
| 46 | 27933 | Ker's Gauntlets |
| 47 | 28076 | Ker's Flanchard |
| 48 | 28213 | Ker's Sollerets |
| 49 | 27654 | Sigyn's Visor |
| 50 | 27794 | Sigyn's Cuirie |
| 51 | 27934 | Sigyn's Bazubands |
| 52 | 28077 | Sigyn's Chausses |
| 53 | 28214 | Sigyn's Jambeaux |
| 54 | 27655 | Omodaka Somen |
| 55 | 27795 | Omodaka Haramaki |
| 56 | 27935 | Omodaka Gote |
| 57 | 28078 | Omo. Hizayoroi |
| 58 | 28215 | Omo. Sune-Ate |
| 59 | 27656 | Nabu's Tiara |
| 60 | 27796 | Nabu's Jubbah |
| 61 | 27936 | Nabu's Dastanas |
| 62 | 28079 | Nabu's Shalwar |
| 63 | 28216 | Nabu's Crackows |
| 64 | 27657 | Fea's Coronal |
| 65 | 27797 | Fea's Robe |
| 66 | 27937 | Fea's Cuffs |
| 67 | 28080 | Fea's Slops |
| 68 | 28217 | Fea's Pigaches |
| 69 | 27658 | Ate's Mask |
| 70 | 27798 | Ate's Cuirass |
| 71 | 27938 | Ate's Gauntlets |
| 72 | 28081 | Ate's Flanchard |
| 73 | 28218 | Ate's Sollerets |
| 74 | 27659 | Idi's Mask |
| 75 | 27799 | Idi's Jerkin |
| 76 | 27939 | Idi's Gloves |
| 77 | 28082 | Idi's Trousers |
| 78 | 28219 | Idi's Ledelsens |
| 79 | 27660 | Genta Kabuto |
| 80 | 27800 | Genta Hara-Ate |
| 81 | 27940 | Genta Gote |
| 82 | 28083 | Genta-no-Hakama |
| 83 | 28220 | Genta Sune-Ate |
| 84 | 27661 | Namru's Tiara |
| 85 | 27801 | Namru's Jubbah |
| 86 | 27941 | Namru's Dastanas |
| 87 | 28084 | Namru's Shalwar |
| 88 | 28221 | Namru's Crackows |
| 89 | 27662 | Neit's Crown |
| 90 | 27802 | Neit's Coat |
| 91 | 27942 | Neit's Cuffs |
| 92 | 28085 | Neit's Slops |
| 93 | 28222 | Neit's Pigaches |
| 94 | 21510 | Voluspa Knuckles |
| 95 | 21566 | Voluspa Knife |
| 96 | 21622 | Voluspa Sword |
| 97 | 21665 | Voluspa Blade |
| 98 | 21712 | Voluspa Axe |
| 99 | 21769 | Voluspa Chopper |
| 100 | 21822 | Voluspa Scythe |
| 101 | 21864 | Voluspa Lance |
| 102 | 21912 | Voluspa Katana |
| 103 | 21976 | Voluspa Tachi |
| 104 | 22006 | Voluspa Hammer |
| 105 | 22088 | Voluspa Pole |
| 106 | 22133 | Voluspa Bow |
| 107 | 22144 | Voluspa Gun |
| 108 | 22219 | Voluspa Grip |
| 109 | 26413 | Voluspa Shield |
| 110 | 23738 | Hervor Galea |
| 111 | 23741 | Hervor Haubert |
| 112 | 23744 | Hervor Mouffles |
| 113 | 23747 | Hervor Brayettes |
| 114 | 23750 | Hervor Sollerets |
| 115 | 23739 | Heidrek Mask |
| 116 | 23742 | Heidrek Harness |
| 117 | 23745 | Heidrek Gloves |
| 118 | 23748 | Heidrek Brais |
| 119 | 23751 | Heidrek Boots |
| 120 | 23740 | Angantyr Beret |
| 121 | 23743 | Angantyr Robe |
| 122 | 23746 | Angantyr Mittens |
| 123 | 23749 | Angantyr Tights |
| 124 | 23752 | Angantyr Boots |

## Slip 15

Storage Slip 15, item ID 29326, 105 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 27663 | Pummeler's Mask |
| 1 | 27807 | Pummeler's Lorica |
| 2 | 27943 | Pumm. Mufflers |
| 3 | 28090 | Pumm. Cuisses |
| 4 | 28223 | Pumm. Calligae |
| 5 | 27664 | Anchorite's Crown |
| 6 | 27808 | Anchorite's Cyclas |
| 7 | 27944 | Anchorite's Gloves |
| 8 | 28091 | Anchorite's Hose |
| 9 | 28224 | Anch. Gaiters |
| 10 | 27665 | Theophany Cap |
| 11 | 27809 | Theo. Bliaut |
| 12 | 27945 | Theophany Mitts |
| 13 | 28092 | Theo. Pantaloons |
| 14 | 28225 | Theo. Duckbills |
| 15 | 27666 | Spae. Petasos |
| 16 | 27810 | Spaekona's Coat |
| 17 | 27946 | Spaekona's Gloves |
| 18 | 28093 | Spaekona's Tonban |
| 19 | 28226 | Spaekona's Sabots |
| 20 | 27667 | Atrophy Chapeau |
| 21 | 27811 | Atrophy Tabard |
| 22 | 27947 | Atrophy Gloves |
| 23 | 28094 | Atrophy Tights |
| 24 | 28227 | Atrophy Boots |
| 25 | 27668 | Pillager's Bonnet |
| 26 | 27812 | Pillager's Vest |
| 27 | 27948 | Pillager's Armlets |
| 28 | 28095 | Pillager's Culottes |
| 29 | 28228 | Pillager's Poulaines |
| 30 | 27669 | Rev. Coronet |
| 31 | 27813 | Reverence Surcoat |
| 32 | 27949 | Rev. Gauntlets |
| 33 | 28096 | Rev. Breeches |
| 34 | 28229 | Rev. Leggings |
| 35 | 27670 | Ignominy Burgeonet |
| 36 | 27814 | Ignominy Cuirass |
| 37 | 27950 | Igno. Gauntlets |
| 38 | 28097 | Ignominy Flanchard |
| 39 | 28230 | Igno. Sollerets |
| 40 | 27671 | Totemic Helm |
| 41 | 27815 | Totemic Jackcoat |
| 42 | 27951 | Totemic Gloves |
| 43 | 28098 | Totemic Trousers |
| 44 | 28231 | Totemic Gaiters |
| 45 | 27672 | Brioso Roundlet |
| 46 | 27816 | Brioso Just. |
| 47 | 27952 | Brioso Cuffs |
| 48 | 28099 | Brioso Cannions |
| 49 | 28232 | Brioso Slippers |
| 50 | 27673 | Orion Beret |
| 51 | 27817 | Orion Jerkin |
| 52 | 27953 | Orion Bracers |
| 53 | 28100 | Orion Braccae |
| 54 | 28233 | Orion Socks |
| 55 | 27674 | Wakido Kabuto |
| 56 | 27818 | Wakido Domaru |
| 57 | 27954 | Wakido Kote |
| 58 | 28101 | Wakido Haidate |
| 59 | 28234 | Wakido Sune-Ate |
| 60 | 27675 | Hachiya Hatsuburi |
| 61 | 27819 | Hachi. Chainmail |
| 62 | 27955 | Hachiya Tekko |
| 63 | 28102 | Hachiya Hakama |
| 64 | 28235 | Hachiya Kyahan |
| 65 | 27676 | Vishap Armet |
| 66 | 27820 | Vishap Mail |
| 67 | 27956 | Vish. Fin. Gaunt |
| 68 | 28103 | Vishap Brais |
| 69 | 28236 | Vishap Greaves |
| 70 | 27677 | Convoker's Horn |
| 71 | 27821 | Convo. Doublet |
| 72 | 27957 | Con. Bracers |
| 73 | 28104 | Convoker's Spats |
| 74 | 28237 | Con. Pigaches |
| 75 | 27678 | Assim. Keffiyeh |
| 76 | 27822 | Assim. Jubbah |
| 77 | 27958 | Assim. Bazu. |
| 78 | 28105 | Assim. Shalwar |
| 79 | 28238 | Assim. Charuqs |
| 80 | 27679 | Laksa. Tricorne |
| 81 | 27823 | Laksa. Frac |
| 82 | 27959 | Laksa. Gants |
| 83 | 28106 | Laksa. Trews |
| 84 | 28239 | Laksa. Bottes |
| 85 | 27680 | Foire Taj |
| 86 | 27824 | Foire Tobe |
| 87 | 27960 | Foire Dastanas |
| 88 | 28107 | Foire Churidars |
| 89 | 28240 | Foire Babouches |
| 90 | 27681 | Maxixi Tiara |
| 91 | 27825 | Maxixi Casaque |
| 92 | 27961 | Maxixi Bangles |
| 93 | 28108 | Maxixi Tights |
| 94 | 28241 | Maxixi Toe Shoes |
| 95 | 27682 | Maxixi Tiara |
| 96 | 27826 | Maxixi Casaque |
| 97 | 27962 | Maxixi Bangles |
| 98 | 28109 | Maxixi Tights |
| 99 | 28242 | Maxixi Toe Shoes |
| 100 | 27683 | Acad. Mortarboard |
| 101 | 27827 | Academic's Gown |
| 102 | 27963 | Acad. Bracers |
| 103 | 28110 | Academic's Pants |
| 104 | 28243 | Acad. Loafers |

## Slip 16

Storage Slip 16, item ID 29327, 115 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 27684 | Pumm. Mask +1 |
| 1 | 27828 | Pumm. Lorica +1 |
| 2 | 27964 | Pumm. Mufflers +1 |
| 3 | 28111 | Pumm. Cuisses +1 |
| 4 | 28244 | Pumm. Calligae +1 |
| 5 | 27685 | Anchor. Crown +1 |
| 6 | 27829 | Anch. Cyclas +1 |
| 7 | 27965 | Anch. Gloves +1 |
| 8 | 28112 | Anch. Hose +1 |
| 9 | 28245 | Anch. Gaiters +1 |
| 10 | 27686 | Theo. Cap +1 |
| 11 | 27830 | Theo. Bliaut +1 |
| 12 | 27966 | Theo. Mitts +1 |
| 13 | 28113 | Theo. Pant. +1 |
| 14 | 28246 | Theo. Duckbills +1 |
| 15 | 27687 | Spae. Petasos +1 |
| 16 | 27831 | Spae. Coat +1 |
| 17 | 27967 | Spae. Gloves +1 |
| 18 | 28114 | Spae. Tonban +1 |
| 19 | 28247 | Spae. Sabots +1 |
| 20 | 27688 | Atro. Chapeau +1 |
| 21 | 27832 | Atrophy Tabard +1 |
| 22 | 27968 | Atrophy Gloves +1 |
| 23 | 28115 | Atrophy Tights +1 |
| 24 | 28248 | Atrophy Boots +1 |
| 25 | 27689 | Pill. Bonnet +1 |
| 26 | 27833 | Pillager's Vest +1 |
| 27 | 27969 | Pill. Armlets +1 |
| 28 | 28116 | Pill. Culottes +1 |
| 29 | 28249 | Pill. Poulaines +1 |
| 30 | 27690 | Rev. Coronet +1 |
| 31 | 27834 | Rev. Surcoat +1 |
| 32 | 27970 | Rev. Gauntlets +1 |
| 33 | 28117 | Rev. Breeches +1 |
| 34 | 28250 | Rev. Leggings +1 |
| 35 | 27691 | Igno. Burgeonet +1 |
| 36 | 27835 | Igno. Cuirass +1 |
| 37 | 27971 | Igno. Gauntlets +1 |
| 38 | 28118 | Igno. Flan. +1 |
| 39 | 28251 | Igno. Sollerets +1 |
| 40 | 27692 | Totemic Helm +1 |
| 41 | 27836 | Tot. Jackcoat +1 |
| 42 | 27972 | Tot. Gloves +1 |
| 43 | 28119 | Tot. Trousers +1 |
| 44 | 28252 | Tot. Gaiters +1 |
| 45 | 27693 | Brioso Roundlet +1 |
| 46 | 27837 | Brioso Just. +1 |
| 47 | 27973 | Brioso Cuffs +1 |
| 48 | 28120 | Brioso Cann. +1 |
| 49 | 28253 | Brioso Slippers +1 |
| 50 | 27694 | Orion Beret +1 |
| 51 | 27838 | Orion Jerkin +1 |
| 52 | 27974 | Orion Bracers +1 |
| 53 | 28121 | Orion Braccae +1 |
| 54 | 28254 | Orion Socks +1 |
| 55 | 27695 | Wakido Kabuto +1 |
| 56 | 27839 | Wakido Domaru +1 |
| 57 | 27975 | Wakido Kote +1 |
| 58 | 28122 | Wakido Haidate +1 |
| 59 | 28255 | Waki. Sune-Ate +1 |
| 60 | 27696 | Hachi. Hatsu. +1 |
| 61 | 27840 | Hachi. Chain. +1 |
| 62 | 27976 | Hachiya Tekko +1 |
| 63 | 28123 | Hachi. Hakama +1 |
| 64 | 28256 | Hachi. Kyahan +1 |
| 65 | 27697 | Vishap Armet +1 |
| 66 | 27841 | Vishap Mail +1 |
| 67 | 27977 | Vishap F. G. +1 |
| 68 | 28124 | Vishap Brais +1 |
| 69 | 28257 | Vishap Greaves +1 |
| 70 | 27698 | Con. Horn +1 |
| 71 | 27842 | Con. Doublet +1 |
| 72 | 27978 | Con. Bracers +1 |
| 73 | 28125 | Con. Spats +1 |
| 74 | 28258 | Con. Pigaches +1 |
| 75 | 27699 | Assim. Keffiyeh +1 |
| 76 | 27843 | Assim. Jubbah +1 |
| 77 | 27979 | Assim. Bazu. +1 |
| 78 | 28126 | Assim. Shalwar +1 |
| 79 | 28259 | Assim. Charuqs +1 |
| 80 | 27700 | Laksa. Tricorne +1 |
| 81 | 27844 | Laksa. Frac +1 |
| 82 | 27980 | Laksa. Gants +1 |
| 83 | 28127 | Laksa. Trews +1 |
| 84 | 28260 | Laksa. Bottes +1 |
| 85 | 27701 | Foire Taj +1 |
| 86 | 27845 | Foire Tobe +1 |
| 87 | 27981 | Foire Dastanas +1 |
| 88 | 28128 | Foire Churidars +1 |
| 89 | 28261 | Foire Bab. +1 |
| 90 | 27702 | Maxixi Tiara +1 |
| 91 | 27846 | Maxixi Casaque +1 |
| 92 | 27982 | Maxixi Bangles +1 |
| 93 | 28129 | Maxixi Tights +1 |
| 94 | 28262 | Maxixi Toe Shoes +1 |
| 95 | 27703 | Maxixi Tiara +1 |
| 96 | 27847 | Maxixi Casaque +1 |
| 97 | 27983 | Maxixi Bangles +1 |
| 98 | 28130 | Maxixi Tights +1 |
| 99 | 28263 | Maxixi Toe Shoes +1 |
| 100 | 27704 | Acad. Mortar. +1 |
| 101 | 27848 | Acad. Gown +1 |
| 102 | 27984 | Acad. Bracers +1 |
| 103 | 28131 | Acad. Pants +1 |
| 104 | 28264 | Acad. Loafers +1 |
| 105 | 27705 | Geo. Galero +1 |
| 106 | 27849 | Geo. Tunic +1 |
| 107 | 27985 | Geo. Mitaines +1 |
| 108 | 28132 | Geo. Pants +1 |
| 109 | 28265 | Geo. Sandals +1 |
| 110 | 27706 | Rune. Bandeau +1 |
| 111 | 27850 | Runeist Coat +1 |
| 112 | 27986 | Runeist Mitons +1 |
| 113 | 28133 | Rune. Trousers +1 |
| 114 | 28266 | Runeist Bottes +1 |

## Slip 17

Storage Slip 17, item ID 29328, 110 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 26624 | Agoge Mask |
| 1 | 26800 | Agoge Lorica |
| 2 | 26976 | Agoge Mufflers |
| 3 | 27152 | Agoge Cuisses |
| 4 | 27328 | Agoge Calligae |
| 5 | 26626 | Hes. Crown |
| 6 | 26802 | Hes. Cyclas |
| 7 | 26978 | Hes. Gloves |
| 8 | 27154 | Hes. Hose |
| 9 | 27330 | Hes. Gaiters |
| 10 | 26628 | Piety Cap |
| 11 | 26804 | Piety Bliaut |
| 12 | 26980 | Piety Mitts |
| 13 | 27156 | Piety Pantaloons |
| 14 | 27332 | Piety Duckbills |
| 15 | 26630 | Arch. Petasos |
| 16 | 26806 | Arch. Coat |
| 17 | 26982 | Arch. Gloves |
| 18 | 27158 | Arch. Tonban |
| 19 | 27334 | Arch. Sabots |
| 20 | 26632 | Vitiation Chapeau |
| 21 | 26808 | Vitiation Tabard |
| 22 | 26984 | Vitiation Gloves |
| 23 | 27160 | Vitiation Tights |
| 24 | 27336 | Vitiation Boots |
| 25 | 26634 | Plun. Bonnet |
| 26 | 26810 | Plunderer's Vest |
| 27 | 26986 | Plun. Armlets |
| 28 | 27162 | Plun. Culottes |
| 29 | 27338 | Plun. Poulaines |
| 30 | 26636 | Cab. Coronet |
| 31 | 26812 | Cab. Surcoat |
| 32 | 26988 | Cab. Gauntlets |
| 33 | 27164 | Cab. Breeches |
| 34 | 27340 | Cab. Leggings |
| 35 | 26638 | Fallen's Burgeonet |
| 36 | 26814 | Fallen's Cuirass |
| 37 | 26990 | Fall. Fin. Gaunt. |
| 38 | 27166 | Fallen's Flanchard |
| 39 | 27342 | Fallen's Sollerets |
| 40 | 26640 | Ankusa Helm |
| 41 | 26816 | Ankusa Jackcoat |
| 42 | 26992 | Ankusa Gloves |
| 43 | 27168 | Ankusa Trousers |
| 44 | 27344 | Ankusa Gaiters |
| 45 | 26642 | Bihu Roundlet |
| 46 | 26818 | Bihu Justaucorps |
| 47 | 26994 | Bihu Cuffs |
| 48 | 27170 | Bihu Cannions |
| 49 | 27346 | Bihu Slippers |
| 50 | 26644 | Arcadian Beret |
| 51 | 26820 | Arcadian Jerkin |
| 52 | 26996 | Arcadian Bracers |
| 53 | 27172 | Arcadian Braccae |
| 54 | 27348 | Arcadian Socks |
| 55 | 26646 | Sakonji Kabuto |
| 56 | 26822 | Sakonji Domaru |
| 57 | 26998 | Sakonji Kote |
| 58 | 27174 | Sakonji Haidate |
| 59 | 27350 | Sakonji Sune-Ate |
| 60 | 26648 | Mochi. Hatsuburi |
| 61 | 26824 | Mochi. Chainmail |
| 62 | 27000 | Mochizuki Tekko |
| 63 | 27176 | Mochizuki Hakama |
| 64 | 27352 | Mochizuki Kyahan |
| 65 | 26650 | Ptero. Armet |
| 66 | 26826 | Pteroslaver Mail |
| 67 | 27002 | Ptero. Fin. Gaunt. |
| 68 | 27178 | Pteroslaver Brais |
| 69 | 27354 | Ptero. Greaves |
| 70 | 26652 | Glyphic Horn |
| 71 | 26828 | Glyphic Doublet |
| 72 | 27004 | Glyphic Bracers |
| 73 | 27180 | Glyphic Spats |
| 74 | 27356 | Glyphic Pigaches |
| 75 | 26654 | Luhlaza Keffiyeh |
| 76 | 26830 | Luhlaza Jubbah |
| 77 | 27006 | Luhlaza Bazubands |
| 78 | 27182 | Luhlaza Shalwar |
| 79 | 27358 | Luhlaza Charuqs |
| 80 | 26656 | Lanun Tricorne |
| 81 | 26832 | Lanun Frac |
| 82 | 27008 | Lanun Gants |
| 83 | 27184 | Lanun Trews |
| 84 | 27360 | Lanun Bottes |
| 85 | 26658 | Pitre Taj |
| 86 | 26834 | Pitre Tobe |
| 87 | 27010 | Pitre Dastanas |
| 88 | 27186 | Pitre Churidars |
| 89 | 27362 | Pitre Babouches |
| 90 | 26660 | Horos Tiara |
| 91 | 26836 | Horos Casaque |
| 92 | 27012 | Horos Bangles |
| 93 | 27188 | Horos Tights |
| 94 | 27364 | Horos Toe Shoes |
| 95 | 26662 | Peda. M.Board |
| 96 | 26838 | Pedagogy Gown |
| 97 | 27014 | Peda. Bracers |
| 98 | 27190 | Pedagogy Pants |
| 99 | 27366 | Peda. Loafers |
| 100 | 26664 | Bagua Galero |
| 101 | 26840 | Bagua Tunic |
| 102 | 27016 | Bagua Mitaines |
| 103 | 27192 | Bagua Pants |
| 104 | 27368 | Bagua Sandals |
| 105 | 26666 | Futhark Bandeau |
| 106 | 26842 | Futhark Coat |
| 107 | 27018 | Futhark Mitons |
| 108 | 27194 | Futhark Trousers |
| 109 | 27370 | Futhark Boots |

## Slip 18

Storage Slip 18, item ID 29329, 110 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 26625 | Agoge Mask +1 |
| 1 | 26801 | Agoge Lorica +1 |
| 2 | 26977 | Agoge Mufflers +1 |
| 3 | 27153 | Agoge Cuisses +1 |
| 4 | 27329 | Agoge Calligae +1 |
| 5 | 26627 | Hes. Crown +1 |
| 6 | 26803 | Hes. Cyclas +1 |
| 7 | 26979 | Hes. Gloves +1 |
| 8 | 27155 | Hes. Hose +1 |
| 9 | 27331 | Hes. Gaiters +1 |
| 10 | 26629 | Piety Cap +1 |
| 11 | 26805 | Piety Bliaut +1 |
| 12 | 26981 | Piety Mitts +1 |
| 13 | 27157 | Piety Pantaln. +1 |
| 14 | 27333 | Piety Duckbills +1 |
| 15 | 26631 | Arch. Petasos +1 |
| 16 | 26807 | Arch. Coat +1 |
| 17 | 26983 | Arch. Gloves +1 |
| 18 | 27159 | Arch. Tonban +1 |
| 19 | 27335 | Arch. Sabots +1 |
| 20 | 26633 | Viti. Chapeau +1 |
| 21 | 26809 | Viti. Tabard +1 |
| 22 | 26985 | Viti. Gloves +1 |
| 23 | 27161 | Viti. Tights +1 |
| 24 | 27337 | Vitiation Boots +1 |
| 25 | 26635 | Plun. Bonnet +1 |
| 26 | 26811 | Plunderer's Vest +1 |
| 27 | 26987 | Plun. Armlets +1 |
| 28 | 27163 | Plun. Culottes +1 |
| 29 | 27339 | Plun. Poulaines +1 |
| 30 | 26637 | Cab. Coronet +1 |
| 31 | 26813 | Cab. Surcoat +1 |
| 32 | 26989 | Cab. Gauntlets +1 |
| 33 | 27165 | Cab. Breeches +1 |
| 34 | 27341 | Cab. Leggings +1 |
| 35 | 26639 | Fall. Burgeonet +1 |
| 36 | 26815 | Fall. Cuirass +1 |
| 37 | 26991 | Fall. Fin. Gaunt. +1 |
| 38 | 27167 | Fall. Flanchard +1 |
| 39 | 27343 | Fall. Sollerets +1 |
| 40 | 26641 | Ankusa Helm +1 |
| 41 | 26817 | An. Jackcoat +1 |
| 42 | 26993 | Ankusa Gloves +1 |
| 43 | 27169 | Ankusa Trousers +1 |
| 44 | 27345 | Ankusa Gaiters +1 |
| 45 | 26643 | Bihu Roundlet +1 |
| 46 | 26819 | Bihu Jstcorps +1 |
| 47 | 26995 | Bihu Cuffs +1 |
| 48 | 27171 | Bihu Cannions +1 |
| 49 | 27347 | Bihu Slippers +1 |
| 50 | 26645 | Arcadian Beret +1 |
| 51 | 26821 | Arc. Jerkin +1 |
| 52 | 26997 | Arc. Bracers +1 |
| 53 | 27173 | Arc. Braccae +1 |
| 54 | 27349 | Arcadian Socks +1 |
| 55 | 26647 | Sakonji Kabuto +1 |
| 56 | 26823 | Sakonji Domaru +1 |
| 57 | 26999 | Sakonji Kote +1 |
| 58 | 27175 | Sakonji Haidate +1 |
| 59 | 27351 | Sak. Sune-Ate +1 |
| 60 | 26649 | Mochi. Hatsuburi +1 |
| 61 | 26825 | Mochi. Chainmail +1 |
| 62 | 27001 | Mochizuki Tekko +1 |
| 63 | 27177 | Mochi. Hakama +1 |
| 64 | 27353 | Mochi. Kyahan +1 |
| 65 | 26651 | Ptero. Armet +1 |
| 66 | 26827 | Ptero. Mail +1 |
| 67 | 27003 | Ptero. Fin. G. +1 |
| 68 | 27179 | Ptero. Brais +1 |
| 69 | 27355 | Ptero. Greaves +1 |
| 70 | 26653 | Glyphic Horn +1 |
| 71 | 26829 | Glyphic Doublet +1 |
| 72 | 27005 | Glyphic Bracers +1 |
| 73 | 27181 | Glyphic Spats +1 |
| 74 | 27357 | Glyph. Pigaches +1 |
| 75 | 26655 | Luh. Keffiyeh +1 |
| 76 | 26831 | Luhlaza Jubbah +1 |
| 77 | 27007 | Luh. Bazubands +1 |
| 78 | 27183 | Luhlaza Shalwar +1 |
| 79 | 27359 | Luhlaza Charuqs +1 |
| 80 | 26657 | Lanun Tricorne +1 |
| 81 | 26833 | Lanun Frac +1 |
| 82 | 27009 | Lanun Gants +1 |
| 83 | 27185 | Lanun Trews +1 |
| 84 | 27361 | Lanun Bottes +1 |
| 85 | 26659 | Pitre Taj +1 |
| 86 | 26835 | Pitre Tobe +1 |
| 87 | 27011 | Pitre Dastanas +1 |
| 88 | 27187 | Pitre Churidars +1 |
| 89 | 27363 | Pitre Babouches +1 |
| 90 | 26661 | Horos Tiara +1 |
| 91 | 26837 | Horos Casaque +1 |
| 92 | 27013 | Horos Bangles +1 |
| 93 | 27189 | Horos Tights +1 |
| 94 | 27365 | Horos Toe Shoes +1 |
| 95 | 26663 | Peda. M.Board +1 |
| 96 | 26839 | Peda. Gown +1 |
| 97 | 27015 | Peda. Bracers +1 |
| 98 | 27191 | Peda. Pants +1 |
| 99 | 27367 | Peda. Loafers +1 |
| 100 | 26665 | Bagua Galero +1 |
| 101 | 26841 | Bagua Tunic +1 |
| 102 | 27017 | Bagua Mitaines +1 |
| 103 | 27193 | Bagua Pants +1 |
| 104 | 27369 | Bagua Sandals +1 |
| 105 | 26667 | Fu. Bandeau +1 |
| 106 | 26843 | Futhark Coat +1 |
| 107 | 27019 | Futhark Mitons +1 |
| 108 | 27195 | Futhark Trousers +1 |
| 109 | 27371 | Futhark Boots +1 |

## Slip 19

Storage Slip 19, item ID 29330, 192 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 27715 | Goblin Masque |
| 1 | 27866 | Goblin Suit |
| 2 | 27716 | G. Moogle Masque |
| 3 | 27867 | G. Moogle Suit |
| 4 | 278 | Cardian Statue |
| 5 | 281 | Atomos Statue |
| 6 | 284 | Goobbue Statue |
| 7 | 3680 | Judgment Day |
| 8 | 3681 | Alzadaal Table |
| 9 | 27859 | Kengyu Happi |
| 10 | 28149 | Ken. Hanmomohiki |
| 11 | 27860 | Shokujo Happi |
| 12 | 28150 | Sho. Hanmomohiki |
| 13 | 21107 | Kyuka Uchiwa |
| 14 | 21108 | Kyuka Uchiwa +1 |
| 15 | 27625 | Morbol Shield |
| 16 | 27626 | Cassie's Shield |
| 17 | 26693 | Morbol Cap |
| 18 | 26694 | Cassie's Cap |
| 19 | 26707 | Flan Masque |
| 20 | 26708 | Flan Masque +1 |
| 21 | 27631 | Cait Sith Guard |
| 22 | 27632 | Cait Sith Gua. +1 |
| 23 | 26705 | Mandra. Masque |
| 24 | 26706 | Mandra. Masque +1 |
| 25 | 27854 | Mandra. Suit |
| 26 | 27855 | Mandra. Suit +1 |
| 27 | 26703 | Lyco. Masque |
| 28 | 26704 | Lyco. Masque +1 |
| 29 | 3682 | Sproutling Board |
| 30 | 3683 | Forest. Board |
| 31 | 3684 | Princess Board |
| 32 | 3685 | Empress Board |
| 33 | 3686 | Duelist Board |
| 34 | 3687 | Crystal Board |
| 35 | 3688 | Dancer Board |
| 36 | 3689 | Wizardess Board |
| 37 | 3690 | Fighter Board |
| 38 | 3691 | Guardian Board |
| 39 | 3692 | Stoic Board |
| 40 | 3693 | Lamb Carving |
| 41 | 3694 | Pol. Lamb Carving |
| 42 | 3695 | Cait Sith Car. |
| 43 | 21097 | Leafkin Bopper |
| 44 | 21098 | Leafkin Bopper +1 |
| 45 | 26717 | Cait Sith Cap |
| 46 | 26718 | Cait Sith Cap +1 |
| 47 | 26728 | Frosty Cap |
| 48 | 26719 | Sheep Cap |
| 49 | 26720 | Sheep Cap +1 |
| 50 | 26889 | Heart Apron |
| 51 | 26890 | Heart Apron +1 |
| 52 | 21095 | Heartbeater |
| 53 | 21096 | Heartbeater +1 |
| 54 | 26738 | Leafkin Cap |
| 55 | 26739 | Leafkin Cap +1 |
| 56 | 26729 | Corolla |
| 57 | 26730 | Celeste Cap |
| 58 | 26788 | Rabbit Cap |
| 59 | 26946 | Pupil's Shirt |
| 60 | 27281 | Pupil's Trousers |
| 61 | 27455 | Pupil's Shoes |
| 62 | 26789 | Shobuhouou Kabuto |
| 63 | 3698 | Cherry Tree |
| 64 | 20713 | Excalipoor |
| 65 | 20714 | Excalipoor II |
| 66 | 26798 | Behemoth Masque |
| 67 | 26954 | Behemoth Suit |
| 68 | 26799 | Behe. Masque +1 |
| 69 | 26955 | Behemoth Suit +1 |
| 70 | 3706 | Vana'clock |
| 71 | 26956 | Poroggo Coat |
| 72 | 26957 | Poroggo Coat +1 |
| 73 | 3705 | Far East Hearth |
| 74 | 26964 | Pupil's Camisa |
| 75 | 26965 | Ta Moko |
| 76 | 27291 | Swimming Togs |
| 77 | 26967 | Cossie Top |
| 78 | 27293 | Cossie Bottom |
| 79 | 26966 | Ta Moko +1 |
| 80 | 27292 | Swimming Togs +1 |
| 81 | 26968 | Cossie Top +1 |
| 82 | 27294 | Cossie Bottom +1 |
| 83 | 21153 | Malice Masher |
| 84 | 21154 | Malice Masher +1 |
| 85 | 21086 | Heartstopper |
| 86 | 21087 | Heartstopper +1 |
| 87 | 25606 | Agent Hood |
| 88 | 26974 | Agent Coat |
| 89 | 27111 | Agent Cuffs |
| 90 | 27296 | Agent Pants |
| 91 | 27467 | Agent Boots |
| 92 | 25607 | Starlet Flower |
| 93 | 26975 | Starlet Jabot |
| 94 | 27112 | Starlet Gloves |
| 95 | 27297 | Starlet Skirt |
| 96 | 27468 | Starlet Boots |
| 97 | 14195 | Waders |
| 98 | 14830 | Carpenter's Gloves |
| 99 | 14831 | Smithy's Mitts |
| 100 | 13945 | Shaded Specs. |
| 101 | 13946 | Magnifying Specs. |
| 102 | 14832 | Tanner's Gloves |
| 103 | 13947 | Protective Specs. |
| 104 | 17058 | Caduceus |
| 105 | 13948 | Chef's Hat |
| 106 | 14400 | Fisherman's Apron |
| 107 | 14392 | Carpenter's Apron |
| 108 | 14393 | Blacksmith's Apn. |
| 109 | 14394 | Goldsmith's Apron |
| 110 | 14395 | Weaver's Apron |
| 111 | 14396 | Tanner's Apron |
| 112 | 14397 | Boneworker's Apn. |
| 113 | 14398 | Alchemist's Apron |
| 114 | 14399 | Culinarian's Apron |
| 115 | 11337 | Fisherman's Smock |
| 116 | 11329 | Carpenter's Smock |
| 117 | 11330 | Blksmith. Smock |
| 118 | 11331 | Goldsmith's Smock |
| 119 | 11332 | Weaver's Smock |
| 120 | 11333 | Tanner's Smock |
| 121 | 11334 | Bonewrk. Smock |
| 122 | 11335 | Alchemist's Smock |
| 123 | 11336 | Culinarian's Smock |
| 124 | 15819 | Carpenter's Ring |
| 125 | 15820 | Smith's Ring |
| 126 | 15821 | Goldsmith's Ring |
| 127 | 15822 | Tailor's Ring |
| 128 | 15823 | Tanner's Ring |
| 129 | 15824 | Bonecrafter's Ring |
| 130 | 15825 | Alchemist's Ring |
| 131 | 15826 | Chef's Ring |
| 132 | 3670 | Net and Lure |
| 133 | 3672 | Carpenter's Kit |
| 134 | 3661 | Stone Hearth |
| 135 | 3595 | Gemscope |
| 136 | 3665 | Spinning Wheel |
| 137 | 3668 | Hide Stretcher |
| 138 | 3663 | Bonecraft Tools |
| 139 | 3674 | Alembic |
| 140 | 3667 | Brass Crock |
| 141 | 191 | Fishing Hole Map |
| 142 | 28 | Drawing Desk |
| 143 | 153 | Mastersmith Anvil |
| 144 | 151 | Fool's Gold |
| 145 | 198 | Gilt Tapestry |
| 146 | 202 | Golden Fleece |
| 147 | 142 | Drogaroga's Fang |
| 148 | 134 | Emeralda |
| 149 | 137 | Cordon Bleu Set |
| 150 | 340 | Fisherman's Sign |
| 151 | 341 | Carpenter's Sign |
| 152 | 334 | Blacksmith's Sign |
| 153 | 335 | Goldsmith's Sign |
| 154 | 337 | Weaver's Sign |
| 155 | 339 | Tanner's Sign |
| 156 | 336 | Boneworker's Sign |
| 157 | 342 | Alchemist's Sign |
| 158 | 338 | Culinarian's Sign |
| 159 | 3631 | Fishermn. Stall |
| 160 | 3632 | Carpntr. Stall |
| 161 | 3625 | Blksmth. Stall |
| 162 | 3626 | Gldsmth. Stall |
| 163 | 3628 | Weavers' Stall |
| 164 | 3630 | Tanners' Stall |
| 165 | 3627 | Bonewrk. Stall |
| 166 | 3633 | Alchmsts. Stall |
| 167 | 3629 | Culinary Stall |
| 168 | 25632 | Carbie Cap |
| 169 | 25633 | Carbie Cap +1 |
| 170 | 25604 | Buffalo Cap |
| 171 | 25713 | Track Shirt |
| 172 | 27325 | Track Pants |
| 173 | 25714 | Track Shirt +1 |
| 174 | 27326 | Track Pants +1 |
| 175 | 3651 | Harvest Pastry |
| 176 | 25711 | Botulus Suit |
| 177 | 25712 | Botulus Suit +1 |
| 178 | 10925 | Fisher's Torque |
| 179 | 10948 | Carver's Torque |
| 180 | 10949 | Smithy's Torque |
| 181 | 10950 | Goldsm. Torque |
| 182 | 10951 | Weaver's Torque |
| 183 | 10952 | Tanner's Torque |
| 184 | 10953 | Bone. Torque |
| 185 | 10954 | Alchemst. Torque |
| 186 | 10955 | Culin. Torque |
| 187 | 25657 | Wyrmking Masque |
| 188 | 25756 | Wyrmking Suit |
| 189 | 25658 | Wyrm. Masque +1 |
| 190 | 25757 | Wyrmking Suit +1 |
| 191 | 25909 | Morbol Subligar |

## Slip 20

Storage Slip 20, item ID 29331, 110 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 26740 | Boii Mask |
| 1 | 26898 | Boii Lorica |
| 2 | 27052 | Boii Mufflers |
| 3 | 27237 | Boii Cuisses |
| 4 | 27411 | Boii Calligae |
| 5 | 26742 | Bhikku Crown |
| 6 | 26900 | Bhikku Cyclas |
| 7 | 27054 | Bhikku Gloves |
| 8 | 27239 | Bhikku Hose |
| 9 | 27413 | Bhikku Gaiters |
| 10 | 26744 | Ebers Cap |
| 11 | 26902 | Ebers Bliaut |
| 12 | 27056 | Ebers Mitts |
| 13 | 27241 | Ebers Pantaloons |
| 14 | 27415 | Ebers Duckbills |
| 15 | 26746 | Wicce Petasos |
| 16 | 26904 | Wicce Coat |
| 17 | 27058 | Wicce Gloves |
| 18 | 27243 | Wicce Chausses |
| 19 | 27417 | Wicce Sabots |
| 20 | 26748 | Lethargy Chappel |
| 21 | 26906 | Lethargy Sayon |
| 22 | 27060 | Leth. Gantherots |
| 23 | 27245 | Leth. Fuseau |
| 24 | 27419 | Leth. Houseaux |
| 25 | 26750 | Skulker's Bonnet |
| 26 | 26908 | Skulker's Vest |
| 27 | 27062 | Skulker's Armlets |
| 28 | 27247 | Skulker's Culottes |
| 29 | 27421 | Skulk. Poulaines |
| 30 | 26752 | Chevalier's Armet |
| 31 | 26910 | Chev. Cuirass |
| 32 | 27064 | Chev. Gauntlets |
| 33 | 27249 | Chevalier's Cuisses |
| 34 | 27423 | Chev. Sabatons |
| 35 | 26754 | Heathen's Burgeonet |
| 36 | 26912 | Heathen's Cuirass |
| 37 | 27066 | Heath. Gauntlets |
| 38 | 27251 | Heath. Flanchard |
| 39 | 27425 | Heath. Sollerets |
| 40 | 26756 | Nukumi Cabasset |
| 41 | 26914 | Nukumi Gausape |
| 42 | 27068 | Nukumi Manoplas |
| 43 | 27253 | Nukumi Quijotes |
| 44 | 27427 | Nukumi Ocreae |
| 45 | 26758 | Fili Calot |
| 46 | 26916 | Fili Hongreline |
| 47 | 27070 | Fili Manchettes |
| 48 | 27255 | Fili Rhingrave |
| 49 | 27429 | Fili Cothurnes |
| 50 | 26760 | Amini Gapette |
| 51 | 26918 | Amini Caban |
| 52 | 27072 | Amini Glovelettes |
| 53 | 27257 | Amini Bragues |
| 54 | 27431 | Amini Bottillons |
| 55 | 26762 | Kasuga Kabuto |
| 56 | 26920 | Kasuga Domaru |
| 57 | 27074 | Kasuga Kote |
| 58 | 27259 | Kasuga Haidate |
| 59 | 27433 | Kasuga Sune-Ate |
| 60 | 26764 | Hattori Zukin |
| 61 | 26922 | Hattori Ningi |
| 62 | 27076 | Hattori Tekko |
| 63 | 27261 | Hattori Hakama |
| 64 | 27435 | Hattori Kyahan |
| 65 | 26766 | Peltast's Mezail |
| 66 | 26924 | Peltast's Plackart |
| 67 | 27078 | Pel. Vambraces |
| 68 | 27263 | Peltast's Cuissots |
| 69 | 27437 | Pelt. Schynbalds |
| 70 | 26768 | Beckoner's Horn |
| 71 | 26926 | Beckoner's Doublet |
| 72 | 27080 | Beckoner's Bracers |
| 73 | 27265 | Beckoner's Spats |
| 74 | 27439 | Beck. Pigaches |
| 75 | 26770 | Hashishin Kavuk |
| 76 | 26928 | Hashishin Mintan |
| 77 | 27082 | Hashi. Bazubands |
| 78 | 27267 | Hashishin Tayt |
| 79 | 27441 | Hashishin Basmak |
| 80 | 26772 | Chass. Tricorne |
| 81 | 26930 | Chasseur's Frac |
| 82 | 27084 | Chasseur's Gants |
| 83 | 27269 | Chas. Culottes |
| 84 | 27443 | Chasseur's Bottes |
| 85 | 26774 | Karagoz Cappello |
| 86 | 26932 | Karagoz Farsetto |
| 87 | 27086 | Karagoz Guanti |
| 88 | 27271 | Karagoz Pantaloni |
| 89 | 27445 | Karagoz Scarpe |
| 90 | 26776 | Maculele Tiara |
| 91 | 26934 | Maculele Casaque |
| 92 | 27088 | Maculele Bangles |
| 93 | 27273 | Maculele Tights |
| 94 | 27447 | Macu. Toe Shoes |
| 95 | 26778 | Arbatel Bonnet |
| 96 | 26936 | Arbatel Gown |
| 97 | 27090 | Arbatel Bracers |
| 98 | 27275 | Arbatel Pants |
| 99 | 27449 | Arbatel Loafers |
| 100 | 26780 | Azimuth Hood |
| 101 | 26938 | Azimuth Coat |
| 102 | 27092 | Azimuth Gloves |
| 103 | 27277 | Azimuth Tights |
| 104 | 27451 | Azimuth Gaiters |
| 105 | 26782 | Erilaz Galea |
| 106 | 26940 | Erilaz Surcoat |
| 107 | 27094 | Erilaz Gauntlets |
| 108 | 27279 | Erilaz Leg Guards |
| 109 | 27453 | Erilaz Greaves |

## Slip 21

Storage Slip 21, item ID 29332, 110 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 26741 | Boii Mask +1 |
| 1 | 26899 | Boii Lorica +1 |
| 2 | 27053 | Boii Mufflers +1 |
| 3 | 27238 | Boii Cuisses +1 |
| 4 | 27412 | Boii Calligae +1 |
| 5 | 26743 | Bhikku Crown +1 |
| 6 | 26901 | Bhikku Cyclas +1 |
| 7 | 27055 | Bhikku Gloves +1 |
| 8 | 27240 | Bhikku Hose +1 |
| 9 | 27414 | Bhikku Gaiters +1 |
| 10 | 26745 | Ebers Cap +1 |
| 11 | 26903 | Ebers Bliaut +1 |
| 12 | 27057 | Ebers Mitts +1 |
| 13 | 27242 | Ebers Pant. +1 |
| 14 | 27416 | Ebers Duckbills +1 |
| 15 | 26747 | Wicce Petasos +1 |
| 16 | 26905 | Wicce Coat +1 |
| 17 | 27059 | Wicce Gloves +1 |
| 18 | 27244 | Wicce Chausses +1 |
| 19 | 27418 | Wicce Sabots +1 |
| 20 | 26749 | Leth. Chappel +1 |
| 21 | 26907 | Lethargy Sayon +1 |
| 22 | 27061 | Leth. Gantherots +1 |
| 23 | 27246 | Leth. Fuseau +1 |
| 24 | 27420 | Leth. Houseaux +1 |
| 25 | 26751 | Skulker's Bonnet +1 |
| 26 | 26909 | Skulker's Vest +1 |
| 27 | 27063 | Skulk. Armlets +1 |
| 28 | 27248 | Skulk. Culottes +1 |
| 29 | 27422 | Skulk. Poulaines +1 |
| 30 | 26753 | Chev. Armet +1 |
| 31 | 26911 | Chev. Cuirass +1 |
| 32 | 27065 | Chev. Gauntlets +1 |
| 33 | 27250 | Chev. Cuisses +1 |
| 34 | 27424 | Chev. Sabatons +1 |
| 35 | 26755 | Heath. Burgeonet +1 |
| 36 | 26913 | Heath. Cuirass +1 |
| 37 | 27067 | Heath. Gauntlets +1 |
| 38 | 27252 | Heath. Flanchard +1 |
| 39 | 27426 | Heath. Sollerets +1 |
| 40 | 26757 | Nuk. Cabasset +1 |
| 41 | 26915 | Nukumi Gausape +1 |
| 42 | 27069 | Nukumi Manoplas +1 |
| 43 | 27254 | Nukumi Quijotes +1 |
| 44 | 27428 | Nukumi Ocreae +1 |
| 45 | 26759 | Fili Calot +1 |
| 46 | 26917 | Fili Hongreline +1 |
| 47 | 27071 | Fili Manchettes +1 |
| 48 | 27256 | Fili Rhingrave +1 |
| 49 | 27430 | Fili Cothurnes +1 |
| 50 | 26761 | Amini Gapette +1 |
| 51 | 26919 | Amini Caban +1 |
| 52 | 27073 | Amini Glove. +1 |
| 53 | 27258 | Amini Bragues +1 |
| 54 | 27432 | Amini Bottillons +1 |
| 55 | 26763 | Kasuga Kabuto +1 |
| 56 | 26921 | Kasuga Domaru +1 |
| 57 | 27075 | Kasuga Kote +1 |
| 58 | 27260 | Kasuga Haidate +1 |
| 59 | 27434 | Kas. Sune-Ate +1 |
| 60 | 26765 | Hattori Zukin +1 |
| 61 | 26923 | Hattori Ningi +1 |
| 62 | 27077 | Hattori Tekko +1 |
| 63 | 27262 | Hattori Hakama +1 |
| 64 | 27436 | Hattori Kyahan +1 |
| 65 | 26767 | Peltast's Mezail +1 |
| 66 | 26925 | Pelt. Plackart +1 |
| 67 | 27079 | Pel. Vambraces +1 |
| 68 | 27264 | Pelt. Cuissots +1 |
| 69 | 27438 | Pelt. Schyn. +1 |
| 70 | 26769 | Beckoner's Horn +1 |
| 71 | 26927 | Beck. Doublet +1 |
| 72 | 27081 | Beck. Bracers +1 |
| 73 | 27266 | Beck. Spats +1 |
| 74 | 27440 | Beck. Pigaches +1 |
| 75 | 26771 | Hashishin Kavuk +1 |
| 76 | 26929 | Hashishin Mintan +1 |
| 77 | 27083 | Hashi. Bazu. +1 |
| 78 | 27268 | Hashishin Tayt +1 |
| 79 | 27442 | Hashi. Basmak +1 |
| 80 | 26773 | Chass. Tricorne +1 |
| 81 | 26931 | Chasseur's Frac +1 |
| 82 | 27085 | Chasseur's Gants +1 |
| 83 | 27270 | Chas. Culottes +1 |
| 84 | 27444 | Chass. Bottes +1 |
| 85 | 26775 | Kara. Cappello +1 |
| 86 | 26933 | Kara. Farsetto +1 |
| 87 | 27087 | Karagoz Guanti +1 |
| 88 | 27272 | Kara. Pantaloni +1 |
| 89 | 27446 | Karagoz Scarpe +1 |
| 90 | 26777 | Maculele Tiara +1 |
| 91 | 26935 | Macu. Casaque +1 |
| 92 | 27089 | Macu. Bangles +1 |
| 93 | 27274 | Maculele Tights +1 |
| 94 | 27448 | Macu. Toe Shoes +1 |
| 95 | 26779 | Arbatel Bonnet +1 |
| 96 | 26937 | Arbatel Gown +1 |
| 97 | 27091 | Arbatel Bracers +1 |
| 98 | 27276 | Arbatel Pants +1 |
| 99 | 27450 | Arbatel Loafers +1 |
| 100 | 26781 | Azimuth Hood +1 |
| 101 | 26939 | Azimuth Coat +1 |
| 102 | 27093 | Azimuth Gloves +1 |
| 103 | 27278 | Azimuth Tights +1 |
| 104 | 27452 | Azimuth Gaiters +1 |
| 105 | 26783 | Erilaz Galea +1 |
| 106 | 26941 | Erilaz Surcoat +1 |
| 107 | 27095 | Erilaz Gauntlets +1 |
| 108 | 27280 | Eri. Leg Guards +1 |
| 109 | 27454 | Erilaz Greaves +1 |

## Slip 22

Storage Slip 22, item ID 29333, 192 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 25639 | Korrigan Masque |
| 1 | 25715 | Korrigan Suit |
| 2 | 25638 | Pachy. Masque |
| 3 | 3707 | Murrey Grisaille |
| 4 | 3708 | Moss Gr. Grisaille |
| 5 | 21074 | Kupo Rod |
| 6 | 26406 | Kupo Shield |
| 7 | 25645 | Kupo Masque |
| 8 | 25726 | Kupo Suit |
| 9 | 25648 | Curm. Helmet |
| 10 | 25649 | Gazer's Helmet |
| 11 | 25650 | Retching Helmet |
| 12 | 25758 | Rhapsody Shirt |
| 13 | 25759 | Rhapsody Shirt +1 |
| 14 | 25672 | Snoll Masque |
| 15 | 25673 | Snoll Masque +1 |
| 16 | 282 | Yovra Replica |
| 17 | 279 | S. Lord Statue II |
| 18 | 280 | S. Lord Statue III |
| 19 | 268 | N. Moogle Statue |
| 20 | 25670 | Rarab Cap |
| 21 | 25671 | Rarab Cap +1 |
| 22 | 26520 | Akitu Shirt |
| 23 | 25652 | Crab Cap |
| 24 | 25669 | Crab Cap +1 |
| 25 | 22017 | Seika Uchiwa |
| 26 | 22018 | Seika Uchiwa +1 |
| 27 | 25586 | Kakai Cap |
| 28 | 25587 | Kakai Cap +1 |
| 29 | 10384 | Cumulus Masque |
| 30 | 10385 | Cumulus Masque +1 |
| 31 | 22019 | Jingly Rod |
| 32 | 22020 | Jingly Rod +1 |
| 33 | 25722 | Jubilee Shirt |
| 34 | 25585 | Bl. Chocobo Cap |
| 35 | 25776 | Bl. Chocobo Suit |
| 36 | 25677 | Arthro's Cap |
| 37 | 25678 | Arthro's Cap +1 |
| 38 | 25675 | Wh. Rarab Cap |
| 39 | 25679 | Wh. Rarab Cap +1 |
| 40 | 20668 | Firetongue |
| 41 | 20669 | Firetongue +1 |
| 42 | 22069 | Hapy Staff |
| 43 | 25755 | Crustacean Shirt |
| 44 | 3722 | Lion Statue |
| 45 | 21608 | Onion Sword II |
| 46 | 3713 | Pot of Wards |
| 47 | 3714 | White Clematis |
| 48 | 3715 | Pink Clematis |
| 49 | 3717 | Birch Tree |
| 50 | 3727 | Mumor Statue |
| 51 | 3728 | Ullegore Statue |
| 52 | 20577 | Chicken Knife II |
| 53 | 3726 | Aphmau Statue |
| 54 | 20666 | Blizzard Brand |
| 55 | 20667 | Blizzard Brand +1 |
| 56 | 21741 | Demonic Axe |
| 57 | 21609 | Save the Queen II |
| 58 | 3723 | Lilisette Statue |
| 59 | 26410 | Diamond Buckler |
| 60 | 26411 | Diamond Buckler +1 |
| 61 | 25850 | Pink Subligar |
| 62 | 21509 | Premium Mogti |
| 63 | 3725 | Cornelia Statue |
| 64 | 3720 | Arciela Statue |
| 65 | 21658 | Brave Blade II |
| 66 | 26524 | Gil Nabber Shirt |
| 67 | 20665 | Kam'lanaut's Sword |
| 68 | 26412 | Kam'lanaut's Shield |
| 69 | 21965 | Zanmato |
| 70 | 21966 | Zanmato +1 |
| 71 | 21967 | Melon Slicer |
| 72 | 25774 | Fancy Gilet |
| 73 | 25838 | Fancy Trunks |
| 74 | 25775 | Fancy Top |
| 75 | 25839 | Fancy Shorts |
| 76 | 3724 | Uka Statue |
| 77 | 3721 | Iroha Statue |
| 78 | 21682 | Lament |
| 79 | 22072 | Lamia Staff |
| 80 | 21820 | Lost Sickle |
| 81 | 21821 | Lost Sickle +1 |
| 82 | 23731 | Ryl. Chocobo Beret |
| 83 | 26517 | Shadow Lord Shirt |
| 84 | 23730 | Karakul Cap |
| 85 | 20573 | Aern Dagger |
| 86 | 20674 | Aern Sword |
| 87 | 21742 | Aern Axe |
| 88 | 21860 | Aern Spear |
| 89 | 22065 | Aern Staff |
| 90 | 22039 | Floral Hagoita |
| 91 | 22124 | Artemis's Bow |
| 92 | 22132 | Artemis's Bow +1 |
| 93 | 3719 | Prishe Statue II |
| 94 | 3738 | Eastern Umbrella |
| 95 | 26518 | Jody Shirt |
| 96 | 27623 | Jody Shield |
| 97 | 21867 | Sha Wujing's Lance |
| 98 | 21868 | Sha Wujing's La. +1 |
| 99 | 22283 | Marvelous Cheer |
| 100 | 26516 | Citrullus Shirt |
| 101 | 20933 | Hotengeki |
| 102 | 20578 | Wind Knife |
| 103 | 20568 | Wind Knife +1 |
| 104 | 3739 | Autumn Tree |
| 105 | 20569 | Esikuva |
| 106 | 20570 | Norgish Dagger |
| 107 | 22288 | Mandragora Pouch |
| 108 | 26352 | Moogle Sacoche |
| 109 | 23737 | Byakko Masque |
| 110 | 22282 | Grudge |
| 111 | 3740 | Model Synergy Furn. |
| 112 | 3741 | Model Syn. Furn. II |
| 113 | 26545 | Mithkabob Shirt |
| 114 | 21977 | Mutsunokami |
| 115 | 21978 | Mutsunokami +1 |
| 116 | 3742 | Merc. Painting |
| 117 | 26519 | Mandragora Shirt |
| 118 | 26514 | Poroggo Fleece |
| 119 | 26515 | Poroggo Fleece +1 |
| 120 | 3743 | Moogle Bed |
| 121 | 21636 | Nihility |
| 122 | 23753 | Sandogasa |
| 123 | 23754 | Sandogasa +1 |
| 124 | 54 | Chocobo Commode |
| 125 | 25910 | Cait Sith Subligar |
| 126 | 20571 | Infiltrator |
| 127 | 23790 | Adenium Masque |
| 128 | 23791 | Adenium Suit |
| 129 | 26489 | Troth |
| 130 | 22153 | Silver Gun |
| 131 | 22154 | Silver Gun +1 |
| 132 | 20574 | Aern Dagger II |
| 133 | 20675 | Aern Sword II |
| 134 | 21743 | Aern Axe II |
| 135 | 21861 | Aern Spear II |
| 136 | 22066 | Aern Staff II |
| 137 | 3748 | Leafkin Bed |
| 138 | 21638 | Extinction |
| 139 | 23800 | Cancrine Apron |
| 140 | 23801 | Cancrine Apron +1 |
| 141 | 3749 | Chemistry Set |
| 142 | 3750 | Qiqirn Sack |
| 143 | 22045 | Feline Hagoita |
| 144 | 22046 | Feline Hagoita +1 |
| 145 | 3751 | Besigiled Table |
| 146 | 26490 | Ark Shield |
| 147 | 26546 | Moogle Shirt |
| 148 | 22047 | Korrigan Mallet |
| 149 | 22048 | Adenium Mallet |
| 150 | 22049 | Citrullus Mallet |
| 151 | 23803 | Poroggo Cassock |
| 152 | 23804 | Poroggo Cass. +1 |
| 153 | 22051 | Lycopodium Mallet |
| 154 | 22052 | Summer Uchiwa |
| 155 | 3752 | Colibri Bed |
| 156 | 23805 | Morbol Apron |
| 157 | 25911 | Denim Pants |
| 158 | 25912 | Denim Pants +1 |
| 159 | 3753 | Blueblade Fell |
| 160 | 23806 | Vaquero Hat |
| 161 | 3754 | Kagami Mochi |
| 162 | 23810 | Knit Cap |
| 163 | 23811 | Knit Cap +1 |
| 164 | 3755 | Prismatic Chest |
| 165 | 26496 | Ageist |
| 166 | 26497 | Regis |
| 167 | 21786 | Poison Axe |
| 168 | 21787 | Poison Axe +1 |
| 169 | 21996 | Magician's Rod |
| 170 | 21997 | Magician's Rod +1 |
| 171 | 23802 | Aucuba Crown |
| 172 | 25777 | Iratsugo Happi |
| 173 | 25778 | Iratsume Happi |
| 174 | 21933 | Yagyu Shortblade |
| 175 | 21934 | Yagyu Short. +1 |
| 176 | 21993 | Erudite's Staff |
| 177 | 21994 | Erudite's Staff +1 |
| 178 | 23866 | Yule Talisman |
| 179 | 20670 | Macana |
| 180 | 21537 | Lizard Fangs |
| 181 | 21538 | Lizard Fangs +1 |
| 182 | 21572 | Esoteric Athame |
| 183 | 23870 | Eyre Cap |
| 184 | 21760 | Dispatcher's Axe |
| 185 | 23871 | Hebenus Gilet |
| 186 | 23872 | Hebenus Boxers |
| 187 | 23873 | Hebenus Top |
| 188 | 23874 | Hebenus Shorts |
| 189 | 20691 | Kyukoto |
| 190 | 23893 | Dhalmel Trousers |
| 191 | 26522 | Tajawwul |

## Slip 23

Storage Slip 23, item ID 29334, 177 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 25659 | Sulevia's Mask |
| 1 | 25745 | Sulevia's Plate. |
| 2 | 25800 | Sulevia's Gauntlets |
| 3 | 25858 | Sulevia's Cuisses |
| 4 | 25925 | Sulevia's Leggings |
| 5 | 25660 | Sulevia's Mask +1 |
| 6 | 25746 | Sulevia's Plate. +1 |
| 7 | 25801 | Sulev. Gauntlets +1 |
| 8 | 25859 | Sulevi. Cuisses +1 |
| 9 | 25926 | Sulev. Leggings +1 |
| 10 | 25663 | Hizamaru Somen |
| 11 | 25749 | Hizamaru Haramaki |
| 12 | 25804 | Hizamaru Kote |
| 13 | 25862 | Hiza. Hizayoroi |
| 14 | 25929 | Hiza. Sune-Ate |
| 15 | 25664 | Hizamaru Somen +1 |
| 16 | 25750 | Hiza. Haramaki +1 |
| 17 | 25805 | Hizamaru Kote +1 |
| 18 | 25863 | Hiza. Hizayoroi +1 |
| 19 | 25930 | Hiza. Sune-Ate +1 |
| 20 | 25665 | Inyanga Tiara |
| 21 | 25751 | Inyanga Jubbah |
| 22 | 25806 | Inyanga Dastanas |
| 23 | 25865 | Inyanga Shalwar |
| 24 | 25931 | Inyanga Crackows |
| 25 | 25666 | Inyanga Tiara +1 |
| 26 | 25752 | Inyanga Jubbah +1 |
| 27 | 25807 | Inyan. Dastanas +1 |
| 28 | 25866 | Inyanga Shalwar +1 |
| 29 | 25932 | Inyan. Crackows +1 |
| 30 | 25661 | Meghanada Visor |
| 31 | 25747 | Meghanada Cuirie |
| 32 | 25802 | Meghanada Gloves |
| 33 | 25860 | Meg. Chausses |
| 34 | 25927 | Meg. Jambeaux |
| 35 | 25662 | Meghanada Visor +1 |
| 36 | 25748 | Meg. Cuirie +1 |
| 37 | 25803 | Meg. Gloves +1 |
| 38 | 25861 | Meg. Chausses +1 |
| 39 | 25928 | Meg. Jam. +1 |
| 40 | 25667 | Jhakri Coronal |
| 41 | 25753 | Jhakri Robe |
| 42 | 25808 | Jhakri Cuffs |
| 43 | 25867 | Jhakri Slops |
| 44 | 25933 | Jhakri Pigaches |
| 45 | 25668 | Jhakri Coronal +1 |
| 46 | 25754 | Jhakri Robe +1 |
| 47 | 25809 | Jhakri Cuffs +1 |
| 48 | 25868 | Jhakri Slops +1 |
| 49 | 25934 | Jhakri Pigaches +1 |
| 50 | 25579 | Flamma Zucchetto |
| 51 | 25779 | Flamma Korazin |
| 52 | 25818 | Flamma Manopolas |
| 53 | 25873 | Flamma Dirs |
| 54 | 25940 | Flamma Gambieras |
| 55 | 25580 | Flam. Zucchetto +1 |
| 56 | 25780 | Flamma Korazin +1 |
| 57 | 25819 | Flam. Manopolas +1 |
| 58 | 25874 | Flamma Dirs +1 |
| 59 | 25941 | Flam. Gambieras +1 |
| 60 | 25590 | Tali'ah Turban |
| 61 | 25764 | Tali'ah Manteel |
| 62 | 25812 | Tali'ah Gages |
| 63 | 25871 | Tali'ah Seraweels |
| 64 | 25937 | Tali'ah Crackows |
| 65 | 25591 | Tali'ah Turban +1 |
| 66 | 25765 | Tali'ah Manteel +1 |
| 67 | 25813 | Tali'ah Gages +1 |
| 68 | 25872 | Tali'ah Sera. +1 |
| 69 | 25938 | Tali'ah Crackows +1 |
| 70 | 25581 | Mummu Bonnet |
| 71 | 25781 | Mummu Jacket |
| 72 | 25820 | Mummu Wrists |
| 73 | 25875 | Mummu Kecks |
| 74 | 25942 | Mummu Gamashes |
| 75 | 25582 | Mummu Bonnet +1 |
| 76 | 25782 | Mummu Jacket +1 |
| 77 | 25821 | Mummu Wrists +1 |
| 78 | 25876 | Mummu Kecks +1 |
| 79 | 25943 | Mummu Gamash. +1 |
| 80 | 25588 | Aya. Zucchetto |
| 81 | 25762 | Ayanmo Corazza |
| 82 | 25810 | Aya. Manopolas |
| 83 | 25869 | Ayanmo Cosciales |
| 84 | 25935 | Aya. Gambieras |
| 85 | 25589 | Aya. Zucchetto +1 |
| 86 | 25763 | Ayanmo Corazza +1 |
| 87 | 25811 | Aya. Manopolas +1 |
| 88 | 25870 | Aya. Cosciales +1 |
| 89 | 25936 | Aya. Gambieras +1 |
| 90 | 25583 | Mallquis Chapeau |
| 91 | 25783 | Mallquis Saio |
| 92 | 25822 | Mallquis Cuffs |
| 93 | 25877 | Mallquis Trews |
| 94 | 25944 | Mallquis Clogs |
| 95 | 25584 | Mallquis Chapeau +1 |
| 96 | 25784 | Mallquis Saio +1 |
| 97 | 25823 | Mallquis Cuffs +1 |
| 98 | 25878 | Mallquis Trews +1 |
| 99 | 25945 | Mallquis Clogs +1 |
| 100 | 25574 | Sulevia's Mask +2 |
| 101 | 25790 | Sulevia's Plate. +2 |
| 102 | 25828 | Sulev. Gauntlets +2 |
| 103 | 25879 | Sulev. Cuisses +2 |
| 104 | 25946 | Sulev. Leggings +2 |
| 105 | 25575 | Meghanada Visor +2 |
| 106 | 25791 | Meg. Cuirie +2 |
| 107 | 25829 | Meg. Gloves +2 |
| 108 | 25880 | Meg. Chausses +2 |
| 109 | 25947 | Meg. Jam. +2 |
| 110 | 25576 | Hiza. Somen +2 |
| 111 | 25792 | Hiza. Haramaki +2 |
| 112 | 25830 | Hizamaru Kote +2 |
| 113 | 25881 | Hiza. Hizayoroi +2 |
| 114 | 25948 | Hiza. Sune-Ate +2 |
| 115 | 25577 | Inyanga Tiara +2 |
| 116 | 25793 | Inyanga Jubbah +2 |
| 117 | 25831 | Inyan. Dastanas +2 |
| 118 | 25882 | Inyanga Shalwar +2 |
| 119 | 25949 | Inyan. Crackows +2 |
| 120 | 25578 | Jhakri Coronal +2 |
| 121 | 25794 | Jhakri Robe +2 |
| 122 | 25832 | Jhakri Cuffs +2 |
| 123 | 25883 | Jhakri Slops +2 |
| 124 | 25950 | Jhakri Pigaches +2 |
| 125 | 26204 | Sulevia's Ring |
| 126 | 26205 | Meghanada Ring |
| 127 | 26206 | Hizamaru Ring |
| 128 | 26207 | Inyanga Ring |
| 129 | 26208 | Jhakri Ring |
| 130 | 25569 | Flam. Zucchetto +2 |
| 131 | 25797 | Flamma Korazin +2 |
| 132 | 25835 | Flam. Manopolas +2 |
| 133 | 25886 | Flamma Dirs +2 |
| 134 | 25953 | Flam. Gambieras +2 |
| 135 | 25573 | Tali'ah Turban +2 |
| 136 | 25796 | Tali'ah Manteel +2 |
| 137 | 25834 | Tali'ah Gages +2 |
| 138 | 25885 | Tali'ah Sera. +2 |
| 139 | 25952 | Tali'ah Crackows +2 |
| 140 | 25570 | Mummu Bonnet +2 |
| 141 | 25798 | Mummu Jacket +2 |
| 142 | 25836 | Mummu Wrists +2 |
| 143 | 25887 | Mummu Kecks +2 |
| 144 | 25954 | Mummu Gamash. +2 |
| 145 | 25572 | Aya. Zucchetto +2 |
| 146 | 25795 | Ayanmo Corazza +2 |
| 147 | 25833 | Aya. Manopolas +2 |
| 148 | 25884 | Aya. Cosciales +2 |
| 149 | 25951 | Aya. Gambieras +2 |
| 150 | 25571 | Mall. Chapeau +2 |
| 151 | 25799 | Mallquis Saio +2 |
| 152 | 25837 | Mallquis Cuffs +2 |
| 153 | 25888 | Mallquis Trews +2 |
| 154 | 25955 | Mallquis Clogs +2 |
| 155 | 26211 | Flamma Ring |
| 156 | 26210 | Tali'ah Ring |
| 157 | 26212 | Mummu Ring |
| 158 | 26209 | Ayanmo Ring |
| 159 | 26213 | Mallquis Ring |
| 160 | 21863 | Tzee Xicu's Blade |
| 161 | 22004 | Soulflayer's Wand |
| 162 | 21744 | Gramk's Axe |
| 163 | 21272 | Troll Gun |
| 164 | 20576 | Qutrub Knife |
| 165 | 21761 | Za'Dha Chopper |
| 166 | 26409 | Dullahan Shield |
| 167 | 22070 | Ranine Staff |
| 168 | 21681 | Ophidian Sword |
| 169 | 22005 | Burrower's Wand |
| 170 | 21745 | Dullahan Axe |
| 171 | 22068 | Savage. Pole |
| 172 | 21759 | Autarch's Axe |
| 173 | 21770 | Helgoland |
| 174 | 22067 | Levin |
| 175 | 21680 | Goujian |
| 176 | 22071 | Profane Staff |

## Slip 24

Storage Slip 24, item ID 29335, 115 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 23040 | Pummeler's Mask +2 |
| 1 | 23107 | Pumm. Lorica +2 |
| 2 | 23174 | Pumm. Mufflers +2 |
| 3 | 23241 | Pumm. Cuisses +2 |
| 4 | 23308 | Pumm. Calligae +2 |
| 5 | 23041 | Anch. Crown +2 |
| 6 | 23108 | Anch. Cyclas +2 |
| 7 | 23175 | Anchor. Gloves +2 |
| 8 | 23242 | Anch. Hose +2 |
| 9 | 23309 | Anch. Gaiters +2 |
| 10 | 23042 | Theophany Cap +2 |
| 11 | 23109 | Theo. Bliaut +2 |
| 12 | 23176 | Theophany Mitts +2 |
| 13 | 23243 | Th. Pantaloons +2 |
| 14 | 23310 | Theo. Duckbills +2 |
| 15 | 23043 | Spae. Petasos +2 |
| 16 | 23110 | Spaekona's Coat +2 |
| 17 | 23177 | Spae. Gloves +2 |
| 18 | 23244 | Spae. Tonban +2 |
| 19 | 23311 | Spae. Sabots +2 |
| 20 | 23044 | Atro. Chapeau +2 |
| 21 | 23111 | Atrophy Tabard +2 |
| 22 | 23178 | Atrophy Gloves +2 |
| 23 | 23245 | Atrophy Tights +2 |
| 24 | 23312 | Atro. Boots +2 |
| 25 | 23045 | Pill. Bonnet +2 |
| 26 | 23112 | Pillager's Vest +2 |
| 27 | 23179 | Pill. Armlets +2 |
| 28 | 23246 | Pill. Culottes +2 |
| 29 | 23313 | Pill. Poulaines +2 |
| 30 | 23046 | Rev. Coronet +2 |
| 31 | 23113 | Rev. Surcoat +2 |
| 32 | 23180 | Rev. Gauntlets +2 |
| 33 | 23247 | Rev. Breeches +2 |
| 34 | 23314 | Rev. Leggings +2 |
| 35 | 23047 | Ig. Burgeonet +2 |
| 36 | 23114 | Ignominy Cuirass +2 |
| 37 | 23181 | Ig. Gauntlets +2 |
| 38 | 23248 | Ig. Flanchard +2 |
| 39 | 23315 | Ig. Sollerets +2 |
| 40 | 23048 | Totemic Helm +2 |
| 41 | 23115 | Tot. Jackcoat +2 |
| 42 | 23182 | Totemic Gloves +2 |
| 43 | 23249 | Tot. Trousers +2 |
| 44 | 23316 | Tot. Gaiters +2 |
| 45 | 23049 | Brioso Roundlet +2 |
| 46 | 23116 | Brioso Justau. +2 |
| 47 | 23183 | Brioso Cuffs +2 |
| 48 | 23250 | Brioso Cannions +2 |
| 49 | 23317 | Brioso Slippers +2 |
| 50 | 23050 | Orion Beret +2 |
| 51 | 23117 | Orion Jerkin +2 |
| 52 | 23184 | Orion Bracers +2 |
| 53 | 23251 | Orion Braccae +2 |
| 54 | 23318 | Orion Socks +2 |
| 55 | 23051 | Wakido Kabuto +2 |
| 56 | 23118 | Wakido Domaru +2 |
| 57 | 23185 | Wakido Kote +2 |
| 58 | 23252 | Wakido Haidate +2 |
| 59 | 23319 | Wakido Sune. +2 |
| 60 | 23052 | Hachiya Hatsu. +2 |
| 61 | 23119 | Hachiya Chain. +2 |
| 62 | 23186 | Hachiya Tekko +2 |
| 63 | 23253 | Hachiya Hakama +2 |
| 64 | 23320 | Hachiya Kyahan +2 |
| 65 | 23053 | Vishap Armet +2 |
| 66 | 23120 | Vishap Mail +2 |
| 67 | 23187 | Vis. Fng. Gaunt. +2 |
| 68 | 23254 | Vishap Brais +2 |
| 69 | 23321 | Vishap Greaves +2 |
| 70 | 23054 | Convoker's Horn +2 |
| 71 | 23121 | Con. Doublet +2 |
| 72 | 23188 | Convo. Bracers +2 |
| 73 | 23255 | Convo. Spats +2 |
| 74 | 23322 | Convo. Pigaches +2 |
| 75 | 23055 | Assim. Keffiyeh +2 |
| 76 | 23122 | Assim. Jubbah +2 |
| 77 | 23189 | Assim. Bazu. +2 |
| 78 | 23256 | Assim. Shalwar +2 |
| 79 | 23323 | Assim. Charuqs +2 |
| 80 | 23056 | Laksa. Tricorne +2 |
| 81 | 23123 | Laksa. Frac +2 |
| 82 | 23190 | Laksa. Gants +2 |
| 83 | 23257 | Laksa. Trews +2 |
| 84 | 23324 | Laksa. Bottes +2 |
| 85 | 23057 | Foire Taj +2 |
| 86 | 23124 | Foire Tobe +2 |
| 87 | 23191 | Foire Dastanas +2 |
| 88 | 23258 | Foire Churidars +2 |
| 89 | 23325 | Foire Babouches +2 |
| 90 | 23058 | Maxixi Tiara +2 |
| 91 | 23125 | Maxixi Casaque +2 |
| 92 | 23192 | Maxixi Bangles +2 |
| 93 | 23259 | Maxixi Tights +2 |
| 94 | 23326 | Maxixi Toe Shoes +2 |
| 95 | 23059 | Maxixi Tiara +2 |
| 96 | 23126 | Maxixi Casaque +2 |
| 97 | 23193 | Maxixi Bangles +2 |
| 98 | 23260 | Maxixi Tights +2 |
| 99 | 23327 | Maxixi Toe Shoes +2 |
| 100 | 23060 | Acad. Mortar. +2 |
| 101 | 23127 | Acad. Gown +2 |
| 102 | 23194 | Acad. Bracers +2 |
| 103 | 23261 | Acad. Pants +2 |
| 104 | 23328 | Acad. Loafers +2 |
| 105 | 23061 | Geo. Galero +2 |
| 106 | 23128 | Geomancy Tunic +2 |
| 107 | 23195 | Geo. Mitaines +2 |
| 108 | 23262 | Geomancy Pants +2 |
| 109 | 23329 | Geo. Sandals +2 |
| 110 | 23062 | Rune. Bandeau +2 |
| 111 | 23129 | Runeist Coat +2 |
| 112 | 23196 | Runeist Mitons +2 |
| 113 | 23263 | Rune. Trousers +2 |
| 114 | 23330 | Runeist Bottes +2 |

## Slip 25

Storage Slip 25, item ID 29336, 115 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 23375 | Pummeler's Mask +3 |
| 1 | 23442 | Pumm. Lorica +3 |
| 2 | 23509 | Pumm. Mufflers +3 |
| 3 | 23576 | Pumm. Cuisses +3 |
| 4 | 23643 | Pumm. Calligae +3 |
| 5 | 23376 | Anch. Crown +3 |
| 6 | 23443 | Anch. Cyclas +3 |
| 7 | 23510 | Anchor. Gloves +3 |
| 8 | 23577 | Anch. Hose +3 |
| 9 | 23644 | Anch. Gaiters +3 |
| 10 | 23377 | Theophany Cap +3 |
| 11 | 23444 | Theo. Bliaut +3 |
| 12 | 23511 | Theophany Mitts +3 |
| 13 | 23578 | Th. Pant. +3 |
| 14 | 23645 | Theo. Duckbills +3 |
| 15 | 23378 | Spae. Petasos +3 |
| 16 | 23445 | Spaekona's Coat +3 |
| 17 | 23512 | Spae. Gloves +3 |
| 18 | 23579 | Spae. Tonban +3 |
| 19 | 23646 | Spae. Sabots +3 |
| 20 | 23379 | Atrophy Chapeau +3 |
| 21 | 23446 | Atrophy Tabard +3 |
| 22 | 23513 | Atrophy Gloves +3 |
| 23 | 23580 | Atrophy Tights +3 |
| 24 | 23647 | Atro. Boots +3 |
| 25 | 23380 | Pill. Bonnet +3 |
| 26 | 23447 | Pillager's Vest +3 |
| 27 | 23514 | Pill. Armlets +3 |
| 28 | 23581 | Pill. Culottes +3 |
| 29 | 23648 | Pill. Poulaines +3 |
| 30 | 23381 | Rev. Coronet +3 |
| 31 | 23448 | Rev. Surcoat +3 |
| 32 | 23515 | Rev. Gauntlets +3 |
| 33 | 23582 | Rev. Breeches +3 |
| 34 | 23649 | Rev. Leggings +3 |
| 35 | 23382 | Ig. Burgeonet +3 |
| 36 | 23449 | Ignominy Cuirass +3 |
| 37 | 23516 | Ig. Gauntlets +3 |
| 38 | 23583 | Ig. Flanchard +3 |
| 39 | 23650 | Ig. Sollerets +3 |
| 40 | 23383 | Totemic Helm +3 |
| 41 | 23450 | Tot. Jackcoat +3 |
| 42 | 23517 | Totemic Gloves +3 |
| 43 | 23584 | Tot. Trousers +3 |
| 44 | 23651 | Tot. Gaiters +3 |
| 45 | 23384 | Brioso Roundlet +3 |
| 46 | 23451 | Brioso Justau. +3 |
| 47 | 23518 | Brioso Cuffs +3 |
| 48 | 23585 | Brioso Cannions +3 |
| 49 | 23652 | Brioso Slippers +3 |
| 50 | 23385 | Orion Beret +3 |
| 51 | 23452 | Orion Jerkin +3 |
| 52 | 23519 | Orion Bracers +3 |
| 53 | 23586 | Orion Braccae +3 |
| 54 | 23653 | Orion Socks +3 |
| 55 | 23386 | Wakido Kabuto +3 |
| 56 | 23453 | Wakido Domaru +3 |
| 57 | 23520 | Wakido Kote +3 |
| 58 | 23587 | Wakido Haidate +3 |
| 59 | 23654 | Wakido Sune. +3 |
| 60 | 23387 | Hachiya Hatsu. +3 |
| 61 | 23454 | Hachiya Chain. +3 |
| 62 | 23521 | Hachiya Tekko +3 |
| 63 | 23588 | Hachiya Hakama +3 |
| 64 | 23655 | Hachiya Kyahan +3 |
| 65 | 23388 | Vishap Armet +3 |
| 66 | 23455 | Vishap Mail +3 |
| 67 | 23522 | Vis. Fng. Gaunt. +3 |
| 68 | 23589 | Vishap Brais +3 |
| 69 | 23656 | Vishap Greaves +3 |
| 70 | 23389 | Convoker's Horn +3 |
| 71 | 23456 | Con. Doublet +3 |
| 72 | 23523 | Convo. Bracers +3 |
| 73 | 23590 | Convo. Spats +3 |
| 74 | 23657 | Convo. Pigaches +3 |
| 75 | 23390 | Assim. Keffiyeh +3 |
| 76 | 23457 | Assim. Jubbah +3 |
| 77 | 23524 | Assim. Bazu. +3 |
| 78 | 23591 | Assim. Shalwar +3 |
| 79 | 23658 | Assim. Charuqs +3 |
| 80 | 23391 | Laksa. Tricorne +3 |
| 81 | 23458 | Laksa. Frac +3 |
| 82 | 23525 | Laksa. Gants +3 |
| 83 | 23592 | Laksa. Trews +3 |
| 84 | 23659 | Laksa. Bottes +3 |
| 85 | 23392 | Foire Taj +3 |
| 86 | 23459 | Foire Tobe +3 |
| 87 | 23526 | Foire Dastanas +3 |
| 88 | 23593 | Foire Churidars +3 |
| 89 | 23660 | Foire Babouches +3 |
| 90 | 23393 | Maxixi Tiara +3 |
| 91 | 23460 | Maxixi Casaque +3 |
| 92 | 23527 | Maxixi Bangles +3 |
| 93 | 23594 | Maxixi Tights +3 |
| 94 | 23661 | Maxixi Toe Shoes +3 |
| 95 | 23394 | Maxixi Tiara +3 |
| 96 | 23461 | Maxixi Casaque +3 |
| 97 | 23528 | Maxixi Bangles +3 |
| 98 | 23595 | Maxixi Tights +3 |
| 99 | 23662 | Maxixi Toe Shoes +3 |
| 100 | 23395 | Acad. Mortar. +3 |
| 101 | 23462 | Acad. Gown +3 |
| 102 | 23529 | Acad. Bracers +3 |
| 103 | 23596 | Acad. Pants +3 |
| 104 | 23663 | Acad. Loafers +3 |
| 105 | 23396 | Geo. Galero +3 |
| 106 | 23463 | Geomancy Tunic +3 |
| 107 | 23530 | Geo. Mitaines +3 |
| 108 | 23597 | Geomancy Pants +3 |
| 109 | 23664 | Geo. Sandals +3 |
| 110 | 23397 | Rune. Bandeau +3 |
| 111 | 23464 | Runeist Coat +3 |
| 112 | 23531 | Runeist Mitons +3 |
| 113 | 23598 | Rune. Trousers +3 |
| 114 | 23665 | Runeist Bottes +3 |

## Slip 26

Storage Slip 26, item ID 29337, 110 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 23063 | Agoge Mask +2 |
| 1 | 23130 | Agoge Lorica +2 |
| 2 | 23197 | Agoge Mufflers +2 |
| 3 | 23264 | Agoge Cuisses +2 |
| 4 | 23331 | Agoge Calligae +2 |
| 5 | 23064 | Hes. Crown +2 |
| 6 | 23131 | Hes. Cyclas +2 |
| 7 | 23198 | Hes. Gloves +2 |
| 8 | 23265 | Hes. Hose +2 |
| 9 | 23332 | Hes. Gaiters +2 |
| 10 | 23065 | Piety Cap +2 |
| 11 | 23132 | Piety Bliaut +2 |
| 12 | 23199 | Piety Mitts +2 |
| 13 | 23266 | Piety Pantaln. +2 |
| 14 | 23333 | Piety Duckbills +2 |
| 15 | 23066 | Arch. Petasos +2 |
| 16 | 23133 | Arch. Coat +2 |
| 17 | 23200 | Arch. Gloves +2 |
| 18 | 23267 | Arch. Tonban +2 |
| 19 | 23334 | Arch. Sabots +2 |
| 20 | 23067 | Viti. Chapeau +2 |
| 21 | 23134 | Viti. Tabard +2 |
| 22 | 23201 | Viti. Gloves +2 |
| 23 | 23268 | Viti. Tights +2 |
| 24 | 23335 | Vitiation Boots +2 |
| 25 | 23068 | Plun. Bonnet +2 |
| 26 | 23135 | Plunderer's Vest +2 |
| 27 | 23202 | Plun. Armlets +2 |
| 28 | 23269 | Plun. Culottes +2 |
| 29 | 23336 | Plun. Poulaines +2 |
| 30 | 23069 | Cab. Coronet +2 |
| 31 | 23136 | Cab. Surcoat +2 |
| 32 | 23203 | Cab. Gauntlets +2 |
| 33 | 23270 | Cab. Breeches +2 |
| 34 | 23337 | Cab. Leggings +2 |
| 35 | 23070 | Fall. Burgeonet +2 |
| 36 | 23137 | Fall. Cuirass +2 |
| 37 | 23204 | Fall. Fin. Gaunt. +2 |
| 38 | 23271 | Fall. Flanchard +2 |
| 39 | 23338 | Fall. Sollerets +2 |
| 40 | 23071 | Ankusa Helm +2 |
| 41 | 23138 | An. Jackcoat +2 |
| 42 | 23205 | Ankusa Gloves +2 |
| 43 | 23272 | Ankusa Trousers +2 |
| 44 | 23339 | Ankusa Gaiters +2 |
| 45 | 23072 | Bihu Roundlet +2 |
| 46 | 23139 | Bihu Jstcorps. +2 |
| 47 | 23206 | Bihu Cuffs +2 |
| 48 | 23273 | Bihu Cannions +2 |
| 49 | 23340 | Bihu Slippers +2 |
| 50 | 23073 | Arcadian Beret +2 |
| 51 | 23140 | Arc. Jerkin +2 |
| 52 | 23207 | Arc. Bracers +2 |
| 53 | 23274 | Arc. Braccae +2 |
| 54 | 23341 | Arcadian Socks +2 |
| 55 | 23074 | Sakonji Kabuto +2 |
| 56 | 23141 | Sakonji Domaru +2 |
| 57 | 23208 | Sakonji Kote +2 |
| 58 | 23275 | Sakonji Haidate +2 |
| 59 | 23342 | Sak. Sune-Ate +2 |
| 60 | 23075 | Mochi. Hatsuburi +2 |
| 61 | 23142 | Mochi. Chainmail +2 |
| 62 | 23209 | Mochizuki Tekko +2 |
| 63 | 23276 | Mochi. Hakama +2 |
| 64 | 23343 | Mochi. Kyahan +2 |
| 65 | 23076 | Ptero. Armet +2 |
| 66 | 23143 | Ptero. Mail +2 |
| 67 | 23210 | Ptero. Fin. G. +2 |
| 68 | 23277 | Ptero. Brais +2 |
| 69 | 23344 | Ptero. Greaves +2 |
| 70 | 23077 | Glyphic Horn +2 |
| 71 | 23144 | Glyphic Doublet +2 |
| 72 | 23211 | Glyphic Bracers +2 |
| 73 | 23278 | Glyphic Spats +2 |
| 74 | 23345 | Glyph. Pigaches +2 |
| 75 | 23078 | Luh. Keffiyeh +2 |
| 76 | 23145 | Luhlaza Jubbah +2 |
| 77 | 23212 | Luh. Bazubands +2 |
| 78 | 23279 | Luhlaza Shalwar +2 |
| 79 | 23346 | Luhlaza Charuqs +2 |
| 80 | 23079 | Lanun Tricorne +2 |
| 81 | 23146 | Lanun Frac +2 |
| 82 | 23213 | Lanun Gants +2 |
| 83 | 23280 | Lanun Trews +2 |
| 84 | 23347 | Lanun Bottes +2 |
| 85 | 23080 | Pitre Taj +2 |
| 86 | 23147 | Pitre Tobe +2 |
| 87 | 23214 | Pitre Dastanas +2 |
| 88 | 23281 | Pitre Churidars +2 |
| 89 | 23348 | Pitre Babouches +2 |
| 90 | 23081 | Horos Tiara +2 |
| 91 | 23148 | Horos Casaque +2 |
| 92 | 23215 | Horos Bangles +2 |
| 93 | 23282 | Horos Tights +2 |
| 94 | 23349 | Horos T. Shoes +2 |
| 95 | 23082 | Peda. M.Board +2 |
| 96 | 23149 | Peda. Gown +2 |
| 97 | 23216 | Peda. Bracers +2 |
| 98 | 23283 | Peda. Pants +2 |
| 99 | 23350 | Peda. Loafers +2 |
| 100 | 23083 | Bagua Galero +2 |
| 101 | 23150 | Bagua Tunic +2 |
| 102 | 23217 | Bagua Mitaines +2 |
| 103 | 23284 | Bagua Pants +2 |
| 104 | 23351 | Bagua Sandals +2 |
| 105 | 23084 | Fu. Bandeau +2 |
| 106 | 23151 | Futhark Coat +2 |
| 107 | 23218 | Futhark Mitons +2 |
| 108 | 23285 | Futhark Trousers +2 |
| 109 | 23352 | Futhark Boots +2 |

## Slip 27

Storage Slip 27, item ID 29338, 110 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 23398 | Agoge Mask +3 |
| 1 | 23465 | Agoge Lorica +3 |
| 2 | 23532 | Agoge Mufflers +3 |
| 3 | 23599 | Agoge Cuisses +3 |
| 4 | 23666 | Agoge Calligae +3 |
| 5 | 23399 | Hes. Crown +3 |
| 6 | 23466 | Hes. Cyclas +3 |
| 7 | 23533 | Hes. Gloves +3 |
| 8 | 23600 | Hes. Hose +3 |
| 9 | 23667 | Hes. Gaiters +3 |
| 10 | 23400 | Piety Cap +3 |
| 11 | 23467 | Piety Bliaut +3 |
| 12 | 23534 | Piety Mitts +3 |
| 13 | 23601 | Piety Pantaln. +3 |
| 14 | 23668 | Piety Duckbills +3 |
| 15 | 23401 | Arch. Petasos +3 |
| 16 | 23468 | Arch. Coat +3 |
| 17 | 23535 | Arch. Gloves +3 |
| 18 | 23602 | Arch. Tonban +3 |
| 19 | 23669 | Arch. Sabots +3 |
| 20 | 23402 | Viti. Chapeau +3 |
| 21 | 23469 | Viti. Tabard +3 |
| 22 | 23536 | Viti. Gloves +3 |
| 23 | 23603 | Viti. Tights +3 |
| 24 | 23670 | Vitiation Boots +3 |
| 25 | 23403 | Plun. Bonnet +3 |
| 26 | 23470 | Plunderer's Vest +3 |
| 27 | 23537 | Plun. Armlets +3 |
| 28 | 23604 | Plun. Culottes +3 |
| 29 | 23671 | Plun. Poulaines +3 |
| 30 | 23404 | Cab. Coronet +3 |
| 31 | 23471 | Cab. Surcoat +3 |
| 32 | 23538 | Cab. Gauntlets +3 |
| 33 | 23605 | Cab. Breeches +3 |
| 34 | 23672 | Cab. Leggings +3 |
| 35 | 23405 | Fall. Burgeonet +3 |
| 36 | 23472 | Fall. Cuirass +3 |
| 37 | 23539 | Fall. Fin. Gaunt. +3 |
| 38 | 23606 | Fall. Flanchard +3 |
| 39 | 23673 | Fall. Sollerets +3 |
| 40 | 23406 | Ankusa Helm +3 |
| 41 | 23473 | An. Jackcoat +3 |
| 42 | 23540 | Ankusa Gloves +3 |
| 43 | 23607 | Ankusa Trousers +3 |
| 44 | 23674 | Ankusa Gaiters +3 |
| 45 | 23407 | Bihu Roundlet +3 |
| 46 | 23474 | Bihu Jstcorps. +3 |
| 47 | 23541 | Bihu Cuffs +3 |
| 48 | 23608 | Bihu Cannions +3 |
| 49 | 23675 | Bihu Slippers +3 |
| 50 | 23408 | Arcadian Beret +3 |
| 51 | 23475 | Arc. Jerkin +3 |
| 52 | 23542 | Arc. Bracers +3 |
| 53 | 23609 | Arc. Braccae +3 |
| 54 | 23676 | Arcadian Socks +3 |
| 55 | 23409 | Sakonji Kabuto +3 |
| 56 | 23476 | Sakonji Domaru +3 |
| 57 | 23543 | Sakonji Kote +3 |
| 58 | 23610 | Sakonji Haidate +3 |
| 59 | 23677 | Sak. Sune-Ate +3 |
| 60 | 23410 | Mochi. Hatsuburi +3 |
| 61 | 23477 | Mochi. Chainmail +3 |
| 62 | 23544 | Mochizuki Tekko +3 |
| 63 | 23611 | Mochi. Hakama +3 |
| 64 | 23678 | Mochi. Kyahan +3 |
| 65 | 23411 | Ptero. Armet +3 |
| 66 | 23478 | Ptero. Mail +3 |
| 67 | 23545 | Ptero. Fin. G. +3 |
| 68 | 23612 | Ptero. Brais +3 |
| 69 | 23679 | Ptero. Greaves +3 |
| 70 | 23412 | Glyphic Horn +3 |
| 71 | 23479 | Glyphic Doublet +3 |
| 72 | 23546 | Glyphic Bracers +3 |
| 73 | 23613 | Glyphic Spats +3 |
| 74 | 23680 | Glyph. Pigaches +3 |
| 75 | 23413 | Luh. Keffiyeh +3 |
| 76 | 23480 | Luhlaza Jubbah +3 |
| 77 | 23547 | Luh. Bazubands +3 |
| 78 | 23614 | Luhlaza Shalwar +3 |
| 79 | 23681 | Luhlaza Charuqs +3 |
| 80 | 23414 | Lanun Tricorne +3 |
| 81 | 23481 | Lanun Frac +3 |
| 82 | 23548 | Lanun Gants +3 |
| 83 | 23615 | Lanun Trews +3 |
| 84 | 23682 | Lanun Bottes +3 |
| 85 | 23415 | Pitre Taj +3 |
| 86 | 23482 | Pitre Tobe +3 |
| 87 | 23549 | Pitre Dastanas +3 |
| 88 | 23616 | Pitre Churidars +3 |
| 89 | 23683 | Pitre Babouches +3 |
| 90 | 23416 | Horos Tiara +3 |
| 91 | 23483 | Horos Casaque +3 |
| 92 | 23550 | Horos Bangles +3 |
| 93 | 23617 | Horos Tights +3 |
| 94 | 23684 | Horos T. Shoes +3 |
| 95 | 23417 | Peda. M.Board +3 |
| 96 | 23484 | Peda. Gown +3 |
| 97 | 23551 | Peda. Bracers +3 |
| 98 | 23618 | Peda. Pants +3 |
| 99 | 23685 | Peda. Loafers +3 |
| 100 | 23418 | Bagua Galero +3 |
| 101 | 23485 | Bagua Tunic +3 |
| 102 | 23552 | Bagua Mitaines +3 |
| 103 | 23619 | Bagua Pants +3 |
| 104 | 23686 | Bagua Sandals +3 |
| 105 | 23419 | Fu. Bandeau +3 |
| 106 | 23486 | Futhark Coat +3 |
| 107 | 23553 | Futhark Mitons +3 |
| 108 | 23620 | Futhark Trousers +3 |
| 109 | 23687 | Futhark Boots +3 |

## Slip 28

Storage Slip 28, item ID 29339, 71 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 21515 | Tokko Knuckles |
| 1 | 21561 | Tokko Knife |
| 2 | 21617 | Tokko Sword |
| 3 | 21670 | Tokko Claymore |
| 4 | 21718 | Tokko Axe |
| 5 | 21775 | Tokko Chopper |
| 6 | 21826 | Tokko Scythe |
| 7 | 21879 | Tokko Lance |
| 8 | 21918 | Tokko Katana |
| 9 | 21971 | Tokko Tachi |
| 10 | 22027 | Tokko Rod |
| 11 | 22082 | Tokko Staff |
| 12 | 22108 | Tokko Bow |
| 13 | 22214 | Tokko Grip |
| 14 | 21516 | Ajja Knuckles |
| 15 | 21562 | Ajja Knife |
| 16 | 21618 | Ajja Sword |
| 17 | 21671 | Ajja Claymore |
| 18 | 21719 | Ajja Axe |
| 19 | 21776 | Ajja Chopper |
| 20 | 21827 | Ajja Scythe |
| 21 | 21880 | Ajja Lance |
| 22 | 21919 | Ajja Katana |
| 23 | 21972 | Ajja Tachi |
| 24 | 22028 | Ajja Rod |
| 25 | 22083 | Ajja Staff |
| 26 | 22109 | Ajja Bow |
| 27 | 22215 | Ajja Grip |
| 28 | 21517 | Eletta Knuckles |
| 29 | 21563 | Eletta Knife |
| 30 | 21619 | Eletta Sword |
| 31 | 21672 | Eletta Claymore |
| 32 | 21720 | Eletta Axe |
| 33 | 21777 | Eletta Chopper |
| 34 | 21828 | Eletta Scythe |
| 35 | 21881 | Eletta Lance |
| 36 | 21920 | Eletta Katana |
| 37 | 21973 | Eletta Tachi |
| 38 | 22029 | Eletta Rod |
| 39 | 22084 | Eletta Staff |
| 40 | 22110 | Eletta Bow |
| 41 | 22216 | Eletta Grip |
| 42 | 21518 | Kaja Knuckles |
| 43 | 21564 | Kaja Knife |
| 44 | 21620 | Kaja Sword |
| 45 | 21673 | Kaja Claymore |
| 46 | 21721 | Kaja Axe |
| 47 | 21778 | Kaja Chopper |
| 48 | 21829 | Kaja Scythe |
| 49 | 21882 | Kaja Lance |
| 50 | 21921 | Kaja Katana |
| 51 | 21974 | Kaja Tachi |
| 52 | 22030 | Kaja Rod |
| 53 | 22085 | Kaja Staff |
| 54 | 22111 | Kaja Bow |
| 55 | 22217 | Kaja Grip |
| 56 | 21519 | Karambit |
| 57 | 21565 | Tauret |
| 58 | 21621 | Naegling |
| 59 | 21674 | Nandaka |
| 60 | 21722 | Dolichenus |
| 61 | 21779 | Lycurgos |
| 62 | 21830 | Drepanum |
| 63 | 21883 | Shining One |
| 64 | 21922 | Gokotai |
| 65 | 21975 | Hachimonji |
| 66 | 22031 | Maxentius |
| 67 | 22086 | Xoanon |
| 68 | 22107 | Ullr |
| 69 | 22218 | Khonsu |
| 70 | 22089 | Sophistry |

## Slip 29

Storage Slip 29, item ID 29340, 110 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 23085 | Boii Mask +2 |
| 1 | 23152 | Boii Lorica +2 |
| 2 | 23219 | Boii Mufflers +2 |
| 3 | 23286 | Boii Cuisses +2 |
| 4 | 23353 | Boii Calligae +2 |
| 5 | 23086 | Bhikku Crown +2 |
| 6 | 23153 | Bhikku Cyclas +2 |
| 7 | 23220 | Bhikku Gloves +2 |
| 8 | 23287 | Bhikku Hose +2 |
| 9 | 23354 | Bhikku Gaiters +2 |
| 10 | 23087 | Ebers Cap +2 |
| 11 | 23154 | Ebers Bliaut +2 |
| 12 | 23221 | Ebers Mitts +2 |
| 13 | 23288 | Ebers Pant. +2 |
| 14 | 23355 | Ebers Duckbills +2 |
| 15 | 23088 | Wicce Petasos +2 |
| 16 | 23155 | Wicce Coat +2 |
| 17 | 23222 | Wicce Gloves +2 |
| 18 | 23289 | Wicce Chausses +2 |
| 19 | 23356 | Wicce Sabots +2 |
| 20 | 23089 | Leth. Chappel +2 |
| 21 | 23156 | Lethargy Sayon +2 |
| 22 | 23223 | Leth. Ganth. +2 |
| 23 | 23290 | Leth. Fuseau +2 |
| 24 | 23357 | Leth. Houseaux +2 |
| 25 | 23090 | Skulker's Bonnet +2 |
| 26 | 23157 | Skulker's Vest +2 |
| 27 | 23224 | Skulk. Armlets +2 |
| 28 | 23291 | Skulk. Culottes +2 |
| 29 | 23358 | Skulk. Poulaines +2 |
| 30 | 23091 | Chev. Armet +2 |
| 31 | 23158 | Chev. Cuirass +2 |
| 32 | 23225 | Chev. Gauntlets +2 |
| 33 | 23292 | Chev. Cuisses +2 |
| 34 | 23359 | Chev. Sabatons +2 |
| 35 | 23092 | Heath. Burgeon. +2 |
| 36 | 23159 | Heath. Cuirass +2 |
| 37 | 23226 | Heath. Gauntlets +2 |
| 38 | 23293 | Heath. Flanchard +2 |
| 39 | 23360 | Heath. Sollerets +2 |
| 40 | 23093 | Nuk. Cabasset +2 |
| 41 | 23160 | Nukumi Gausape +2 |
| 42 | 23227 | Nukumi Manoplas +2 |
| 43 | 23294 | Nukumi Quijotes +2 |
| 44 | 23361 | Nukumi Ocreae +2 |
| 45 | 23094 | Fili Calot +2 |
| 46 | 23161 | Fili Hongreline +2 |
| 47 | 23228 | Fili Manchettes +2 |
| 48 | 23295 | Fili Rhingrave +2 |
| 49 | 23362 | Fili Cothurnes +2 |
| 50 | 23095 | Amini Gapette +2 |
| 51 | 23162 | Amini Caban +2 |
| 52 | 23229 | Amini Glove. +2 |
| 53 | 23296 | Amini Bragues +2 |
| 54 | 23363 | Amini Bottillons +2 |
| 55 | 23096 | Kasuga Kabuto +2 |
| 56 | 23163 | Kasuga Domaru +2 |
| 57 | 23230 | Kasuga Kote +2 |
| 58 | 23297 | Kasuga Haidate +2 |
| 59 | 23364 | Kas. Sune-Ate +2 |
| 60 | 23097 | Hattori Zukin +2 |
| 61 | 23164 | Hattori Ningi +2 |
| 62 | 23231 | Hattori Tekko +2 |
| 63 | 23298 | Hattori Hakama +2 |
| 64 | 23365 | Hattori Kyahan +2 |
| 65 | 23098 | Peltast's Mezail +2 |
| 66 | 23165 | Pelt. Plackart +2 |
| 67 | 23232 | Pel. Vambraces +2 |
| 68 | 23299 | Pelt. Cuissots +2 |
| 69 | 23366 | Pelt. Schyn. +2 |
| 70 | 23099 | Beckoner's Horn +2 |
| 71 | 23166 | Beck. Doublet +2 |
| 72 | 23233 | Beck. Bracers +2 |
| 73 | 23300 | Beck. Spats +2 |
| 74 | 23367 | Beck. Pigaches +2 |
| 75 | 23100 | Hashishin Kavuk +2 |
| 76 | 23167 | Hashishin Mintan +2 |
| 77 | 23234 | Hashi. Bazu. +2 |
| 78 | 23301 | Hashishin Tayt +2 |
| 79 | 23368 | Hashi. Basmak +2 |
| 80 | 23101 | Chass. Tricorne +2 |
| 81 | 23168 | Chasseur's Frac +2 |
| 82 | 23235 | Chasseur's Gants +2 |
| 83 | 23302 | Chas. Culottes +2 |
| 84 | 23369 | Chass. Bottes +2 |
| 85 | 23102 | Kara. Cappello +2 |
| 86 | 23169 | Kara. Farsetto +2 |
| 87 | 23236 | Karagoz Guanti +2 |
| 88 | 23303 | Kara. Pantaloni +2 |
| 89 | 23370 | Karagoz Scarpe +2 |
| 90 | 23103 | Maculele Tiara +2 |
| 91 | 23170 | Macu. Casaque +2 |
| 92 | 23237 | Macu. Bangles +2 |
| 93 | 23304 | Maculele Tights +2 |
| 94 | 23371 | Macu. Toe Sh. +2 |
| 95 | 23104 | Arbatel Bonnet +2 |
| 96 | 23171 | Arbatel Gown +2 |
| 97 | 23238 | Arbatel Bracers +2 |
| 98 | 23305 | Arbatel Pants +2 |
| 99 | 23372 | Arbatel Loafers +2 |
| 100 | 23105 | Azimuth Hood +2 |
| 101 | 23172 | Azimuth Coat +2 |
| 102 | 23239 | Azimuth Gloves +2 |
| 103 | 23306 | Azimuth Tights +2 |
| 104 | 23373 | Azimuth Gaiters +2 |
| 105 | 23106 | Erilaz Galea +2 |
| 106 | 23173 | Erilaz Surcoat +2 |
| 107 | 23240 | Erilaz Gauntlets +2 |
| 108 | 23307 | Eri. Leg Guards +2 |
| 109 | 23374 | Erilaz Greaves +2 |

## Slip 30

Storage Slip 30, item ID 29341, 110 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 23420 | Boii Mask +3 |
| 1 | 23487 | Boii Lorica +3 |
| 2 | 23554 | Boii Mufflers +3 |
| 3 | 23621 | Boii Cuisses +3 |
| 4 | 23688 | Boii Calligae +3 |
| 5 | 23421 | Bhikku Crown +3 |
| 6 | 23488 | Bhikku Cyclas +3 |
| 7 | 23555 | Bhikku Gloves +3 |
| 8 | 23622 | Bhikku Hose +3 |
| 9 | 23689 | Bhikku Gaiters +3 |
| 10 | 23422 | Ebers Cap +3 |
| 11 | 23489 | Ebers Bliaut +3 |
| 12 | 23556 | Ebers Mitts +3 |
| 13 | 23623 | Ebers Pant. +3 |
| 14 | 23690 | Ebers Duckbills +3 |
| 15 | 23423 | Wicce Petasos +3 |
| 16 | 23490 | Wicce Coat +3 |
| 17 | 23557 | Wicce Gloves +3 |
| 18 | 23624 | Wicce Chausses +3 |
| 19 | 23691 | Wicce Sabots +3 |
| 20 | 23424 | Leth. Chappel +3 |
| 21 | 23491 | Lethargy Sayon +3 |
| 22 | 23558 | Leth. Ganth. +3 |
| 23 | 23625 | Leth. Fuseau +3 |
| 24 | 23692 | Leth. Houseaux +3 |
| 25 | 23425 | Skulker's Bonnet +3 |
| 26 | 23492 | Skulker's Vest +3 |
| 27 | 23559 | Skulk. Armlets +3 |
| 28 | 23626 | Skulk. Culottes +3 |
| 29 | 23693 | Skulk. Poulaines +3 |
| 30 | 23426 | Chev. Armet +3 |
| 31 | 23493 | Chev. Cuirass +3 |
| 32 | 23560 | Chev. Gauntlets +3 |
| 33 | 23627 | Chev. Cuisses +3 |
| 34 | 23694 | Chev. Sabatons +3 |
| 35 | 23427 | Heath. Bur. +3 |
| 36 | 23494 | Heath. Cuirass +3 |
| 37 | 23561 | Heath. Gauntlets +3 |
| 38 | 23628 | Heath. Flanchard +3 |
| 39 | 23695 | Heath. Sollerets +3 |
| 40 | 23428 | Nuk. Cabasset +3 |
| 41 | 23495 | Nukumi Gausape +3 |
| 42 | 23562 | Nukumi Manoplas +3 |
| 43 | 23629 | Nukumi Quijotes +3 |
| 44 | 23696 | Nukumi Ocreae +3 |
| 45 | 23429 | Fili Calot +3 |
| 46 | 23496 | Fili Hongreline +3 |
| 47 | 23563 | Fili Manchettes +3 |
| 48 | 23630 | Fili Rhingrave +3 |
| 49 | 23697 | Fili Cothurnes +3 |
| 50 | 23430 | Amini Gapette +3 |
| 51 | 23497 | Amini Caban +3 |
| 52 | 23564 | Amini Glove. +3 |
| 53 | 23631 | Amini Bragues +3 |
| 54 | 23698 | Amini Bottillons +3 |
| 55 | 23431 | Kasuga Kabuto +3 |
| 56 | 23498 | Kasuga Domaru +3 |
| 57 | 23565 | Kasuga Kote +3 |
| 58 | 23632 | Kasuga Haidate +3 |
| 59 | 23699 | Kas. Sune-Ate +3 |
| 60 | 23432 | Hattori Zukin +3 |
| 61 | 23499 | Hattori Ningi +3 |
| 62 | 23566 | Hattori Tekko +3 |
| 63 | 23633 | Hattori Hakama +3 |
| 64 | 23700 | Hattori Kyahan +3 |
| 65 | 23433 | Peltast's Mezail +3 |
| 66 | 23500 | Pelt. Plackart +3 |
| 67 | 23567 | Pel. Vambraces +3 |
| 68 | 23634 | Pelt. Cuissots +3 |
| 69 | 23701 | Pelt. Schyn. +3 |
| 70 | 23434 | Beckoner's Horn +3 |
| 71 | 23501 | Beck. Doublet +3 |
| 72 | 23568 | Beck. Bracers +3 |
| 73 | 23635 | Beck. Spats +3 |
| 74 | 23702 | Beck. Pigaches +3 |
| 75 | 23435 | Hashishin Kavuk +3 |
| 76 | 23502 | Hashishin Mintan +3 |
| 77 | 23569 | Hashi. Bazu. +3 |
| 78 | 23636 | Hashishin Tayt +3 |
| 79 | 23703 | Hashi. Basmak +3 |
| 80 | 23436 | Chass. Tricorne +3 |
| 81 | 23503 | Chasseur's Frac +3 |
| 82 | 23570 | Chasseur's Gants +3 |
| 83 | 23637 | Chas. Culottes +3 |
| 84 | 23704 | Chass. Bottes +3 |
| 85 | 23437 | Kara. Cappello +3 |
| 86 | 23504 | Kara. Farsetto +3 |
| 87 | 23571 | Karagoz Guanti +3 |
| 88 | 23638 | Kara. Pantaloni +3 |
| 89 | 23705 | Karagoz Scarpe +3 |
| 90 | 23438 | Maculele Tiara +3 |
| 91 | 23505 | Macu. Casaque +3 |
| 92 | 23572 | Macu. Bangles +3 |
| 93 | 23639 | Maculele Tights +3 |
| 94 | 23706 | Macu. Toe Sh. +3 |
| 95 | 23439 | Arbatel Bonnet +3 |
| 96 | 23506 | Arbatel Gown +3 |
| 97 | 23573 | Arbatel Bracers +3 |
| 98 | 23640 | Arbatel Pants +3 |
| 99 | 23707 | Arbatel Loafers +3 |
| 100 | 23440 | Azimuth Hood +3 |
| 101 | 23507 | Azimuth Coat +3 |
| 102 | 23574 | Azimuth Gloves +3 |
| 103 | 23641 | Azimuth Tights +3 |
| 104 | 23708 | Azimuth Gaiters +3 |
| 105 | 23441 | Erilaz Galea +3 |
| 106 | 23508 | Erilaz Surcoat +3 |
| 107 | 23575 | Erilaz Gauntlets +3 |
| 108 | 23642 | Eri. Leg Guards +3 |
| 109 | 23709 | Erilaz Greaves +3 |

## Slip 31

Storage Slip 31, item ID 29342, 91 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 23812 | Sapphire Mask |
| 1 | 23813 | Sapphire Platemail |
| 2 | 23814 | Sapphire Gauntlets |
| 3 | 23815 | Sapphire Trousers |
| 4 | 23816 | Sapphire Leggings |
| 5 | 23817 | Jadeite Visor |
| 6 | 23818 | Jadeite Cuirie |
| 7 | 23819 | Jadeite Gloves |
| 8 | 23820 | Jadeite Chausses |
| 9 | 23821 | Jadeite Jambeaux |
| 10 | 23832 | Ruby Coronal |
| 11 | 23833 | Ruby Robe |
| 12 | 23834 | Ruby Cuffs |
| 13 | 23835 | Ruby Slops |
| 14 | 23836 | Ruby Pigaches |
| 15 | 23822 | Diamond Somen |
| 16 | 23823 | Diamond Haramaki |
| 17 | 23824 | Diamond Kote |
| 18 | 23825 | Diamond Hiza. |
| 19 | 23826 | Diamond Sune-Ate |
| 20 | 23827 | Emerald Tiara |
| 21 | 23828 | Emerald Jubbah |
| 22 | 23829 | Emerald Dastanas |
| 23 | 23830 | Emerald Shalwar |
| 24 | 23831 | Emerald Crackows |
| 25 | 23856 | Arrogance Crown |
| 26 | 23857 | Arrogance Plate |
| 27 | 23858 | Arrogance Gaunt. |
| 28 | 23859 | Arrogance Brais |
| 29 | 23860 | Arrogance Sabatons |
| 30 | 23837 | Apathy Mask |
| 31 | 23838 | Apathy Platemail |
| 32 | 23839 | Apathy Gauntlets |
| 33 | 23840 | Apathy Brais |
| 34 | 23841 | Apathy Sabatons |
| 35 | 23842 | Rage Platemail |
| 36 | 23843 | Rage Gauntlets |
| 37 | 23844 | Rage Brais |
| 38 | 23845 | Rage Sabatons |
| 39 | 23846 | Cowardice Petasos |
| 40 | 23847 | Cowardice Coat |
| 41 | 23848 | Cowardice Gloves |
| 42 | 23849 | Cowardice Tonban |
| 43 | 23850 | Cowardice Sabots |
| 44 | 23851 | Envy Crown |
| 45 | 23852 | Envy Cyclas |
| 46 | 23853 | Envy Gauntlets |
| 47 | 23854 | Envy Flanchard |
| 48 | 23855 | Envy Sollerets |
| 49 | 23894 | Prishe's Boots |
| 50 | 24271 | Prishe's Boots +1 |
| 51 | 22003 | Arthro's Scepter |
| 52 | 25674 | Ilm Tiara |
| 53 | 26521 | Ilm Weskit |
| 54 | 25814 | Ilm Manillas |
| 55 | 25857 | Ilm Lappas |
| 56 | 25939 | Ilm Huaraches |
| 57 | 21520 | Ethereal Fists |
| 58 | 21571 | Ethereal Dagger |
| 59 | 21624 | Ethereal Sword |
| 60 | 21666 | Ethereal G. Sword |
| 61 | 21713 | Ethereal Axe |
| 62 | 21771 | Ethereal Great Axe |
| 63 | 21838 | Ethereal Scythe |
| 64 | 21873 | Ethereal Spear |
| 65 | 21911 | Ethereal Katana |
| 66 | 21962 | Ethereal Tachi |
| 67 | 22053 | Ethereal Club |
| 68 | 22090 | Ethereal Staff |
| 69 | 22146 | Ethereal Bow |
| 70 | 22165 | Ethereal Gun |
| 71 | 20655 | Archduke's Sword |
| 72 | 26417 | Archduke's Shield |
| 73 | 24272 | Suzaku Cap |
| 74 | 3756 | Sachertorte |
| 75 | 21950 | Bud Rod |
| 76 | 24273 | Subu Houou Kabuto |
| 77 | 21874 | Abyssbringer |
| 78 | 21949 | Sh. Moogle Rod |
| 79 | 21951 | Sh. Moogle Rod +1 |
| 80 | 20656 | Ja Ja Sword |
| 81 | 21542 | Ja Ja Mace |
| 82 | 26418 | Cactuar Shield |
| 83 | 21543 | Ryofu Uchiwa |
| 84 | 10863 | Abyssal Mask |
| 85 | 18567 | Colibri Scythe |
| 86 | 3758 | Scientist's Board |
| 87 | 22238 | Travesty |
| 88 | 18889 | Momiji Uchiwa |
| 89 | 3761 | Starlight Picture Frame |
| 90 | 18835 | Starlight Harp |

## Slip 32

Storage Slip 32, item ID 29343, 115 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 23895 | Pumm. Mask +4 |
| 1 | 23940 | Pumm. Lorica +4 |
| 2 | 23985 | Pumm. Mufflers +4 |
| 3 | 24030 | Pumm. Cuisses +4 |
| 4 | 24075 | Pumm. Calligae +4 |
| 5 | 23896 | Anchor. Crown +4 |
| 6 | 23941 | Anch. Cyclas +4 |
| 7 | 23986 | Anch. Gloves +4 |
| 8 | 24031 | Anch. Hose +4 |
| 9 | 24076 | Anch. Gaiters +4 |
| 10 | 23897 | Theo. Cap +4 |
| 11 | 23942 | Theo. Bliaut +4 |
| 12 | 23987 | Theo. Mitts +4 |
| 13 | 24032 | Theo. Pant. +4 |
| 14 | 24077 | Theo. Duckbills +4 |
| 15 | 23898 | Spae. Petasos +4 |
| 16 | 23943 | Spae. Coat +4 |
| 17 | 23988 | Spae. Gloves +4 |
| 18 | 24033 | Spae. Tonban +4 |
| 19 | 24078 | Spae. Sabots +4 |
| 20 | 23899 | Atro. Chapeau +4 |
| 21 | 23944 | Atrophy Tabard +4 |
| 22 | 23989 | Atro. Gloves +4 |
| 23 | 24034 | Atro. Tights +4 |
| 24 | 24079 | Atro. Boots +4 |
| 25 | 23900 | Pill. Bonnet +4 |
| 26 | 23945 | Pill. Vest +4 |
| 27 | 23990 | Pill. Armlets +4 |
| 28 | 24035 | Pill. Culottes +4 |
| 29 | 24080 | Pill. Poulaines +4 |
| 30 | 23901 | Rev. Coronet +4 |
| 31 | 23946 | Rev. Surcoat +4 |
| 32 | 23991 | Rev. Gauntlets +4 |
| 33 | 24036 | Rev. Breeches +4 |
| 34 | 24081 | Rev. Leggings +4 |
| 35 | 23902 | Ig. Burgeonet +4 |
| 36 | 23947 | Ig. Cuirass +4 |
| 37 | 23992 | Ig. Fin. Gaunt. +4 |
| 38 | 24037 | Ig. Flanchard +4 |
| 39 | 24082 | Ig. Sollerets +4 |
| 40 | 23903 | Totemic Helm +4 |
| 41 | 23948 | Tot. Jackcoat +4 |
| 42 | 23993 | Tot. Gloves +4 |
| 43 | 24038 | Tot. Trousers +4 |
| 44 | 24083 | Tot. Gaiters +4 |
| 45 | 23904 | Brioso Roundlet +4 |
| 46 | 23949 | Brioso Just. +4 |
| 47 | 23994 | Brioso Cuffs +4 |
| 48 | 24039 | Brios. Cann. +4 |
| 49 | 24084 | Brioso Slippers +4 |
| 50 | 23905 | Orion Beret +4 |
| 51 | 23950 | Orion Jerkin +4 |
| 52 | 23995 | Orion Bracers +4 |
| 53 | 24040 | Orion Braccae +4 |
| 54 | 24085 | Orion Socks +4 |
| 55 | 23906 | Wakido Kabuto +4 |
| 56 | 23951 | Wakido Domaru +4 |
| 57 | 23996 | Wakido Kote +4 |
| 58 | 24041 | Wakido Haidate +4 |
| 59 | 24086 | Wakido Sune. +4 |
| 60 | 23907 | Hachi. Hatsu. +4 |
| 61 | 23952 | Hachi. Chain. +4 |
| 62 | 23997 | Hachiya Tekko +4 |
| 63 | 24042 | Hachiya Hakama +4 |
| 64 | 24087 | Hachiya Kyahan +4 |
| 65 | 23908 | Vishap Armet +4 |
| 66 | 23953 | Vishap Mail +4 |
| 67 | 23998 | Vish. Fin. +4 |
| 68 | 24043 | Vishap Brais +4 |
| 69 | 24088 | Vishap Greaves +4 |
| 70 | 23909 | Con. Horn +4 |
| 71 | 23954 | Con. Doublet +4 |
| 72 | 23999 | Con. Bracers +4 |
| 73 | 24044 | Con. Spats +4 |
| 74 | 24089 | Con. Pigaches +4 |
| 75 | 23910 | Assim. Keffiyeh +4 |
| 76 | 23955 | Assim. Jubbah +4 |
| 77 | 24000 | Assim. Bazu. +4 |
| 78 | 24045 | Assim. Shalwar +4 |
| 79 | 24090 | Assim. Charuqs +4 |
| 80 | 23911 | Laksa. Tricorne +4 |
| 81 | 23956 | Laksa. Frac +4 |
| 82 | 24001 | Lak. Gants +4 |
| 83 | 24046 | Laksa. Trews +4 |
| 84 | 24091 | Laksa. Bottes +4 |
| 85 | 23912 | Foire Taj +4 |
| 86 | 23957 | Foire Tobe +4 |
| 87 | 24002 | Foire Dastanas +4 |
| 88 | 24047 | Foire Churidars +4 |
| 89 | 24092 | Foire Babouches +4 |
| 90 | 23913 | Maxixi Tiara +4 |
| 91 | 23958 | Maxixi Casaque +4 |
| 92 | 24003 | Maxixi Bangles +4 |
| 93 | 24048 | Maxixi Tights +4 |
| 94 | 24093 | Maxixi Toe Sh. +4 |
| 95 | 23914 | Maxixi Tiara +4 |
| 96 | 23959 | Maxixi Casaque +4 |
| 97 | 24004 | Maxixi Bangles +4 |
| 98 | 24049 | Maxixi Tights +4 |
| 99 | 24094 | Maxixi Toe Sh. +4 |
| 100 | 23915 | Acad. Mortar. +4 |
| 101 | 23960 | Acad. Gown +4 |
| 102 | 24005 | Acad. Bracers +4 |
| 103 | 24050 | Acad. Pants +4 |
| 104 | 24095 | Acad. Loafers +4 |
| 105 | 23916 | Geo. Galero +4 |
| 106 | 23961 | Geo. Tunic +4 |
| 107 | 24006 | Geo. Mitaines +4 |
| 108 | 24051 | Geo. Pants +4 |
| 109 | 24096 | Geo. Sandals +4 |
| 110 | 23917 | Runeist Bandeau +4 |
| 111 | 23962 | Runeist Coat +4 |
| 112 | 24007 | Rune. Mitons +4 |
| 113 | 24052 | Rune. Trousers +4 |
| 114 | 24097 | Runeist Boots +4 |

## Slip 33

Storage Slip 33, item ID 29344, 110 items.

| Entry | Item ID | Item |
|---|---|---|
| 0 | 23918 | Agoge Mask +4 |
| 1 | 23963 | Agoge Lorica +4 |
| 2 | 24008 | Agoge Mufflers +4 |
| 3 | 24053 | Agoge Cuisses +4 |
| 4 | 24098 | Agoge Calligae +4 |
| 5 | 23919 | Hes. Crown +4 |
| 6 | 23964 | Hesy. Cyclas +4 |
| 7 | 24009 | Hesy. Gloves +4 |
| 8 | 24054 | Hesy. Hose +4 |
| 9 | 24099 | Hesy. Gaiters +4 |
| 10 | 23920 | Piety Cap +4 |
| 11 | 23965 | Piety Bliaut +4 |
| 12 | 24010 | Piety Mitts +4 |
| 13 | 24055 | Piety Panta. +4 |
| 14 | 24100 | Piety Duckbills +4 |
| 15 | 23921 | Arch. Petasos +4 |
| 16 | 23966 | Arch. Coat +4 |
| 17 | 24011 | Arch. Gloves +4 |
| 18 | 24056 | Arch. Tonban +4 |
| 19 | 24101 | Arch. Sabots +4 |
| 20 | 23922 | Viti. Chapeau +4 |
| 21 | 23967 | Viti. Tabard +4 |
| 22 | 24012 | Viti. Gloves +4 |
| 23 | 24057 | Viti. Tights +4 |
| 24 | 24102 | Viti. Boots +4 |
| 25 | 23923 | Plun. Bonnet +4 |
| 26 | 23968 | Plunderer's Vest +4 |
| 27 | 24013 | Plun. Armlets +4 |
| 28 | 24058 | Plun. Culottes +4 |
| 29 | 24103 | Plun. Poulaines +4 |
| 30 | 23924 | Cab. Coronet +4 |
| 31 | 23969 | Cab. Surcoat +4 |
| 32 | 24014 | Cab. Gauntlets +4 |
| 33 | 24059 | Cab. Breeches +4 |
| 34 | 24104 | Cab. Leggings +4 |
| 35 | 23925 | Fall. Burgeonet +4 |
| 36 | 23970 | Fall. Cuirass +4 |
| 37 | 24015 | Fall. Fin. Gaunt. +4 |
| 38 | 24060 | Fall. Flanchard +4 |
| 39 | 24105 | Fallen's So. +4 |
| 40 | 23926 | Ankusa Helm +4 |
| 41 | 23971 | An. Jackcoat +4 |
| 42 | 24016 | Ankusa Gloves +4 |
| 43 | 24061 | An. Trousers +4 |
| 44 | 24106 | Ankusa Gaiters +4 |
| 45 | 23927 | Bihu Roundlet +4 |
| 46 | 23972 | Bihu Just. +4 |
| 47 | 24017 | Bihu Cuffs +4 |
| 48 | 24062 | Bihu Cann. +4 |
| 49 | 24107 | Bihu Slippers +4 |
| 50 | 23928 | Arcadian Beret +4 |
| 51 | 23973 | Arc. Jerkin +4 |
| 52 | 24018 | Arc. Bracers +4 |
| 53 | 24063 | Arc. Braccae +4 |
| 54 | 24108 | Arc. Socks +4 |
| 55 | 23929 | Sakonji Kabuto +4 |
| 56 | 23974 | Sakonji Do. +4 |
| 57 | 24019 | Sakonji Kote +4 |
| 58 | 24064 | Sakonji Haidate +4 |
| 59 | 24109 | Sakonji Sune. +4 |
| 60 | 23930 | Mochi. Hatsu. +4 |
| 61 | 23975 | Mochi. Chainmail +4 |
| 62 | 24020 | Mochi. Tekko +4 |
| 63 | 24065 | Mochi. Hakama +4 |
| 64 | 24110 | Mochi. Kyahan +4 |
| 65 | 23931 | Ptero. Armet +4 |
| 66 | 23976 | Ptero. Mail +4 |
| 67 | 24021 | Ptero. Fin. G. +4 |
| 68 | 24066 | Ptero. Brais +4 |
| 69 | 24111 | Ptero. Greaves +4 |
| 70 | 23932 | Glyphic Horn +4 |
| 71 | 23977 | Glyphic Doublet +4 |
| 72 | 24022 | Glyph. Bracers +4 |
| 73 | 24067 | Glyph. Spats +4 |
| 74 | 24112 | Glyph. Pigaches +4 |
| 75 | 23933 | Luhlaza Keffiyeh +4 |
| 76 | 23978 | Luhlaza Jubbah +4 |
| 77 | 24023 | Luh. Bazu. +4 |
| 78 | 24068 | Luh. Shalwar +4 |
| 79 | 24113 | Luhlaza Ch. +4 |
| 80 | 23934 | Lanun Tricorne +4 |
| 81 | 23979 | Lanun Frac +4 |
| 82 | 24024 | Lanun Gants +4 |
| 83 | 24069 | Lanun Trews +4 |
| 84 | 24114 | Lanun Bottes +4 |
| 85 | 23935 | Pitre Taj +4 |
| 86 | 23980 | Pitre Tobe +4 |
| 87 | 24025 | Pitre Dastanas +4 |
| 88 | 24070 | Pitre Churidars +4 |
| 89 | 24115 | Pitre Babouches +4 |
| 90 | 23936 | Horos Tiara +4 |
| 91 | 23981 | Horos Casaque +4 |
| 92 | 24026 | Horos Bangles +4 |
| 93 | 24071 | Horos Tights +4 |
| 94 | 24116 | Horos Toe Sh. +4 |
| 95 | 23937 | Peda. Mortar. +4 |
| 96 | 23982 | Peda. Gown +4 |
| 97 | 24027 | Peda. Bracers +4 |
| 98 | 24072 | Peda. Pants +4 |
| 99 | 24117 | Peda. Loafers +4 |
| 100 | 23938 | Bagua Galero +4 |
| 101 | 23983 | Bagua Tunic +4 |
| 102 | 24028 | Bagua Mitaines +4 |
| 103 | 24073 | Bagua Pants +4 |
| 104 | 24118 | Bagua Sandals +4 |
| 105 | 23939 | Fu. Bandeau +4 |
| 106 | 23984 | Futhark Coat +4 |
| 107 | 24029 | Futhark Mitons +4 |
| 108 | 24074 | Futh. Trousers +4 |
| 109 | 24119 | Futh. Boots +4 |
