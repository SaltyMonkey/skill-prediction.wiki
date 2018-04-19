## Basic Details

* Blazing Thrust is a skill composed as 3 different skill applications, these which can be:
```js
* First Cast(Unchained)| Slow
* First Cast(Chained)  | Fast
* Second Cast          | Faster
```

* Blazing Thrust Can Cancel and Chain from everything.
* No skill other than itself can chain from it(I know, i'll explain).

***

## If no skill can chain from Blazing Thrust how are there actual apparent chains then?

Any cast of Blazing Thrust will apply a hidden buff for **4 seconds**(and with approx. a 30ms delay) but **only if the buff already doesn't exist.**

This basically means that if you do a First Cast, wait a little and then do a Second Cast with the buff still active it won't be reapplied(this is important because it can mess what you may follow up with), had you waited a little more you'll have the buff again after the Second Cast. 

Now onto *why* this hidden buff is important. It will do the following:

* Make **`[Overhanded Strike, Ultimate Overhanded Strike, Eviscerate, Measured Slice and Decimate/Punishing Blow]`** apply their own chaining versions and **cancelling any skill other than themselves**.
* Expire after **1 second** once the Blazing thrust that casted it has ended(or even before because the 4 seconds natural duration has ended).

This essentially means that chains such as:

***`BT -> Pun. Blow -> MS`, `BT -> MS -> Evis.`, `BT -> Unsheathe -> Pun. Blow(with enough aspd)`*** and more are possible, or so for as long as the buff is still active. These and any from the modified skills are probably the most useful but remember, **these skills will chain from everything(except from themselves, k).**

Or not chain at all because the buff expired so be mindful of the timer when using Blazing Thrust iterations since as explained above the buff won't be reapplied if it already exists.

***

## UOHS -> UOHS -> UOHS

Now here's some BHS retardation level. As before said, the hidden buff generated from Blazing Thrust in theory won't let OHS or UOHS chain from itself, this is not a valid chain.

But what if i told you that when you're in ICB and casting UOHS **you're not in fact casting UOHS but OHS** which the server then turns into **UOHS**, yea.

***`UOHS -> UOHS -> UOHS...`*** Simply is a valid chain when modified by the hidden buff because the server tries to match what the client queries with **(OHS)**, with the skill that it's being casted at the moment **(UOHS)** and sees it as a valid. From this point of view it's totally correct and it's the only pseudo exception to the rule.