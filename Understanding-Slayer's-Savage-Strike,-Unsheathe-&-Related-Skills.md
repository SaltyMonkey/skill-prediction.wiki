## Basic Details

* Savage Strike is a skill composed with three different skill applications, these which can be:
```js
* First Cast(Unchained)| Slow (This cast will be replaced by the fast version once we get awk2 or later on, idr)
* First Cast(Chained)  | Fast

* Second Cast          | Faster
```

* Savage Strike can cancel and chain from everything.
* **`[Overhanded Strike, Ultimate Overhanded Strike, Eviscerate, Measured Slice and Punishing Blow]`** chain from it while also getting modified if the right conditions are met.

***

## Hidden properties on Savage Strike

Any end animation of Savage Strike will apply a hidden buff for **1 second** but **only if the buff already doesn't exist.**

This buff will make **`[Overhanded Strike, Ultimate Overhanded Strike, Eviscerate, Measured Slice and Punishing Blow]`** fast cast regardless of if they're chained or not and **cancel any skill other than themselves**.

Essentially, chains such as:

***`BT -> Pun. Blow -> MS`, `BT -> MS -> Evis.`, `BT -> MS -> OHS`*** and more are possible, or so for as long as the buff is still active. These and any from the modified skills are probably the most useful ones.

*Note:* Currently in Ktera **`[Heart Thrust, Whirlwind and Knockdown Strike]`** get as well modified by this buff(and chain from SS).

***

## Unsheathe charging speed

* Unsheathe doesn't scale with aspd(It will do with Awk2).
* Savage Strike first cast applies a hidden buff for **4 seconds** that increases Unsheathe charging speed by **40%**. The second cast, instead, removes the previous buff if present and applies another for the same duration that increases Unsheathe charging speed by **60%**.

## UOHS -> UOHS

Now here's some BHS retardation level. As before said, the hidden buff generated from Savage Strike in theory won't let OHS or UOHS chain from itself, this is not a valid chain.

But what if i told you, that when you're in ICB and casting UOHS **you're not in fact casting UOHS but OHS** which the server then turns into **UOHS**, yea.

***`UOHS -> UOHS...`*** Simply is a valid chain when modified by the hidden buff because the server tries to match what the client queries with **(OHS)**, with the skill that it's being casted at the moment **(UOHS)** and sees it as a valid(*This is really just a guess, don't take it for granted*). From this point of view it's totally correct and it's the only pseudo exception to the rule(this may also clearly be a bug too, btw).

***

## Final notes

* The last presented chain has an odd behaviour where it may cancel itself but not fast cast if triggered way too early, adding a tiny delay somewhere between ***`UOHS -> UOHS`*** seems to avoid from that happening with the second UOHS.
* The time before UOHS can be chained into UOHS doesn't scale with attack speed and uses an odd number for it. This makes it slightly less effective that thought but should still prove to be a gain on DPS when UOHS hits the hardest.
* UOHS -> UOHS -> UOHS is as well posible but it requires precise timing.
* Savage Strike(And Unsheathe) can cancel skills at **any given time** which lets you for example, trigger glyphs from Eviscerate without putting the skill in Cooldown and/or as mechanism to 'raw' fast cast.