# Welcome!
Chances are you're looking at this because you're interested in making Cross Mod Compatibility with your character/mod with this mod. If you're not, that's fine. This will still serve as a decent guide to Mod Interops and how to use them. If you just randomly stumbled onto this page, and are not a mod developer then feel free to click off.

***

## Mod Interops
Mod Interops are something new added to BaseLib to allow Cross Mod compatibility to be made much easier. Unlike in Slay the Spire 1, C# does not take kindly to non-existent methods in code. They allow you to find a method if they exist, and call that method while also allowing you to run fallback code (Which will often just be nothing).

You can find all the relevant info to [Mod Interops here](https://alchyr.github.io/BaseLib-Wiki/docs/utilities/mod-interop.html), but I will be going over the basics here.

Mod Interops are easy!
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
public static class OtherModInterop {

}
```

Now, to be able to call `Foo`, all we need to do is put in a method name with the same name and arguments.
```c#
[ModInterop("OtherModId", "OtherMod.Namespace.MyClass")]
public static class OtherModInterop {
   public static void Foo(int a) // the variable name can be changed, the important parts are the type & order 
   {
      // You can and should leave this empty. Any code put in here will always run, even if the other mod is loaded.
   }
}
```

Now, when we call this method in our own code, if the Mod is loaded, the code will run `DoThings();`. If the method isn't, it won't. 

There's a lot more complexity and nuance you can achieve (look at the baselib wiki for that), but this is the basic structure of what occurs for Ancient Awakened's compat methods. 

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
public static class OtherModInterop {
   public static string Foo(int a) 
   {
      return "MyString";
   }
}
```

The return statement will only return what you put in if the mod isn't loaded. Therefore, this allows for a quick check of a mod's presence without requiring any extra code by simply utilizing a default return value that wouldn't normally be present. You can even do this for fields that you aren't using. For example:
```c#
[ModInterop("OtherModId", "OtherMod.Namespace.MyClass")]
public static class OtherModInterop {
   public static string Bar { get; set; } = null; // Since the string isn't nullable, a null value would mean that the mod isn't loaded (or it's poorly programmed).
}
```