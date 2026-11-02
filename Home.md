Hello! Using MusicDisplay is simple, alongside getting information for music registered by the mod and customizing drawing.

# AddMusic
**Example:** `musicDisplay.Call("AddMusic", musicSlot, displayName, author, modName)`

AddMusic takes one of three overloads, all of which always either return `null` or throw:

---

`"AddMusic", short id, LocalizedText name, LocalizedText author, LocalizedText subTitle`

Adds an entry for the given music slot with the given track name, author and subtitle. Subtitle is usually used for mod names, such as the standard format

```
"Track Name"
by Author
Mod Name
```

The ID *must* be a short!

---

`"AddMusic", short id, LocalizedText name, LocalizedText author, LocalizedText subTitle, Func<bool> displayCondition`

Behaves like the overload above, but additionally allows more control over when the display should show with the displayCondition func.

---

`"AddMusic", short id, LocalizedText name, LocalizedText author, LocalizedText subTitle, Func<bool> displayCondition, Color[] colors`

Behaves like the overload above, but additionally takes a 4-element Color array for each text item. 

In order, these are the colors for the: Main text (Song name), Author name, Subtitle, and Now Playing text. You may pass an array of less than four colors, which will fill the remaining options will their default colors. For example, `[Color.Green]` would set the main text to green, and the rest would be unchanged.

You can skip the displayCondition by passing `null`.

# GetMusicText
**Example:** `musicDisplay.Call("GetMusicText", musicSlot)`

Signature: `MusicText GetMusicText("GetMusicText", short musicSlot)`

GetMusicText takes one overload, shown above, and returns the MusicText struct for the given music slot, if any. If there is no such struct, return the MusicText for Unknown Music (which is shown when a song is not recognized).

# GetMusicInfo
**Example:** `musicDisplay.Call("GetMusicInfo", musicSlot)`

Signature: `object[] GetMusicInfo("GetMusicInfo", short musicSlot)`

GetMusicInfo takes one overload, shown above, and returns an `object[]` of the MusicText struct's information, in this order:

`LocalizedText text.MainText, LocalizedText text.Author, LocalizedText text.Subtitle, Func<bool> text.ShouldDisplay`

If no display is registered for the slot, this will return the info for the Unknown Music track.

# TryGetMusicInfo
**Example:** `musicDisplay.Call("GetMusicInfo", musicSlot)`

Signature: `(bool, object[], string) TryGetMusicInfo("TryGetMusicInfo", short musicSlot)`

TryGetMusicInfo takes one overload, shown above, and returns an `(bool, object[], string)` which contains the following:

`bool success`: if there was data for the given music slot (excluding 0 - no music)

`object[] info`: the data for the music at the given slot, in the same order as GetMusicInfo - or null if failed

`string message`: if there was an error, the error that occurred - or ""

# AddPreDraw
**Example:** `musicDisplay.Call("AddPreDraw", SpecialDraw, new short[] { MusicLoader.GetMusicSlot("MyMusic") })

Signature: `bool AddPreDraw("AddPreDraw", PreDisplay display, short[] musicIds)`

AddPreDraw takes two parameters - the display hook and the included music ids - and calls that pre-display hook for the ids. The PreDisplay delegate signature is:

```cs
bool PreDisplay(ref string nowText, ref string title, ref string author, ref string sub, ref float baseScale, Color[] colors, ref float delta, 
    float defaultMaxDelta, ref float x, ref float y, ref Vector2 originMod, ref float baseAlpha, float? alwaysOn);
```

In order, this is:

`ref string nowText`: Mutable "Now playing:" text.

`ref string title`: Mutable title of the song (such as "Overworld Day") text.

`ref string author`: Mutable author (such as "by Scott Lloyd Shelly") text.

`ref string sub`: Mutable subtitle (usually the mod that the music originates from, or Terraria) text.

`ref float baseScale`: The base scaling value of the music display.

`Color[] colors`: The colors of the now, title, author and sub texts in that order.

`ref float delta`: Erroneously mutable delta seconds since the display has been started, max 8. Mutating this value does nothing and doesn't persist.

`float defaultMaxDelta`: The default maximum delta seconds, 8.

`ref float x`: Mutable x position of the display, adjusted to fit the user's configured position.

`ref float y`: Mutable y position of the display, adjusted to fit the user's configured position.

`ref Vector2 originMod`: Mutable origin of the UI. For example, setting this to `(0, 0.5f)`, would left-align it, and `(0.5f, 1)` would center it on the bottom.

`ref float baseAlpha`: Mutable opacity modifier for the whole display. By default, this is determined by a piecewise function that fades the display in, pauses, then fades out depending on `delta`.

`float? alwaysOn`: The "Always On Opacity", if any. If null, there is none; use `baseAlpha`. If not null, then the display is set to always on, and always at a specific opacity - the value is that opacity.

This method will always return `true`, unless it throws.

# HasMusic
**Example:** `musicDisplay.Call("HasMusic", musicSlot)`

Signature: `bool HasMusic("HasMusic", short musicId)`

Whether the slot `musicId` has information associated with it.

# Example

For Spirit Reforged, and various other projects, I've simplified the code for this to one line per track:

```cs
// given "display", the Mod for MusicDisplay
LocalizedText modName = Language.GetText("Mods.SpiritReforged.MusicDisplay.ModName");

void AddMusic(string name)
{
	LocalizedText author = Language.GetText("Mods.SpiritReforged.MusicDisplay." + name + ".Author");
	LocalizedText displayName = Language.GetText("Mods.SpiritReforged.MusicDisplay." + name + ".DisplayName");
	display.Call("AddMusic", (short)MusicLoader.GetMusicSlot(SpiritReforgedMod.Instance, "Assets/Music/" + name), displayName, author, modName);
}

AddMusic("Duststorm");
AddMusic("Savanna");
```

This makes it trivial to add in music tracks without having to repeat code.