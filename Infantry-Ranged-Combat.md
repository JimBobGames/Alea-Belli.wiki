### Introduction

In the 19th century infantry weapons progressed from smoothbore flintlock muskets to rifled weapons. We need to model in the combat resolution the effectiveness of the different weapons.

The basic unit in the game is the Regiment, we'll make the assumption that all soldiers are equipped with the same weapon.

## Rate of fire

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

(I forgot to take a note of the site I used which described these trials)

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

Range (yd.)	Percentage of hits
100		75%
200		42%
300		16%
400		4.5%

### Actual Battlefield Results

At the Battle of Blenheim (1704) the British with five battalions attacked the French fortified positions along a front of 750 yds. The French had approximately 4,000 fusiliers deployed along 900 yds. 
The French opened fire at 30 yards with a single devastating volley causing 33 percent casualties to the British attacking force. 
This came to approximately 800 casualties. Therefore 20 percent of the French rounds were effective. If we assume that 15 percent of the French muskets misfired, this gives an effective rate of 23 to 24 percent of those muskets that actually fired.

At the Battle of Fontenoy (1745) five British battalions with a total strength of 2,500 men, less a few hundred men due to French artillery fire, let loose a volley at 30 yards 
against an attacking force of five French battalions. The British volley caused 600 casualties to the French. This would mean that the British muskets were hitting with an effective rate of 25 percent.

At the Battle of Minden (1759) Hughes estimates that the effectiveness of musketry by both British and French was less than two percent per volley. In this battle the French and British engaged at much longer ranges, 100 to 150 yards. At the Battle of Albuera (1811) a French divisional column attacked the British position. The British muskets averaged a two-percent effectiveness rating at that battle at a range of 100 to 150 yards. However, at the same battle on the French left flank, the average effectiveness was about 5-1/2 percent per volley for both sides. Hughes concluded that at Albuera the actual effectiveness dropped off rapidly with range between 30 and 200 yards. He also stated that smoke on the battlefield often obscured the aim of the shooters, which would lower the effectiveness dramatically. Hughes also concluded that the infantry of the first half of the 18th century are better trained than those of the later 18th and early 19th centuries. If true, then one would expect higher musket effectiveness for the earlier period.

Based on the above historical incidences, war game rules should take incorporate a range attenuation factor. Range attenuation simulates the effectiveness of the smoothbore musket in battle. 

The first volley bonus has already been discussed. However, the effectiveness of infantry musketry is also affected by training, discipline, morale, and local conditions (smoke, cover, etc.).

At the Battle of the Plains of Abraham, in 1759, when British and colonial troops broke the power of France in North America, outside Quebec, this was how it was done.

The British force had landed in boats and scaled the bluffs up to the Plains of Abraham under cover of darkness. At dawn their 4,500 troops were drawn up in a line, two ranks deep and 1 km long, facing the walls of Quebec.
The French defenders also had about 4,500 men, but they had more militia and Native allies, and fewer Regulars than the British.

The French advanced towards the British lines from Quebec, and started firing from about 120 meters out. The British stood (and fell) silent in their ranks until the French had approached to 40 meters. Then they fired their rolling volleys, which stopped the French advance in its tracks and then sent them hurtling backwards.

