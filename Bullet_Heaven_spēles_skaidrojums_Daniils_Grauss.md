# Bullet Heaven spēles arhitektūra

Es veidotu 2D spēli ar skatu no augšas, līdzīgu *Brotato*. Spēlētājs pārvietotos pa arēnu, bet ieroči automātiski uzbruktu pretiniekiem. Spēles mērķis būtu izdzīvot pēc iespējas vairāk viļņu un sasniegt jaunu rekordu.

## 1. Spējas

Spēlē būtu tuvcīņas, distances un maģiskās spējas. Tās automātiski uzbruktu tuvākajam pretiniekam, kas atrodas uzbrukuma zonā.

**Mezgli:** `Node2D` – spējas galvenais mezgls, `Sprite2D` – ieroča izskats, `Area2D` un `CollisionShape2D` – uzbrukuma zona, `Timer` – laiks starp uzbrukumiem.

**Resursi:** ieroču attēli un spēju dati, piemēram, bojājumi un uzbrukuma attālums.

**Pseidokods:**

```text
Kad taimeris beidzas:
    Atrast tuvāko pretinieku uzbrukuma zonā
    Ja pretinieks ir atrasts:
        Uzbrukt atbilstoši spējas veidam
    Palaist taimeri no jauna
```

## 2. Pretinieki

Būtu pieci pretinieku veidi: parastie, ātrie, smagie, distances pretinieki un bosi. Tie atšķirtos ar ātrumu, dzīvībām un uzbrukumiem.

**Mezgli:** `CharacterBody2D` – kustība, `AnimatedSprite2D` – izskats un animācija, `CollisionShape2D` – sadursmes, `Area2D` – uzbrukuma zona, `Timer` – laiks starp uzbrukumiem.

**Resursi:** pretinieku attēli, animācijas un saglabātas ainas.

**Pseidokods:**

```text
Pārvietoties spēlētāja virzienā
Ja spēlētājs ir uzbrukuma zonā:
    Uzbrukt ar noteiktu laika intervālu
Ja pretinieka dzīvības ir 0 vai mazāk:
    Izveidot pieredzes kristālu un monētu
    Nosūtīt signālu par pretinieka nāvi
    Dzēst pretinieku
```

## 3. Spēlētājs

Pirms spēles sākuma varētu izvēlēties tēlu. Katram tēlam būtu savs izskats un sākotnējie rādītāji. Ieroci varētu izvēlēties neatkarīgi no tēla. Kustības taustiņus iestatītu ar `Input Map`.

**Mezgli:** `CharacterBody2D` – kustība, `AnimatedSprite2D` – tēla izskats, `CollisionShape2D` – sadursmes, `Node2D` – ieroču grupēšana, `Button` – tēla izvēle.

**Resursi:** tēlu attēli, animācijas un sākotnējie rādītāji.

**Pseidokods:**

```text
Izvēlēties tēlu un sākuma ieroci
Iestatīt tēla izskatu un rādītājus
Sākt spēli
Pārvietot tēlu atbilstoši nospiestajiem taustiņiem
Ja spēlētāja dzīvības ir 0 vai mazāk:
    Beigt spēli un parādīt rezultātu
```

## 4. Spēlētāja rādītāji (Stats)

- Health – dzīvības
- Might / Power – uzbrukuma spēks
- Attack Speed – uzbrukuma ātrums
- Movement Speed – pārvietošanās ātrums
- Crit Chance – kritiskā trāpījuma iespēja
- Crit Damage – kritiskā trāpījuma bojājumi
- Armor – aizsardzība
- Health Regen – dzīvību atjaunošana
- Attack Range – uzbrukuma attālums

**Mezgli:** `CharacterBody2D` – rādītāji spēlētāja skriptā, `ProgressBar` – dzīvību josla, `Timer` – dzīvību atjaunošana, `Button` – uzlabojumu izvēle.

**Resursi:** tēlu sākotnējo rādītāju glabāšanai.

**Pseidokods:**

```text
Uzbrūkot:
    Aprēķināt bojājumus pēc uzbrukuma spēka
    Ja ir kritiskais trāpījums:
        Palielināt bojājumus
Saņemot bojājumus:
    Samazināt bojājumus atbilstoši bruņām
    Samazināt dzīvības un atjaunināt dzīvību joslu
Kad beidzas dzīvību atjaunošanas taimeris:
    Atjaunot daļu dzīvību, nepārsniedzot maksimumu
```

## 5. Pretinieku veidošanās (Spawning)

Pretinieki parādītos dažādās arēnas vietās. Ar katru vilni palielinātos to skaits un grūtības pakāpe. Reizēm parādītos arī bosi.

**Mezgli:** `Node2D` – pretinieku grupēšana un viļņu vadība, `Timer` – laiks starp pretinieku parādīšanos.

**Resursi:** saglabātas pretinieku ainas, lai tos varētu izveidot vairākas reizes.

**Pseidokods:**

```text
Sākt vilni un noteikt pretinieku skaitu
Ar taimeri pakāpeniski izveidot visus viļņa pretiniekus
Ja visi paredzētie pretinieki ir izveidoti un iznīcināti:
    Pabeigt vilni
    Ļaut savākt atlikušās monētas un kristālus
    Atvērt veikalu
Pēc veikala aizvēršanas:
    Sākt nākamo vilni
```

## 6. Pieredze un jaunu līmeņu iegūšana

Pēc pretinieku iznīcināšanas izkristu pieredzes kristāli un monētas. Sasniedzot jaunu līmeni, spēlētājs izvēlētos vienu no trim nejaušiem rādītāju uzlabojumiem.

**Mezgli:** `Area2D` un `CollisionShape2D` – savākšanas zona, `Sprite2D` – kristālu un monētu izskats, `ProgressBar` – pieredzes josla, `Button` – uzlabojuma izvēle.

**Resursi:** kristālu un monētu attēli un saglabātas ainas.

**Pseidokods:**

```text
Savācot kristālu:
    Pievienot pieredzi un dzēst kristālu
    Kamēr pietiek pieredzes jaunam līmenim:
        Atņemt līmenim nepieciešamo pieredzi
        Palielināt līmeni
        Apturēt spēli un piedāvāt trīs uzlabojumus
        Pielietot izvēlēto uzlabojumu
    Atjaunināt pieredzes joslu un turpināt spēli
Savācot monētu:
    Palielināt monētu skaitu un dzēst monētu
```

## 7. Jaunu spēju atbloķēšana

Pēc katra viļņa veikalā par monētām varētu iegādāties jaunas spējas, uzlabot ieročus un rādītājus. Spēcīgākiem ieročiem būtu nepieciešams augstāks līmenis.

**Mezgli:** `Node2D` – veikala elementu grupēšana, `Button` – pirkšana un veikala aizvēršana.

**Resursi:** ieroču attēli un spēju dati, kuros norādīta cena un nepieciešamais līmenis.

**Pseidokods:**

```text
Atvērt veikalu pēc viļņa
Izvēlēties preci
Ja pietiek monētu un ir nepieciešamais līmenis:
    Atņemt monētas
    Pievienot spēju vai uzlabojumu
Citādi:
    Neveikt pirkumu
Aizverot veikalu:
    Sākt nākamo vilni
```

## Informācijas avoti

- [Godot – Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html)
- [Godot – Resources](https://docs.godotengine.org/en/stable/tutorials/scripting/resources.html)
- [Godot – Signals](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html)
