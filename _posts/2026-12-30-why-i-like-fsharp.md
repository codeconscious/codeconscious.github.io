# Why I Like F#

## Prelude

I like hearing about programmer's preferred languages. We all have different ways of thinking about and approaching code, and this comes across in the languages that we're attracted to. I think arguing about the *best* language is pointless, but hearing individual preferences is interesting.

For better or for worse, we might be moving toward a future where humans are not deeply involved in the coding process. Given that, it's arguable that humans' programming language preferences matter less than ever. But as I've mentioned before, even if I leverage AI, programming itself is still fun and interesting, and I don't intend to completely stop doing it personally. Also, I'm interested in potential benefits of using FP languages with LLMs as well.

## About This Post

> I still cant believe I actually liked a microsoft product but #fsharp is genuinely great and builds on what ocaml does really well. [Seen [on BlueSky](https://bsky.app/profile/ixxafel.bsky.social/post/3n63bmeiet22n)]

Currently, my go-to language is F#.

As mentioned in [my previous post in this series](/2026/12/07/why-i-do-fp.html), since I already knew .NET and C# before becoming curious about functional programming (FP) and F# was already installed as a part of .NET, F# was the natural language to try out. As a .NET language, it's also open-source, cross-platform, and has full access to the large .NET ecosystem. It also [supports scripting and has a REPL](https://learn.microsoft.com/en-us/dotnet/fsharp/tools/fsharp-interactive/), which makes experimentation easier.

So, I thought it might be interesting to share samples of code I've written that demonstrate some of F#'s features and style that I like. This won't be anywhere near exhaustive, and I won't dig much into the details, but it could be a decent quick introduction to the language. (Incidentally, I'm sure all of the code can be improved in various ways. I'm not claiming it's *good* code...)

To be clear, my goal here is to share code that I wrote, like, and learned from, and to briefly introduce F# since it's a niche language, but I'm not necessarily trying to convince anyone to actually use F#. Still, I'll include some general resources at the end just in case, as I do think it's worth at least a look at some of its ideas whether you use it or not, especially if you're unfamiliar with FP languages. Some features I mention might not be F#-specific but are still included since they are part of F#.

Also, some examples leverage [the F#+ library](https://github.com/fsprojects/FSharpPlus/), which enables writing more FP-style code than you would see in pure F#. (I suppose you can consider it like writing more Haskell-like code in F#.) However, it's use is completely optional, and I'm reasonably confident most people don't use it. Personally, though, I've found it very helpful for FP study and applying some of the concepts I've [learned in Haskell](/2026/06/20/haskell.html), and I find it a joy to use, so I've been adding it to all of of my .NET solutions.

Lastly, if you're interested in what you see but Microsoft is a non-starter for you, check out [OCaml](https://ocaml.org/), the language that largely inspired F#. They are quite similar, so if you know one, you already know a lot of the other. They each have their own extras, though. (For example, while F# has CEs, OCaml has [polymorphic variants](https://ocaml.org/manual/5.5/polyvariant.html), [GADTs](https://ocaml.org/manual/5.5/gadts-tutorial.html), and very fast compiler.) I might write about it too if I get more experience with it.


Okay, let's get started already!

## Code Samples

### "monad" CE for error-handling

```fsharp
let private run args : Result<unit, CommandError> =
    monad {
        let! (settingsFile, tagLibFile) = validate args

        let readToJson file = File.readText' file |!! FileReadError >>= lmap Json Ok
        let! settings = readToJson settingsFile >>= parseToSettings
        let! libTags  = readToJson tagLibFile   >>= parseToTags

        printSummary settings

        let! duplicates =
           libTags
           |-  printCount "Total file count:    "
           |>  discardExcluded settings.ExclusionPatterns
           |-- printCount "Filtered file count: "
           |>> findDuplicates settings
           |-- printDuplicates

        return! savePlaylist settings duplicates
    }
```

(Source: [src/AudioTagTools.DuplicateFinder/Library.fs](https://github.com/codeconscious/audio-tag-tools/blob/e0053f1e3c4cedaddff761efdc9b92d49071a09f/src/AudioTagTools.DuplicateFinder/Library.fs#L13-L32) in [AudioTagTools](https://github.com/codeconscious/audio-tag-tools))

I arguably went a bit overboard with the custom operators, but I love the way this code looks and reads. Of course, it requires some FP knowledge to understand, but I still think it's quite clear beyond that.

Some highlights:
1. Clean syntax: fewer parentheses and brackets, no semicolons, no need to label types thanks to type inference, and no need for null checks.
2. The `monad` [computation expression](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/computation-expressions) (CE) from F#+ used with the `Result` monad, which automatically short-circuits at the first error elegantly without requiring manually peppering the code with conditionals.
3. The `lmap` function also comes from F#+, and `lmap Json Ok` is equivalent to `(Json >> Ok)`, which itself is [function composition](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/functions/#function-composition). I decided to try out `lmap` as result of a brief investigation into profunctors.


### "applicative" CE for validation

```fsharp
module SettingsValidation =

   // Implementation details elided to save space.

    let run =
        let audioFormats = settings.AudioFormats
        let supportedFormats = $"Supported formats: {String.comma化 supportedAudioFormats}"

        applicative {
            let! () = checkWorkingDir settings.WorkingDirectory
            and! () = checkMoveToDir settings.MoveToDirectory
            and! () =
                check
                    (settings.AudioQuality > audioQualityLimit)
                    "Audio quality must be in the range 10 (lowest quality) and 0 (highest quality)."
            and! () =
                let nf = settings.NormalizationForm
                let supportedNFs = String.comma化 supportedNormalizationForms
                check
                    (not <| List.contains' nf supportedNormalizationForms)
                    $"\"{nf}\" is an invalid Unicode normalization form. Supported forms: {supportedNFs}."
            and! () =
                check
                    (List.isEmpty audioFormats)
                    $"No audio formats were provided. {supportedFormats}."
            and! () =
                check
                    (List.exists (not << isValidAudioFmt) audioFormats)
                    $"Unsupported audio format(s) found in \"{String.comma化 audioFormats}\". {supportedFormats}."

            return settings
        }

    match run with
    | Success validSettings -> Ok validSettings
    | Failure errors        -> Error (String.concatNL errors)
```

(Source: [src/CCVTAC.Main/Settings/Settings.fs](https://github.com/codeconscious/ccvtac/blob/f1d60cf34172e1f6701f1c23b29b0f0469114cb7/src/CCVTAC.Main/Settings/Settings.fs#L172-L199) from [CCVTAC](https://github.com/codeconscious/ccvtac))

Some highlights:
1. In contrast to the `monad` CE above, the `applicative` CE (again, from F#+) collects and returns *all* errors uncovered during validation in a list.
2. Comprehensive [pattern matching](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/pattern-matching) on the validation result.
3. `not << isValidAudioFmt` is reverse function composition for legibility.
4. I named the `comma化` using a Japanese character. (I know, I know—just having some fun.)


### Active Patterns

```fsharp
let isExcluded tags =
    let (|ArtistTitlePair|ArtistOnly|TitleOnly|Invalid|) (pattern: ExclusionPattern) =
        match pattern.Artist, pattern.Title with
        | Some a, Some t -> ArtistTitlePair (a, t)
        | Some a, None   -> ArtistOnly a
        | None,   Some t -> TitleOnly t
        | _ -> Invalid

    // Other functions elided.

    let checkIfExcluded = function
        | ArtistTitlePair (a, t) -> containsArtist a && titleStartsWith t
        | ArtistOnly a           -> containsArtist a
        | TitleOnly  t           -> titleStartsWith t
        | Invalid                -> false

    exclusionPatterns |> Array.exists checkIfExcluded
```

(Source: [src/AudioTagTools.DuplicateFinder/Tags.fs](https://github.com/codeconscious/audio-tag-tools/blob/e0053f1e3c4cedaddff761efdc9b92d49071a09f/src/AudioTagTools.DuplicateFinder/Tags.fs#L30-L52) in [AudioTagTools](https://github.com/codeconscious/audio-tag-tools))

Highlights:
1. I used an [active pattern](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/active-patterns) to make the pattern matching read more cleanly. This was hardly necessary here, but it was good practice.
2. The `function` keyword indicates [pattern matching function syntax](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/match-expressions), which allows elision of the explicit parameter in pattern matching. (I'm not sure why it's named `function`, though...)


### JSON type provider

```fsharp
[<Literal>]
let settingsSample = """
{
    "playlist": {
        "saveDirectory": "path",
        "pathSearchFor": "path",
        "pathReplaceWith": "path"
    },
    "exclusionPatterns": [
        {
            "artist": "artist"
        },
        {
            "title": "title"
        },
        {
            "artist": "artist",
            "title": "title"
        }
    ],
    "equivalentArtists": [
        ["artistName", "equivalentArtistName"]
    ],
    "artistReplacementPatterns": [
        "text"
    ],
    "titleReplacementPatterns": [
        "text"
    ]
}
"""

type SettingsProvider = JsonProvider<settingsSample>
type Settings = SettingsProvider.Root
```

(Source: [src/AudioTagTools.DuplicateFinder/Settings.fs](https://github.com/codeconscious/audio-tag-tools/blob/e0053f1e3c4cedaddff761efdc9b92d49071a09f/src/AudioTagTools.DuplicateFinder/Settings.fs#L7-L40) in [AudioTagTools](https://github.com/codeconscious/audio-tag-tools))

Highlight: This shows a [type provider](https://learn.microsoft.com/en-us/dotnet/fsharp/tutorials/type-providers/). Specifically, this [JSON type provider](https://fsprojects.github.io/FSharp.Data/library/JsonProvider.html) allowed me to declare a JSON sample that's used as a template to read JSON files of the same layout with static typing (e.g., `settings.ArtistReplacementPatterns` as a properly typed string array). I wrote about this feature last year in "[Learning F# Type Providers via Audio Tag Tools](/2025/06/29/audio-tag-tools.html)."

### Function Composition

```fsharp
let scrubText patterns =
    Rgx.scrubMatches patterns
    >> String.stripWhiteSpace
    >> String.stripPunctuation
    >> String.stripDiacritics
```

(Source: [src/AudioTagTools.DuplicateFinder/Tags.fs](https://github.com/codeconscious/audio-tag-tools/blob/e0053f1e3c4cedaddff761efdc9b92d49071a09f/src/AudioTagTools.DuplicateFinder/Tags.fs#L65-L69) in AudioTagTools)

Another simple function composition example in which I combine four functions into one.


## Final Words

You might or might not like this style of coding—and that's fine! At the least, perhaps this breakneck tour was a bit interesting. I didn't include more standard entries like [options](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/options), [results](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/results), or [the pipeline operator](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/functions/#pipelines), all of which can be found in other languages too.

One of F#'s strengths as an FP-first language is that it remains multi-paradigm and allows you to only use FP as much as you want. It's possible to [write OOP F#](https://fsharpforfunandprofit.com/series/object-oriented-programming-in-fsharp/) since it supports [classes](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/classes), [interfaces](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/interfaces), [methods](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/members/methods), etc., and has [interop with C#](https://zetcode.com/fsharp/csharp-interop/). I still have a lot to learn about it myself. I haven't used [units of measure](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/units-of-measure) or [Fable](https://fable.io/docs/index.html) (for targeting other languages), for example.

I might write more about other languages on my radar someday too, such as Haskell, OCaml, Rust, etc.

Thanks for reading!


## Resources

1. [F# documentation](https://learn.microsoft.com/en-us/dotnet/fsharp/)
1. [F Sharp (programming language)](https://en.wikipedia.org/wiki/F_Sharp_(programming_language)) (Wikipedia)
1. [Learn F# in *y* minutes](https://learnxinyminutes.com/fsharp/)
1. [F# by example](https://camilotk.github.io/fsharp-by-example/)
1. [Try F#](https://try.fsharp.org/)
1. [F# for Fun and Profit](https://fsharpforfunandprofit.com/)
1. [Worse is better: C# versus F#](https://blog.ploeh.dk/2026/09/08/worse-is-better-c-versus-f/) (Mark Seemann)
1. [F# and C# interop](https://zetcode.com/fsharp/csharp-interop/) (ZetCode)
