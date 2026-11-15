## Welcome!
Chances are you're looking at this because you're interested in making **Cross Mod Compatibility** with your character/mod with this mod. 

If you're not, that's fine! This will still serve as a decent guide to **Mod Interops** and how to use them. 

If you just randomly stumbled onto this page, and are not a mod developer then feel free to click off.

***

# Mod Interops
Mod Interops are something new added to BaseLib to allow Cross Mod compatibility to be made much easier. Unlike in Slay the Spire 1, C# does not take kindly to non-existent methods in code. They allow you to find a method if they exist, and call that method while also allowing you to run fallback code (Which will often just be nothing).

You can find all the relevant info to [Mod Interops here](https://alchyr.github.io/BaseLib-Wiki/docs/utilities/mod-interop.html), but I will be going over the basics here.

***

### Mod Interops are easy!
For example, we have method `Foo` in `OtherMod.Namespace.MyClass`.
```c#
public void Foo(int i) 
{
   DoThings();
}
```



To make a Mod Interop for this method, we would need to create a new static class (ideally in its own directory). This would require using ModInterop as well as the Other Mod's ModId & the path to its class.
```c#
[ModInterop("OtherModId", "OtherMod.Namespace.MyClass")]
public static class OtherModInterop 
{
}
```



Now, to be able to call `Foo`, all we need to do is put in a method name with the same name and arguments.
```c#
[ModInterop("OtherModId", "OtherMod.Namespace.MyClass")]
public static class OtherModInterop 
{
   public static void Foo(int a) // the variable name can be changed, the important parts are the type & order 
   {
      // You can and should leave this empty. Any code put in here will always run, even if the other mod is loaded.
   }
}
```



Now, when we call this method in our own code, if the Mod is loaded, the code will run `DoThings();`. If the method isn't, it won't. 

There's a lot more complexity and nuance you can achieve (look at the baselib wiki for that), but this is the basic structure of what occurs for Ancient Awakened's compat methods. 


***

Now, there's one more quick thing to overview that is very handy is with non-void methods. Let's take a look at `Foo` again, but this time, make it return a `String`.
```c#
public string Foo(int i) 
{
   return DoThings();
}
```




Now, when making our Interop we can do this:
```c#
[ModInterop("OtherModId", "OtherMod.Namespace.MyClass")]
public static class OtherModInterop 
{
   public static string Foo(int a) 
   {
      return "MyString";
   }
}
```




The return statement will only return what you put in if the mod isn't loaded. Therefore, this allows for a quick check of a mod's presence without requiring any extra code by simply utilizing a default return value that wouldn't normally be present. 

You can even do this for fields that you aren't using. For example:
```c#
[ModInterop("OtherModId", "OtherMod.Namespace.MyClass")]
public static class OtherModInterop 
{
   public static string Bar { get; set; } = null; // Since the string isn't nullable, a null value would mean that the mod isn't loaded (or it's poorly programmed).
}
```

These are the all tricks we'll be using for Ancients Awakened compat... speaking of which. Let's get into it.

# Ancients Awakened Compatability

There will be three parts to this:
1. How to Use the Extension classes with Interops
2. How to Edit the VisualCardPool for Perfected Cards
3. How to Remove the Content when Ancients Awakened is not Loaded

*** 

## 1. Extension Classes
At the moment, Ancients Awakened contains two different Extension classes. For this example, we will use CustomPerfectedExtension.

Here's an example of an Interop static class for this Extension. This should ideally be its own class in its own directory.
```c#
[ModInterop("AncientsAwakened", "AncientsAwakened.AncientsAwakenedCode.CrossModCompatability.CustomPerfectedCardExtension")]
public static class AncientsAwakenedInterop 
{
   public static void AddPerfectedCardForCustomCharacters(this CardModel cardModel, CardModel originalCardModel)
   {
      // Since this is a void, this method can be empty.
   }

   public static CardPoolModel? PerfectedCardPool(CardPoolModel? optionalFallBack)
   {
      return optionalFallBack; // Alternatively, you could call ModelDb.CardPool<MyCharacterPool>() directly and just pass null whenever this is called.
   }
}
```

Now, you have two methods you can call, though we'll only be using the first for this section.

Now, all you need to do is create your Perfected Strike/Defend, then call the method in the Interop. No need to do any checks, since this will run a blank method if the mod isn't loaded.

Example:
```c#
public class MyPerfectedStrike : MyModCard
{
   public MyPerfectedStrike() : base(1, CardType.Attack, CardRarity.Token, TargetType.AnyEnemy)
   {
      this.AddPerfectedCardForCustomCharacters(ModelDb.Card<MyStrike>());
   }
}
```

This will set it up automatically if the mod is loaded, or do nothing if the mod isn't loaded. That's all that's required, since everything else is handled by the code in Ancients Awakened.

The way of handling Experimental cards are very similar. Check the summary of the method for more info if you need help.

***

## 2. Visual Card Pool

We'll be using the example from before, and be using the 2nd method.
```c#
[ModInterop("AncientsAwakened", "AncientsAwakened.AncientsAwakenedCode.CrossModCompatability.CustomPerfectedCardExtension")]
public static class AncientsAwakenedInterop 
{
   public static void AddPerfectedCardForCustomCharacters(this CardModel cardModel, CardModel originalCardModel)
   {
      // Since this is a void, this method can be empty.
   }

   public static CardPoolModel? PerfectedCardPool(CardPoolModel? optionalFallBack)
   {
      return optionalFallBack; // Alternatively, you could call ModelDb.CardPool<MyCharacterPool>() directly and just pass null whenever this is called.
   }
}
```

This will be very similar to how we registered the card in the first place, but a bit more direct.

```c#
public class MyPerfectedStrike : MyModCard
{
   public override CardPoolModel VisualCardPool => AncientsAwakenedInterop.PerfectedCardPool(Pool);
}
```

This will handle the VisualCardPool aspect, while defaulting back to the regular Pool if Ancients Awakened isn't loaded.

***

## 3. Unloading Cards
This section isn't handled through Interops, but you can use Interops to save a bit of time. Note that this does result a decent amount of effort, or the game will lag. Ideally, this will become obsolete once BaseLib adds a proper method.

This example is taken from The Sorceress, with some modifications
```c#
[HarmonyPatch]
public class CrossCompatCardPoolPatch
{
    [HarmonyPatch(typeof(CardPoolModel), "AllCards", MethodType.Getter)]
    public static class SorceressPoolPostfix
    {
        [HarmonyPostfix]
        public static void SorceressCardPoolPostfix(ref IEnumerable<CardModel> __result, CardPoolModel __instance)
        {
            if (__instance is not TokenCardPool && __instance is not EventCardPool)
                return;
        
            List<CardModel> list = __result.ToList();

            if (AncientsAwakenedInterop.PerfectedCardPool(null) == null) // Or whatever value it would return when the mod is not loaded.
            {
                list.RemoveAll(c => c is TheSorceressModAncientsAwakenedCard); // You can remove the cards manually, or just mark all the cards with some defining property.
            }
            __result = list;
        }
    }
}
```

Additionally, in your Character's CardPoolModel:
```c#
    public override IEnumerable<CardModel> AllCards
    {
        get
        {
            if (_allCards == null)
            {
                _allCards = this.GenerateAllCards();
                _allCards = ModHelper.ConcatModelsFromMods(this, _allCards).ToArray();

                if (AncientsAwakenedInterop.PerfectedCardPool(null) == null)
                {
                    _allCards = _allCards.Where(c => c is not TheSorceressModAncientsAwakenedCard).ToArray();
                }
            }
            return _allCards;
        }
    }
```
The second part is needed to reduce the lag whenever the game accesses your character's card pool.

These both serve to remove the Ancients Awakened cards when the mod isn't found, removing them from appearing in game and in the compendium.

The Interop is used as a quick way of identifying if the mod is loaded, without having to use `AccessTools` or some other method. Note this does result in some minor lag when used on a larger scale, and could likely be optimized. (If you find a way, contact me!)