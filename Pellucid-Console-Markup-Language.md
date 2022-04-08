## What is Pellucid Console Markup Language (PCML)

PCML is designed to help simplify the process of embedding colored or formatted text within the messages that you print to the console. You can enable the use of PCML globally via the configuration file, or manually use the `Evands.Pellucid.Terminal.Formatting.Markup.ConsoleMarkup.ToAnsiFromColorMarkup` `string` extension method to parse the formatting tags.

### Globally Enabling PCML

```csharp
Evands.Pellucid.Options.Instance.EnableMarkup = true;
```

### Using PCML via Provided Extension Method

```csharp
using Evands.Pellucid.Terminal.Formatting.Markup

public void Example()
{
  CrestronConsole.PrintLine("[:bi]This is a line that is both bolded and italicized.[:/all]".ToAnsiFromConsoleMarkup());
}
```

### Format Markup Tags

Note that not all of the tags that are listed here may be compatible with a given terminal. If you desire to use one of these tags, it is best to test to ensure it will render as expected in the terminal of choice for your project.

The general format of a markup declaration is `[:{/}tag{ }{/}{tag}]`.

1. `[:` - Opening bracket and colon. This open the markup declaration.
2. `{/}` - Optional closing flag. A single declaration can close one tag and open another, as long as the two tags do not conflict.
3. `tag` - A declaration _must_ have at least one tag.
4. `{ }` - Optional space. Tags within declarations can optionally be separated by a space.
5. `{/}{tag}` - Declarations can contain additional opening/closing tags.
6. `]` - A closing bracket terminates the markup declaration.

An entire markup declaration may look something like: `[:cf:lr biu]`. This indicates to use light red for the foreground color and bold, italicize, and underline the content.

> WARNING! If you do not close a tag then your terminal will continue to render text using that tag, regardless of where that tag originates from.

#### General Formatting

|Tag|Description|
|--|--|
|`b`|Bolds the text.|
|`i`|Italicizes the text.|
|`u`|Underlines the text.|
|`sb`|Makes the text blink slowly.|
|`rv`|Reverses the text coloring. Usually means the foreground/background colors are swapped.|
|`st`|Adds a strike-through to the text.|
|`fr`|Frames the text. Exclusive of encircle.|
|`en`|Encircles the text. Exclusive of frame.|
|`ov`|Overlines the text.|

#### Color Formatting

Color formatting is slightly more complex, as it requires specifying whether you are providing a color for the foreground or the background. Color format tags are specified as `cf|b:{bright|light|b|l}namedColor|rgbColor`

1. `c` - Indicates the tag is a color tag.
2. `f|b` - Must provide _either_ `f` _or_ `b` where `f == foreground` and `b == background`.
3. `{bright|light|b|l} - Can optionally specify `bright`, `light`, `b`, or `l` to specify the bright/light variant of a named color. These labels all apply the _same_ modifier, so you can pick the one that is easiest for you to use/remember.
4. `namedColor|rgbColor` - The named color specifier, as detailed in the table below, _or_ an RGB color declaration.

##### Named Colors

|Name|Description|
|--|--|
|`k` or `black`|The console's black color.|
|`r` or `red`|The console's red color.|
|`g` or `green`|The console's green color.|
|`y` or `yellow`|The console's yellow color.|
|`b` or `blue`|The console's blue color.|
|`m` or `magenta`|The console's magenta color.|
|`c` or `cyan`|The console's cyan color.|
|`w` or `white`|The console's white color.|

##### RGB Color Format

Specifying an RGB color format is as easy as providing 3 comma separated values for `Red, Green, Blue` where each color value supports `0-255`.

`220,220,220` for a light grey, or `176,114,53` for a brown color, for example.

##### Further Complete Color Examples

* `[:cf:r]` - Foreground red
* `[:cf:lg]` - Foreground light/bright green
* `[:cb:yellow]` - Background yellow
* `[:cb:255,255,255 cf:0,0,0]` - Background true black, foreground true white.

#### Special Tags

|Tag|Description|
|--|--|
|`/all`|Must include the `/`. This tag indicates to close/terminate all currently open format tags. If this is present in a declaration this is the _only_ tag that will be processed. Due to this, you should always use this in the manner: `[:/all]`.|
|`{/}hc`|Hides or shows the cursor. Like `/all` this _must_ be used by itself, as it cannot be combined with other ANSI formatting specifiers. Specify `[:hc]` to hide the cursor and `[:/hc]` to show the cursor. This can be helpful for long-running console commands where you want to hide the cursor so the user doesn't feel like they can type. _If you hide the cursor, ensure that you will **always** be able to show the cursor!_ If your code may result in an exception, ensure to catch any and print the show cursor tag to ensure the user's terminal cursor isn't lost forever!|## 

