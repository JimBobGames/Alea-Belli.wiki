### Introduction

In the 19th century infantry weapons progressed from smoothbore flintlock muskets to rifled weapons. We need to model in the combat resolution the effectiveness of the different weapons.

The basic unit in the game is the Regiment, we'll make the assumption that all soldiers are equipped with the same weapon.

### Rate of fire

Let's take the [Brown Bess](https://en.wikipedia.org/wiki/Brown_Bess) smoothbore musket as our starting point.

A properly trained group of regular infantry soldiers was able to load and fire four rounds per minute. 
A crack infantry company could load and fire five rounds in a minute.

So lets introduce our first value for a firearm, 'Rate Of Fire Per Minute' this will vary by the quality of the firing unit:

| Regiment Quality  | Rate Of Fire Per Minute |
| ------------- | ------------- |
| Elite   | 5  |
| Veteran  | 4  |
| Regular| 3  |
| Green| 2  |
| Untrained| 1  |

This of course will vary by weapon type - an American civil war Henry repeating rifle will fire significantly faster.

Should this also vary by nation ? Should the Napoleonic era British regiment have a buff or are they just higher quality ?

### Trials

From  [The Accuracy Of Black Powder Muskets](http://www.willegal.net/iron_brigade/musket.pdf)  

Despite the inaccuracies of the smooth bore musket, studies were made by various nations in the 18th and 19th centuries to determine the effectiveness of a body of musketeers against the enemy.

At the trials a group of musketeers would aim and shoot at a target the size of a battalion or company and count the number of hits at one or more known ranges. Also there were trials to determine how many volleys could be delivered over a given length of time. Prussian trials in 1810 found that a musketeer could deliver 2 to 2-1/2 rounds per minute, which is comparable to the British rate of fire. However, the Prussian trials also showed that there was a lot of variability in the reloading rate

Percentage of musket ball hits on a fixed target:

| Range (Yards)  | Infantry Target | Cavalry Target|
| ------------- | ------------- |------------- |
| 100   | 75.0%	 |	83.3% |
| 200  | 37.5%	|	50.0% |
| 300|   33.3% |		37.5% |

Another experiment described by Mueller (1811) involved the use of aiming versus no aiming. Infantrymen in the aiming group were encouraged to aim their muskets as hunters would instead of just pointing it roughly ahead and pulling the trigger. Each group fired 1,000 rounds against a cavalry target. The results of this experiment are shown below:

| Range (Yards)  | Aimed shots | Unaimed shots|
| ------------- | ------------- |------------- |
| 100   | 53.4%	 |	40.3% |
| 200  | 31.8%	|	18.3% |
| 300|   23.4% |		14.9% |
| 400|   13.0% |		6.5% |


These results demonstrate that aimed fire is significantly better than unaimed fire, even for a smoothbore musket, especially more significant at longer ranges. 

This indicates that skirmishers using aimed fire from long range can actually cause significant casualties. However, skirmishers also tend to shoot less often than formed volley shooters, roughly canceling out the increased benefit of aiming. British infantry of the Napoleonic Wars were taught to aim their volleys. Aimed fire and the excellent British reload training would explain the factors contributing to the renowned British, superior fire discipline

| Range (Yards)  | Percentage of hits|
| ------------- | ------------- |
| 100		| 75% | 
| 200		| 42% | 
| 300		| 16% | 
| 400		| 4.5% | 

### Actual Battlefield Results

At the Battle of Blenheim (1704) the British with five battalions attacked the French fortified positions along a front of 750 yds. The French had approximately 4,000 fusiliers deployed along 900 yds. 
The French opened fire at 30 yards with a single devastating volley causing 33 percent casualties to the British attacking force. 
This came to approximately 800 casualties. Therefore 20 percent of the French rounds were effective. If we assume that 15 percent of the French muskets misfired, this gives an effective rate of 23 to 24 percent of those muskets that actually fired.

At the Battle of Fontenoy (1745) five British battalions with a total strength of 2,500 men, less a few hundred men due to French artillery fire, let loose a volley at 30 yards 
against an attacking force of five French battalions. The British volley caused 600 casualties to the French. This would mean that the British muskets were hitting with an effective rate of 25 percent.

At the Battle of Minden (1759) Hughes estimates that the effectiveness of musketry by both British and French was less than two percent per volley. In this battle the French and British engaged at much longer ranges, 100 to 150 yards. At the Battle of Albuera (1811) a French divisional column attacked the British position. The British muskets averaged a two-percent effectiveness rating at that battle at a range of 100 to 150 yards. However, at the same battle on the French left flank, the average effectiveness was about 5-1/2 percent per volley for both sides. Hughes concluded that at Albuera the actual effectiveness dropped off rapidly with range between 30 and 200 yards. He also stated that smoke on the battlefield often obscured the aim of the shooters, which would lower the effectiveness dramatically. Hughes also concluded that the infantry of the first half of the 18th century are better trained than those of the later 18th and early 19th centuries. If true, then one would expect higher musket effectiveness for the earlier period.

Based on the above historical incidences, war game rules should take incorporate a range attenuation factor. Range attenuation simulates the effectiveness of the smoothbore musket in battle. 

The effectiveness of infantry musketry is also affected by training, discipline, morale, and local conditions (smoke, cover, etc.).

At the Battle of the Plains of Abraham, in 1759, when British and colonial troops broke the power of France in North America, outside Quebec, this was how it was done.

The British force had landed in boats and scaled the bluffs up to the Plains of Abraham under cover of darkness. At dawn their 4,500 troops were drawn up in a line, two ranks deep and 1 km long, facing the walls of Quebec.
The French defenders also had about 4,500 men, but they had more militia and Native allies, and fewer Regulars than the British.

The French advanced towards the British lines from Quebec, and started firing from about 120 meters out. The British stood (and fell) silent in their ranks until the French had approached to 40 meters. Then they fired their rolling volleys, which stopped the French advance in its tracks and then sent them hurtling backwards.


Tests conducted by various European armies in the 18th c. make this much very clear. The Prussian M-1782 had a 60% hit rate on a target 10 ft long x 6 ft tall at 80 yards. The Charleville was slightly better; the Brown Bess somewhat worse. But these results were under ideal conditions: calm, rested, well-fed soldiers aiming at large targets of known size and range which didn’t return fire. In practice, anywhere from 10–33% of trigger-pulls ended in a misfire, usually due to damp conditions, sloppy loading or because the flints in the soldiers’ locks were dulled from constant firing, thereby producing insufficient sparks to ignite the priming charge. Throw in poor visibility due to smoke, fidgety hands, lack of sleep, dysentery, lack of sufficient calories, and other factors, and commanders reckoned that in combat their men achieved something more like a 10% hit rate overall.

During the Peninsular Campaign, the British estimated that it took 450 rounds to kill a Frenchman;

Laurema (1956) states that at the end of the eighteenth century 15 percent of musket shots misfired even in dry conditions

Gunpowder leaves a residue after igniting inside the chamber of a musket. This residue continues to accumulate during the heat of battle. This increases the reload time and increases the chance for a misfire. Also flints are brittle and can break, requiring replacement. During a battle a battalion will tend to increase its reload time and deliver less shot as the fouling increases over time. Therefore the most effective volley will be the initial volley and the early subsequent volleys. Some wargame rules give a bonus for the first time a unit shoots. Depending on the time scale of the ruleset, this is a valid factor.

The use of skirmishers during the period of the smoothbore musket to harass the enemy was not uncommon. Typically the skirmishers used the same weapon as the formed troops. Though shots at longer distances were inaccurate, an aimed shot at 50 yards could hit an intended, individual target.


## Tactics

### Volley Fire

The volley fire technique transformed soldiers carrying firearms into organized firing squads with each row of soldiers firing in turn and reloading in a systematic fashion.

### Countermarch (Salvo fire ??)

This complex battlefield maneuver consisted of lining up three files of soldiers five ranks deep to shoot and then yield their place at the front to those who had been behind them and then to load again and continue in order to maintain a steady rate of fire

### Attack column

In the 19th century, a new tactic was devised by the French during the French Revolutionary Wars. This was the colonne d'attaque, or attack column, consisting of one regiment up to two brigades of infantry. Instead of advancing slowly all across the battlefield in line formations, the French infantry were brought forward in such columns, preceded by masses of skirmishers to cover and mask their advance. The column would then normally deploy into line right before engaging the enemy with either fire or bayonet. This allowed the French Revolutionary and Napoleonic infantry a much greater degree of mobility compared to their Ancien Régime opponents, and also allowed much closer cooperation of infantry with cavalry and artillery, which were free to move in between the infantry columns of the former rather than being trapped in between the linear formation of the latter. The 'colonne d'attaque' was henceforth adopted by all European armies during and after the Napoleonic Wars. While some British historians, such as Sir Charles Oman, have postulated that it was the standard French tactic to charge enemy lines of infantry head on with their columns, relying on the morale effect of the huge column, and hence were often beaten off by the devastating firepower of the redcoats, more current research into the subject has revealed that such occasions were far from the norm, and that the French normally tried deploying into lines before combat as well.[51]


## Range of Engagement

Bodies of musketeers generally engaged in firefights at ranges of 100 yards. However, in the early period, it was not unusual to engage at longer ranges. 

During the 18th century, it was not unusual to fire an initial volley at ranges of less than 50 yards. Firefights between opposing lines of infantry tended to last no more than 15 minutes. 

At the end of this time one side or the other would give way due to morale loss. Wargame rules that use a first volley bonus cause a tendency amongst the players to withhold their fire until within the most effective range. This tends to simulate actual tactics of the period.

[Clauswitz](http://old.scotwars.com/equip_smoothbore_musketry.htm) was a general in the Prussian army during the Napoleonic Wars. After those wars he wrote a famous treatise on warfare, "Clauswitz on War." 

One of his observations was that a body of troops can engage an enemy of frontage up to 50% of its own. Both sides would suffer the same casualty rate. 

His reasoning was that the smaller frontage unit would present less of a target area. The larger unit would present a greater target area, allowing more hits by the smaller unit. 

His premise was that one should deploy less troops on the line and hold back the rest in reserve. 

Most battalions engaged in firefight at a range of 100 yards. A battalion's front was about 200 yards. Based on these one can infer the approximate scatter angle for a smoothbore musket is about 22-1/2 degrees. Another corollary for wargame rules is that a unit firing at a larger target gets a "to hit" bonus that is roughly equal to 50% for a target(s) covered within its full arc of fire.

## Further Improvements

After the Napoleonic Wars, the next major innovation for the smoothbore musket was the invention of the percussion cap. The percussion cap eliminated the use of the flint. This invention further reduced misfires due to the flint failing. It also improved reliability in high winds, because there was no need for a firing pan with loose powder. It also decreased the reload time. Percussion muskets were also known as caplocks.

The caplock smoothbore musket was the ultimate weapon before the invention of the rifled musket. The invention of the greased patch and the rifling of the musket barrel in the 1850s ended the span of four centuries of the domination of the smoothbore musket in warfare.

The smoothbore musket was a firearm that dominated the battlefield from the 16th until 19th centuries. Wargame rules writers should look carefully at historical data to account for certain factors that influenced tactics on the battlefield. There is certainly hard evidence to give British Napoleonic infantry bonuses for their fire discipline due to greater rate of fire and aimed shooting. There is also evidence both from observation and mathematical analysis to support a bonus for shooting at a larger frontage target. 

Depending on the time scale of the ruleset, a bonus for the initial volley is appropriate. The first volley bonus tends to cause players to withhold the fire of their battalions until within effective range. However, the general effectiveness of musket fire is about 3 to 5 percent at ranges of 100 to 200 yards, which is far less than the theoretical maximum.


## Conclusions
1. Rate of fire varies by the quality of troops, their condition (tired for example)
2. Line infantry fire unaimed shots while light infantry fire aimed shots which are more accurate
3. There is a high rate of misfires for flintlock muskets, even more so in rainy conditions - 15% or higher.
4. The hit percentage varies by the target (Line, Skirmish, Column??, Cavalry and Artillery. Also by the number of targets
5. Engagement distances are low 80 yards ?
6. An aimed shot by a smoothbore musket against an infantry target at 100 yards will hit roughly 75%, whereas an unaimed shot is 40%. Thats under ideal conditions lets halve it for battlefield conditions.


## Infantry Movement Rate

(from the excellent blog [Rod's Wargaming](https://rodwargaming.wordpress.com/miltary-historical-research/military-historical-research/napoleonic-infantry-march-rates/)

1. Ordinary Step (75 paces per minute).
2. Quick Step (108 paces per minute). I'll perhaps use 105 for simplicity.
3. Quickest Step (120 paces per minute). Used for wheeling.
4. Double Time (150 paces per minute). Used for charging and skirmisher movement

I'll assume that 1 pace is equivalent to 1 yard also for simplicity.

This gives me some states to describe movement - Halted, Halting, OrdinaryStep, QuickStep, QuickestStep, DoubleTime.

Halting I'm thinking is to give a point for a defender to fire while the attacker sorts himelf out.


