_Currently, Dynamic Placeholders are available only in Custom AI Commands. However, I plan to gradually add support in other places as well._

# Dynamic Placeholders

![Dynamic Placeholders](https://images.spr.so/cdn-cgi/imagedelivery/j42No7y-dcokJuNgXeA0ig/08fe0064-894e-4c68-9a95-921d85749582/Frame_10-2/w=64,quality=90,fit=scale-down)

Raycast-g4f implements dynamic placeholders to closely match Raycast AI, enabling portability.

The supported placeholders are:

<table><tbody><tr><td><p><span><strong>Name</strong></span></p></td><td><p><span><strong>Placeholder</strong></span></p></td><td><p><span><strong>Description</strong></span></p></td></tr><tr><td><p><span>Clipboard Text</span></p></td><td><p><span><code>{clipboard}</code></span></p></td><td><p><span>Inserts your last copied text. The placeholder will be removed from the snippet when you use it if you have not copied any text recently.</span></p></td></tr><tr><td><p><span>Snippets</span></p></td><td><p><span><code>{snippet name="…"}</code></span></p></td><td><p><span>Inserts the content of the referenced snippet. <em>Only snippets which aren’t referencing other snippets can be inserted.</em></span></p></td></tr><tr><td><p><span>Cursor Position<span><span id=""><span><span id="e7dea4af-a45c-4b4f-9a13-f0ea706422e3"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>1</mn></msup></mrow><annotation encoding="application/x-tex">^1</annotation></semantics></math></span></span></span></span></span></p></td><td><p><span><code>{cursor}</code></span></p></td><td><p><span>Moves cursor to the position when pasted directly into an app or injected. Please note that a snippet can contain only one placeholder of this type.</span></p></td></tr><tr><td><p><span>Date<span><span id=""><span><span id="a2f7f65d-7f24-466d-a8f0-d8868ee32a2d"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>1</mn></msup></mrow><annotation encoding="application/x-tex">^1</annotation></semantics></math></span></span></span></span><span><span id=""><span><span id="520cd882-51a3-45aa-baba-1601634d8978"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>3</mn></msup></mrow><annotation encoding="application/x-tex">^3</annotation></semantics></math></span></span></span></span></span></p></td><td><p><span><code>{date}</code></span></p></td><td><p><span>Inserts only the current date like 1 Jun 2022.</span></p></td></tr><tr><td><p><span>Time<span><span id=""><span><span id="0450143c-411f-4cd0-b212-80c199a20d5b"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>1</mn></msup></mrow><annotation encoding="application/x-tex">^1</annotation></semantics></math></span></span></span></span><span><span id=""><span><span id="af5c08d5-9dd6-425f-b9d6-5f69f5ff399d"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>3</mn></msup></mrow><annotation encoding="application/x-tex">^3</annotation></semantics></math></span></span></span></span></span></p></td><td><p><span><code>{time}</code></span></p></td><td><p><span>Inserts only the current time like 3:05 pm.</span></p></td></tr><tr><td><p><span>Date &amp; Time<span><span id=""><span><span id="d8ad3a2e-3c79-4a54-abb1-23768bde0b64"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>1</mn></msup></mrow><annotation encoding="application/x-tex">^1</annotation></semantics></math></span></span></span></span><span><span id=""><span><span id="da7d34fa-842c-420b-acb5-982b236f5251"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>3</mn></msup></mrow><annotation encoding="application/x-tex">^3</annotation></semantics></math></span></span></span></span></span></p></td><td><p><span><code>{datetime}</code></span></p></td><td><p><span>Inserts both date and time like 1 Jun 2022 at 6:45 pm.</span></p></td></tr><tr><td><p><span>Weekday<span><span id=""><span><span id="beaee652-0e88-4247-ae1d-521245263795"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>1</mn></msup></mrow><annotation encoding="application/x-tex">^1</annotation></semantics></math></span></span></span></span><span><span id=""><span><span id="d1931499-ab0c-4a58-af1c-78fb7e7bedbf"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>3</mn></msup></mrow><annotation encoding="application/x-tex">^3</annotation></semantics></math></span></span></span></span></span></p></td><td><p><span><code>{day}</code></span></p></td><td><p><span>Inserts the day of the week like Monday.</span></p></td></tr><tr><td><p><span>UUID<span><span id=""><span><span id="5e125d6a-61bf-48e6-9e7c-b788801402b6"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>1</mn></msup></mrow><annotation encoding="application/x-tex">^1</annotation></semantics></math></span></span></span></span><span><span id=""><span><span id="d10e0662-544b-4d27-8bce-fb1e469eda2b"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>3</mn></msup></mrow><annotation encoding="application/x-tex">^3</annotation></semantics></math></span></span></span></span></span></p></td><td><p><span><code>{uuid}</code></span></p></td><td><p><span>Inserts a universally unique value, such as “E621E1F8-C36C-495A-93FC-0C247A3E6E5F”.</span></p></td></tr><tr><td><p><span>Selected Text<span><span id=""><span><span id="392b6a43-b3b7-462f-be8b-cd93643ca072"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>2</mn></msup></mrow><annotation encoding="application/x-tex">^2</annotation></semantics></math></span></span></span></span></span></p></td><td><p><span><code>{selection}</code></span></p></td><td><p><span>Inserts the selected text from the frontmost application. In the context of the <code>AI Chat</code>, the previous message will be inserted instead.</span></p></td></tr><tr><td><p><span>Argument</span></p></td><td><p><span><code>{argument}</code></span></p></td><td><p><span>Add an input in the search bar. The placeholder will be replaced by the argument’s value. <em>You can add a maximum of 3 different arguments.</em></span></p></td></tr><tr><td><p><span>Focused Browser Tab<span><span id=""><span><span id="20a5b9f1-2dad-4b74-9f9a-86a7fa155473"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>2</mn></msup></mrow><annotation encoding="application/x-tex">^2</annotation></semantics></math></span></span></span></span><span><span id=""><span><span id="a4e39e86-2933-4511-9f06-b43aba8992d0"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mrow></mrow><mn>4</mn></msup></mrow><annotation encoding="application/x-tex">^4</annotation></semantics></math></span></span></span></span></span></p></td><td><p><span><code>{browser-tab}</code></span></p></td><td><p><span>Inserts the content of the focused browser tab.</span></p></td></tr></tbody></table>

$^1$ _Only available in Snippets_ $^2$ _Only available in AI Commands_ _$^3$_ _Only available in Quicklinks_ $^4$ _Only available when the_ _[Browser Extension](https://raycast.com/browser-extension)_ _is installed_

### Modifiers

Using modifiers, you can change the value of a dynamic placeholder using the `{clipboard | uppercase}` syntax. It works on all placeholders.

There are four different modifiers:

-   `uppercase` → transforms `Foo` into `FOO`.
-   `lowercase` → transforms `Foo` into `foo`.
-   `trim` → transforms `Foo Bar` into `Foo Bar`. It removes the white spaces at the beginning and the end of the value.
-   `percent-encode` → transforms `Foo Bar` into `Foo%20Bar`. It replaces [special characters](https://developer.mozilla.org/en-US/docs/Glossary/Percent-encoding) with their percent-encoded equivalent.
-   `json-stringify` → transforms `Foo "Bar"` into `"Foo \"Bar\""`. It makes sure that the value can be used as a JSON string.

You can specify multiple modifiers in a row: `{clipboard | trim | uppercase}`.

Depending on where the dynamic placeholder is used (eg. Snippet, AI Commands, or Quicklinks), Raycast might apply some default formatting the its value:

-   Quicklinks → All special characters are percent-encoded as this is ensure that the link stays valid
-   AI Commands → The placeholders are wrapped with `"""` to make sure the AI understand third delimitation

If you do not want this default formatting to apply to a placeholder, you can use the special `raw` modifier (eg. `{clipboard | raw}`).

### Date & Time offset

By default, if you use a date/time placeholder, its value will be set to the current date/time when you insert the snippet. To display a different date/time, you can do offsets using modifiers like `+2d`, `-3M` etc. This will change the value from the current date/time to the defined offset.

A modifier is made up of 3 components,

-   it begins with a “plus” or “minus” symbol, to denote the direction of the offset from the current date/time
-   the symbol is followed by a number
-   at the end we have a single letter representing the unit of the offset. You can use “m” for minutes, “h” for hours, “d” for days, “M” for months and “y” for years.

ℹ️

Please note that a small “m” is used for minutes and a capital “M” is used for months. All units are case sensitive.

You should use spaces inside the braces to separate the modifier from the keyword. Also, you can add multiple modifiers in a single placeholder each separated by a single space.

For example, you can write placeholders like the following

-   `{date offset="+2y +5M"}`
-   `{time offset="+3h +30m"}`
-   `{day offset=-3d}`
-   `{datetime offset=+1h}`

ℹ️

Please note that there should not be any space after the symbol. For example, `**{date offset="+ 2d"}**` is not a valid placeholder.

As you can see in the below image, whenever you enter a proper placeholder, the curly braces will turn blue to indicate it. If your keyword or modifier is different from what is described above, you will see the braces remain in the same text color.

![image](https://images.spr.so/cdn-cgi/imagedelivery/j42No7y-dcokJuNgXeA0ig/662f7f8e-c6dc-473d-8478-38e5f689f44b/CleanShot_2022-06-01_at_12.27.572x/w=3840,quality=90,fit=scale-down)

### Custom Date Formats

The format of the date/time placeholders depends on your system preference. You can see samples of the format on the right side of each placeholder when inserting.

![image](https://images.spr.so/cdn-cgi/imagedelivery/j42No7y-dcokJuNgXeA0ig/b7d33595-eb5f-4b40-bbc2-d4f23cb8017b/CleanShot_2022-06-01_at_15.05.292x/w=3840,quality=90,fit=scale-down)

Apart from the four system defined date placeholders, you can create date placeholders in your preferred format by creating a placeholder like `{date format="yyyy-MM-dd"}`.

Here are some more examples of date placeholders with custom formats and their expected output.

<table><tbody><tr><td><p><span><strong>Placeholder</strong></span></p></td><td><p><span><strong>Output</strong></span></p></td></tr><tr><td><p><span><code>{date format="EEEE, MMM d, yyyy"}</code></span></p></td><td><p><span>Wednesday, Jun 15, 2022</span></p></td></tr><tr><td><p><span><code>{date format="MM/dd/yyyy"}</code></span></p></td><td><p><span>06/15/2022</span></p></td></tr><tr><td><p><span><code>{date format="MM-dd-yyyy HH:mm"}</code></span></p></td><td><p><span>06-15-2022 13:44</span></p></td></tr><tr><td><p><span><code>{date format="MMM d, h:mm a"}</code></span></p></td><td><p><span>Jun 15, 1:44 PM</span></p></td></tr><tr><td><p><span><code>{date format="MMMM yyyy"}</code></span></p></td><td><p><span>June 2022</span></p></td></tr><tr><td><p><span><code>{date format="MMM d, yyyy"}</code></span></p></td><td><p><span>Jun 15, 2022</span></p></td></tr><tr><td><p><span><code>{date format="E, d MMM yyyy HH:mm:ss Z"}</code></span></p></td><td><p><span>Wed, 15 Jun 2022 13:44:39 +0000</span></p></td></tr><tr><td><p><span><code>{date format="yyyy-MM-dd'T'HH:mm:ssZ"}</code></span></p></td><td><p><span>2022-06-15T13:44:39+0000</span></p></td></tr><tr><td><p><span><code>{date format="dd.MM.yy"}</code></span></p></td><td><p><span>15.06.22</span></p></td></tr><tr><td><p><span><code>{date format="HH:mm:ss.SSS"}</code></span></p></td><td><p><span>13:44:39.945</span></p></td></tr></tbody></table>

Points to Note:

-   You can mix date modifiers with custom date formats like `{date format="yyyy-MM-dd" offset="+3M -5d"}`
-   All characters inside the double quotes which you use to represent the custom format are **case sensitive**
-   You can add text which is not part of the date format using single quote. For example, you can write `{date format="h:mm 'on the eve of' MMMM d"}` which refers to _**8:30 on the eve of June 5**_.

[Reference for supported alphabets in custom date format](https://manual.raycast.com/snippets/reference-for-supported-alphabets-in-custom-date-format)

### Argument Name

By default, every time you use an `{argument}` placeholder, a new input will be shown in the search bar (up to 3).

In order to reuse an argument placeholder, you have to give them a name: `{argument name="tone"}`, `{argument name="email"}`, etc.. When two argument placeholders have the same name, they will be replaced by the same value.

### Argument Default Value

By default, an argument is required and you won’t be able to run the AI Command before entering a value.

You can specify a default value for the argument in order to make it optional: `{argument default="happy"}`, `{argument name="sport" default="skiing"}`, etc..

### Argument Options

You can specify some predefined options to choose from: `{argument name="tone" options="happy, sad, professional"}`.

### Clipboard Offset

By default, `{clipboard}` will insert your last copied text. If you want to insert an older copied text, you can do so with `{clipboard offset=1}` which will insert the second to last copied text, `{clipboard offset=2}` for the 3rd latest, and so on.

### Browser Tab Format

By default, the content of the tab will be transformed as Markdown. However there are some cases where this isn’t the type of content you are looking for and in such cases, you can specify the format of the inserted content.

There are 3 different formats available:

-   `{browser-tab format="markdown"}` - _default_
-   `{browser-tab format="text"}` - the entire text content of the tab without any styling
-   `{browser-tab format="html"}` - the entire html content of the tab

### Browser Tab Selector

You can specify a CSS selector to precisely get the content you want with `{browser-tab selector="a.author.text-bold"}`. This enables you to create highly specific commands for certain websites.