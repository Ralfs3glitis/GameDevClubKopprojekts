# Analīze
## Kopīgi programmēta spēle "datorspēļu dizains un programmēšana" pulciņa ietvaros
### Kāda ir galvenā piesaiste žanram?
Var bezgalīgi spēlēt, jo nav noteikta sižeta vai mērķa, kas ierobežo.

### Kādas ir 5 populārākās šī žanra spēles?

#### Megabonk
![Image](https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3405340/d06cb39a82a703e42541085fc61b42d80904b3f8/header.jpg?t=1760445338)

#### Deep Rock Galactic: Survivor
![Image](https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2321470/0e8c1c1b24117b18cf37cac700440a836249a79b/header_alt_assets_13.jpg?t=1794920587)

#### KORRIDOR
![Image](https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3739580/6d6fea5275ce8f5455c72b50aa44581147329ec5/header.jpg?t=1795444427)

#### Brotato
![Image](https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1942280/f98281910016f8924be37cce3d4b119f5223a358/header.jpg?t=1794905667)

#### Delve Survivors
![Image](https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3319680/e956a09a0b65e67d4605decebc4570db13070a2a/header.jpg?t=1795357398)

### Brotato analīze

#### Spēles Core Loop
- Nogalina pretiniekus un savāc exp.
- Līmeņa beigās ja dabū jaunu līmeni izvēlas uzlabojumu.
- Sāk jaunu līmeni
#### Vienu no tās mehāniku MDA framework (pēc izvēles)
Upgrade sistēma :
- Kad paceļ līmeni, līmeņa beigās dod izvēlēties 4 uzlabojumus, kas uzlabo dažādus aspektus spēlētājam.
- Spēlētājam vajag izlemt ko vajag prioritizēt.
- 
#### Bonuss - jautājums: cik cilvēki veidoja spēli?
viens cilvēks

# Kā tu taisītu?
## Spējas
- Mezgli
  - Sprite2D
  - Area2D
- Resursus izmantotu speju variantu un uzlabošanas iespēju definēšanai.
```
ja cooldown beidzies tad
  izveidot lodi pie speletaja
  iestatīt ātrumu un damage no speju datiem
  iestatīt cooldown
```

## Pretiniekus
- Mezgli
  - CharacterBody2D
  - Sprite2D
  - CollisonShape2D
  - NavigationAgent2D
- Resursus neizmantotu
```
Ja distance no pretinieka līdz speletaja mazaka par šaušanas distanci tad
  ja nav cooldown tad
    izšaut
savādāk
  pārvietoties pie speletaja
```

## Spēlētāju (ar iespēju mainīt tēlu)
- Mezgli
  - CharacterBody2D
  - Sprite2D
  - AnimationPlayer
  - AnimationTree
  - CollisonShape2D
- Resursus izmantotu lai ielādētu un saglabātu datus
```
ja piespiesta peles poga tad
  izšaut peles virzienā

velocity vienāds ar piespiestām pogām virzienu
spelet animāciju
kustēties pēc iegūtās velocity
```

## Spēlētāja rādītājus (stats), piem. dzīvības, crit chance, crit damage, might / power.
- UI mezglus
- Resursus neizmantotu
```
ja mainījās vertība tad
  atjaunot rādītāju tekstu
```

## Pretinieku veidošanos (spawning)
- Mezgli
  - timer
  - Pretinieku mezglu
- Resursus neizmantotu
```
ja timeris beidzies tad
  izvēlēties nejaušu pozīciju
  iestatīt pretinieku pozīciju
  pievienot pretinieku
```

## Pieredzi un jaunu līmeņu iegūšanu
- Mezgli
  - 
- 
```
```
## Jaunu spēju atbloķēšanu
- Mezgli
  - Control
  - BoxContainer
  - Button
- Izmantotu resursus lai iegūtu uzlabošanas iespējas
```
ja uzpiesta uzlabošanas poga tad
  uzlabot spelētāju speju rādītājus
  atjaunot uzlabošanas iespējas
```
# Mezglu arhitektūra
![Image](https://github.com/Ralfs3glitis/GameDevClubKopprojekts/blob/Ralfs_Saldnieks/Screenshot-20261202-172353.png?raw=true)
