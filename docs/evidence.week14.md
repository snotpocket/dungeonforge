# Week 14 Evidence — Pipeline and Proxy

**Rule of the sheet:** every number goes next to the command that produced it. A number without
its command earns half marks. Run everything from the project root after `mvn -q compile`.

Two helpers used throughout. Paste them into your shell once:

```bash
ALL()  { find src/main/java -name '*.java' -exec python3 scripts/codeonly.py {} \; ; }
WALK() { java -cp target/classes dungeonforge.Main < scripts/walkthrough14.txt 2>/dev/null; }
```

`ALL` prints every production file with comments stripped. `WALK` plays a fixed 113-command game
on the default seed: it explores every level, picks up armor and potions, tries to wear the
armor, fights its way to the boss room and tries to open the hoard.

---

## 0. The Sprint 10 carry-over (US-10.4) — on the starter, before any code

```bash
ALL | grep -c 'of(EventType.LEVEL_ENTERED'     # publishers
ALL | grep -c 'case LEVEL_ENTERED'             # consumers
ALL | grep -c 'of(EventType.DELVE_SURVIVED'    # publishers
ALL | grep -c 'case DELVE_SURVIVED'            # consumers
python3 scripts/codeonly.py src/main/java/dungeonforge/core/GameWorld.java | grep -c 'populatorFor('
WALK | grep -c 'Deep Delver'
jshell --class-path target/classes scripts/heavytake.jsh 2>/dev/null
```

**0.1** Write the six numbers and the `heavytake` line.

> 0,2,0,2,1,0 floor 1 -> 0 carried false

**0.2** The walkthrough reaches level 4. Why does it never print "Deep Delver"?

> AchievementSystem unlocks it inside 'case LEVEL_ENTERED',  and nothing publishes that event: two consumers, zero publishers. The code that awards the achievement has never runs.

**0.3** `populatorFor(` appears once in `GameWorld`. Is that one a call or a declaration, and what
does that tell you?

> The declaration. One  occurrence that is the declaration means zero callers: dead code left behind when levelGenerator took over the choice in Week 10.

**0.4** `heavytake` puts a 99kg anvil on the floor and types `take anvil`. Your pack holds 60kg.
Where is the anvil afterwards? Open `TakeCommand.doExecute` and name the two lines that are in
the wrong order.

> Nowhere. the floor went from 1 item to 0 and the player is not carrying it. 'it.remove()' runs inside the search loop. and the ```canCarry``` check that can refuse  come after it. The refusal returns false with the item already gone. Sprint 10's test checked that the player did not get the item and never checked the room.

**0.5** After US-10.4, run everything again and write the results. Which number did not move,
and why is that acceptable this sprint?

> 1,2,0,2,0,2, floor 1 -> 1 carried false

---

## 1. BEFORE the pipeline — where is damage decided? (starter or end of US-10.4)

```bash
C=src/main/java/dungeonforge/core/Combat.java
python3 scripts/codeonly.py $C | grep -c 'takeDamage('
python3 scripts/codeonly.py $C | grep -c 'damageFrom'
python3 scripts/codeonly.py $C | grep -c '0\.8'
WALK > /tmp/before-11.1.txt
grep -c 'you for' /tmp/before-11.1.txt                                        # blows landed on you
grep -o 'you for [0-9]*' /tmp/before-11.1.txt | awk '{s+=$3} END{print s}'    # total damage
grep -c 'You die in the dark' /tmp/before-11.1.txt
```

**1.1** Write the six numbers.

> ```3```,```3```,```1```,```30```,```247```,```2``` (the death is printed once by the event and once in the epilogue)

**1.2** Open `Combat.monsterActs`. A melee blow and a ranged blow are computed in two different
`case` arms. List every rule about damage you can find in `Combat`, and say which arm applies it.

>1. State multiplier (```damageFrom```): both arms
>2. Floor of 1 (```Math.max(1, _)``` in ```damageFrom``` ): both arms.
>3. Ranged factor ```0.8```: ranged arm only.
>4. A second floor of 1 around the ranged result: ranged arm only.
>
> Four rules in two arms and a helper. and the order is implied by nesting.

**1.3** If you had to add "defense reduces damage" today, how many places in `Combat` would you
edit?

> Two. the melee arm and the ranged arm. or one if you put it in ```damageFrom```, in which case the ranged factor applies after defense whether you meant that or not. Nothing in the code makes you decide the order. It just happens.

---

## 2. BEFORE — the number on the status line (starter or end of US-11.1)

```bash
ALL | grep 'getDefense()' | grep -vc 'public int getDefense'    # who reads defense
ALL | grep -c 'instanceof Armor'                                # who knows what armor is
grep -c 'cannot equip' /tmp/before-11.1.txt                     # armor the walkthrough tried to wear
grep 'DEF' /tmp/before-11.1.txt | tail -1
```

**2.1** Write the three numbers and paste the status line.

> ```0```,```0```,```3```,
>   ```Delver  HP 0/80  ATK 15  DEF 3  Gold 688  XP 344  Carry 21.9/60.0kg  wielding Notched Shortsword [dmg 5] (2.5kg, 25g)```


**2.2** The status line says `DEF 3`. What has that 3 done for the player in eleven weeks?
Answer with a number from 2.1.

> Nothing Zero lines of code read ```getDefense()```: it is lo0aded from ```config.json```, stored in ```Entity``` and printed.

**2.3** Every theme kit creates an `Armor`. What can a player do with one?

> Carry it and sell-value it. ```equip``` answers "You cannot equip ..." (3 times in the walkthrough), because no code asks ```instanceof Armor``` 

---

## 3. BEFORE — the sword you can put down and keep swinging (starter or end of US-11.1)

```bash
printf 'equip sword\ndrop sword\nstatus\nquit\n' | java -cp target/classes dungeonforge.Main 2>/dev/null | grep -c 'wielding'
```

**3.1** Write the number. What should it be?

> ```2``` (the ```status``` line and the epilogue both say "wielding Notched Shortsword") It should be 0: the sword is on the floor

**3.2** Which command forgot something, and what?

> ```DropCommand``` removes the item from the inventory and never un-equips it. ```Player.equippedWeapon``` still points at an item the player no longer carries

---

## 4. AFTER US-11.1 — the receipt for "nothing changed"

```bash
python3 scripts/codeonly.py $C | grep -c 'takeDamage('
python3 scripts/codeonly.py $C | grep -c 'damageFrom'
python3 scripts/codeonly.py $C | grep -c '0\.8'
WALK > /tmp/after-11.1.txt
diff /tmp/before-11.1.txt /tmp/after-11.1.txt | wc -l
ls src/main/java/dungeonforge/damage | wc -l
mvn -q test; grep -h 'Tests run:' target/surefire-reports/*.txt | awk -F'[:,]' '{s+=$2} END{print s}'
```

(If your `/tmp/before-11.1.txt` was taken on the *starter*, re-take it at your US-10.4 commit:
US-10.4 adds three `== Level` lines, and those are not this story's doing.)

**4.1** Write the seven numbers.

> ```2```, ```0```, ```0```, (file written), ```0```,```6```,```196```

**4.2** `diff` printed 0 lines over a 419-line transcript with 30 blows in it. What does that
prove, and what does it not prove?

> It proves the pipeline computes the same number as the same number as the old arithmetic for the 30 blows this game happened to contain. It does not prove it for blows the game did not contain; the 240-case test (3 states x 40 attack values x 2 kins) covers those

**4.3** Six new files and `Combat` got one line shorter. Was that a good trade *so far*?
Be honest; §5 will change your answer.

> Not yet. Six files to do what two ```case``` arms and a three-line helper did. with identical behavior. Today the pipeline is pure cost. It pays when a rule is added.

---

## 5. AFTER US-11.2 — one class and one line

Do this in order. After T3 (the step is registered) and **before** you edit any test:

```bash
mvn -q test 2>&1 | grep -c 'ERROR\]   '      # failing tests
```

Then finish the story and run:

```bash
git diff --stat <your-US-11.1-sha> -- src/main/java/dungeonforge/core/Combat.java | wc -l
python3 scripts/codeonly.py src/main/java/dungeonforge/damage/DamagePipeline.java | grep -c 'new DefenseStep()'
WALK > /tmp/after-11.2.txt
grep -c 'you for' /tmp/after-11.2.txt
grep -o 'you for [0-9]*' /tmp/after-11.2.txt | awk '{s+=$3} END{print s}'
grep -c 'You die in the dark' /tmp/after-11.2.txt
grep -c 'cannot equip' /tmp/after-11.2.txt
grep 'DEF' /tmp/after-11.2.txt | tail -1
printf 'equip sword\ndrop sword\nstatus\nquit\n' | java -cp target/classes dungeonforge.Main 2>/dev/null | grep -c 'wielding'
```

**5.1** How many tests failed the moment defense started working? Name them.

> ```1```:```theStandardPipelineListsItsRulesInOrder```, the that lists the steps.

**5.2** Every monster blow in the game just got 3 points weaker and 195 of 196 tests did not
notice. Is that good news or bad news?

> Both. Good: the US-11.1 tests build their own pipeline. so a new rule cannot break them. Bad in thirteen weeks nobody wrote a test that pins what a monster's blow costs the player in a real fight. The suite was never guarding that number..

**5.3** Write the eight numbers from the second block and paste the status line.

> ```0```,```1```,(the written), ```33```,```59```,```0```,```0```,```Delver  HP 46/80  ATK 15  DEF 12  Gold 860  XP 430  Carry 33.4/60.0kg  wielding Notched Shortsword [dmg 5] (2.5kg, 25g) wearing  Direwolf pup```,```0```.

**5.4** Same 113 commands. Before: 30 blows, 247 damage, dead in the boss room. After: 33 blows,
59 damage, alive. Why are there *more* blows?

> The player used to die partway the boss fight, so the boss fight ended early. Now the fight runs gto the end and the last three blows get to happen.

**5.5** `git diff --stat` on `Combat.java` printed nothing. Finish this sentence with numbers:
"Adding the defense rule cost ___ new class(es) and ___ changed line(s) in the pipeline, and ___
line(s) in `Combat`."

> 1 new class (```DefenseStep```), 1 line in ```DamagePipeline.standard()```. 0 lines in ```Combat```

**5.6** 33 blows cost 59 points, under 2 a blow, with `DEF 12`. Which step is doing most of the
work now, and is that a pattern problem or a numbers problem?

> ```MinimumDamageStep```. Most blows are being cut to below 1 and floored. That is a balance problem (armor values of 5-9 against attacks of 5-15), not a design problem, and the pipeline makes it a one-line fix wherever you decide the fix belongs.

---

## 6. BEFORE the proxy — who looks inside a chest? (end of US-11.2)

```bash
find src/main/java -name '*.java' ! -name Chest.java ! -name Item.java \
  -exec python3 scripts/codeonly.py {} \; | grep -c '\.children()\|\.getContents()'
ALL | grep -c 'instanceof Chest'
jshell --class-path target/classes scripts/worldcount.jsh 2>/dev/null
```

**6.1** Write the two counts and the `worldcount` line.

> ```5```,```3```,```loot 35  monsters 26  boss-room getChests 1```

**6.2** Five call sites read a chest's contents. Name the files they are in.

> ```CompositeIterator``` (1), ```TurnSnapshot``` (3: the capture and two in ```restore```), ```CommandParser``` (1, in ```look```)

**6.3** Prediction, before you code: three places ask `instanceof Chest`. A `LockedChest` will
*not* be a `Chest`. What will each of those three places do when it meets one?

> All three will skip it. ```Room.getChests()``` will not return it; ```look``` will not treat it as a chest; ```TurnSnapshot``` will not record its contents. so undo will not restore them. (7 checks this prediction.)

---

## 7. AFTER US-11.3 — the receipt, and the blind spots

```bash
for f in core/CompositeIterator commands/TakeCommand core/Room; do
  git diff --stat <your-US-11.2-sha> -- src/main/java/dungeonforge/$f.java | wc -l; done
for f in $(find src/main/java -name '*.java' ! -name LockedChest.java); do
  python3 scripts/codeonly.py $f | grep -q LockedChest && basename $f; done | sort
jshell --class-path target/classes scripts/worldcount.jsh 2>/dev/null
WALK | grep -n "Tyrant's"
find src/main/java -name '*.java' | wc -l
bash scripts/verify_wk14.sh | tail -1
```

**7.1** Write the three diff counts and the list of files.

> ```0```,```0```,```0```,```BossRoomPopulator.java```,```TurnSnapshot```,```UnlockCommand```

**7.2** `take` cannot reach inside a locked hoard and `TakeCommand.java` did not change. Explain
how, naming the one method that makes it true.

> ```TakeCommand``` walks ```room.contents()```. a ```CompositeIterator```, which descends into whatever ```children()``` returns. ```LockedChest.children()``` returns an empty iterator while locked. so the walk has nothing to descent into.

**7.3** Paste the `worldcount` line. Loot went from 35 to ___ and monsters from 26 to ___.
Account for the loot change item by item, and say what the monster number proves.

> ```loot 34  monsters 26  boss-room getChests 0```. 35 → 34; twp items are hidden behind the lo0ck (-2) and one key was added (+1). 26 -> 26: the key was placed without a dice roll. so no seed moved and every existing dungeon is the dungeon.

**7.4** `boss-room getChests` went from 1 to 0, and the hoard is still on the floor. Was your
6.3 prediction right? Is this a bug today?

> Yes: ```getChests()``` asks ```instanceof Chest``` and the proxy is not one. Not a bug today, because after this sprint only ```look``` calls ```getChests()``` and ```look``` now handles other containers separately. It is a trap for the next person who uses ```getChests()``` to mean "every container"

**7.5** Paste the `WALK | grep` output. Which line shows protection and which shows the proxy
getting out of the way?

> bash-3.2$ WALK | grep -n "Tyrant's"
> 264:  You take Tyrant's key.
> 396:  On the floor: Tyrant's Hoard (locked, 11.5,kg)
> 399:  The Tyrant's key turns. The Tyrant's Hoard opens.
> 403:  On the floor: Tyrant's Hoard (11.5kg, 400g, 2 items)
> 408:  You take Tyrant's Hoard.

**7.6** The "locked" line says `11.5kg`. An empty chest weighs 5.0kg. What did the proxy just tell a
player who has not found the key, and is that a defect?

> That there is 6.5kg of something inside. ```getWheight()``` is not guarded. It is a decision. not an accident: a lock does not make a chest lighter, and ```canCarry``` needs the true weight. But it is information, and a proxy guards exactly the methods you chose to guard and no others.

**7.7** File count and harness line.

> ```105``` (94 on the starter: +7 in ```damage```, +1 ```DefenseStep```, + 3 for ```key```,```LockedChest```,```UnlockCommand```). 49/49

---

## 8. The honest accounting

**8.1 Pipeline.** One thing it bought, with a number from §5. One thing it cost, with a number
from §4.

> Bought: a new damage rule cost 1 class and 1 line and 0 lines of ```Combat```, Cost: 6 new files for behavior that was identical (```diff``` = 0 lines): and to know what a blow costs you now read a list and four classes instead of one method

**8.2 Proxy.** One thing it bought, with a number from §7. One thing it cost, with a number
from §7.

> Bought a locked chest with 0 changed lines in ```CompositeIterator```, ```TakeCommand``` and ```room```. Cost: 3 ```instanceof Chest``` sites that cannot see it one of which (```TurnSnapshot```) needed a new mechanism (```memento()```) so undo could keep working without the proxy handing out its chest

**8.3** Hours per story, actual:

| Story   | Points | Hours |
|---------|--------|-------|
| US-10.4 | 1      | 1     |
| US-11.1 | 3      | 1     |
| US-11.2 | 3      | 1     |
| US-11.3 | 3      | 2     |

**8.4 Retro line.** One sentence: what will you do differently in Sprint 12?

> I would fill out the evidence as i complete the lab.
