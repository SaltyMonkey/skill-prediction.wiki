## Basic Details

* Blazing Thrust is a skill composed with three different skill applications, these which can be:
```js
* First Cast(Unchained)| Slow
* First Cast(Chained)  | Fast
* Second Cast          | Faster
```

* Blazing Thrust Can Cancel and Chain from everything.
* No skill other than itself can chain from it(I know, i'll explain).

***

## If no skill can chain from Blazing Thrust how are there actual apparent chains then?

Any cast of Blazing Thrust will apply a hidden buff for **4 seconds**(and delayed by approx. 30ms) but **only if the buff already doesn't exist.**

This basically means that if you do a First Cast, wait 2 seconds and then do a Second Cast with the buff still active, it won't be reapplied(this is important because it can mess what you may follow up with). Had you waited for the buff to run out and you'll have reapplied it on the Second Cast. 

Now onto *why* this hidden buff is important. It will do the following:

* Make **`[Overhanded Strike, Ultimate Overhanded Strike, Eviscerate, Measured Slice and Decimate/Punishing Blow]`** apply their own chaining versions and **cancel any skill other than themselves**.
* Expire after **1 second** once the Blazing thrust that casted it has ended(or even before because the 4 seconds natural duration has ended).

Essentially, chains such as:

***`BT -> Pun. Blow -> MS`, `BT -> MS -> Evis.`, `BT -> Unsheathe -> Pun. Blow(with enough aspd)`*** and more are possible, or so for as long as the buff is still active. These and any from the modified skills are probably the most useful but remember, **these skills will chain from everything(except from themselves, k).**

Or not chain at all because the buff expired so be mindful of the timer when using Blazing Thrust iterations since as explained above the buff won't be reapplied if it already exists.

***

## Unsheathe charging speed

Blazing Thrust first casts apply a hidden buff for **4 seconds**(and delayed by approx. 30ms) that increases Unsheathe charging speed by **40%**. The second cast, instead, removes the previous buff if present and applies another for the same duration that increases Unsheathe charging speed by **60%**.

***

## UOHS -> UOHS

Now here's some BHS retardation level. As before said, the hidden buff generated from Blazing Thrust in theory won't let OHS or UOHS chain from itself, this is not a valid chain.

But what if i told you, that when you're in ICB and casting UOHS **you're not in fact casting UOHS but OHS** which the server then turns into **UOHS**, yea.

***`UOHS -> UOHS...`*** Simply is a valid chain when modified by the hidden buff because the server tries to match what the client queries with **(OHS)**, with the skill that it's being casted at the moment **(UOHS)** and sees it as a valid. From this point of view it's totally correct and it's the only pseudo exception to the rule.

***

## Final notes

* The last presented chain has an odd behaviour where it may cancel itself but not in fact chain which can mess with timings and Dps, i'm not aware of what causes it but adding a tiny delay somewhere between ***`BT -> UOHS -> UOHS`*** seems to avoid from that happening with the second UOHS(or maybe my ping sucks). 
* A third UOHS is as well possible but it's very likely that one will cast unchained despite still having BT's hidden buff, perhaps it needs precise timing.
* Blazing Thrust(And Unsheathe) can cancel skills at **any given time** which lets you for example, trigger glyphs from Eviscerate without putting the skill in Cooldown or as mechanism to 'raw' cast the first cast chained version.