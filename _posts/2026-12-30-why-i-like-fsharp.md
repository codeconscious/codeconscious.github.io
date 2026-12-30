# Why I Like F#

I'm interested in hearing what programming languages engineers like. I think we all have different ways of thinking about and approaching code, and this comes across in the languages that we're attracted to. I think arguing about the *best* language is pointless, but hearing preferences is interesting.

For better or for worse, we're possibly moving toward a future where humans are not deeply involved in the coding process. Given that, it's easily arguable that humans' programming language preferences matter less than ever. But as I've mentioned before, even if I leverage AI, programming is still fun and interesting, and I don't intend to stop doing it personally.

Currently, my go-to language is F#. I never expected it would supplant C#, my former favorite language, but it has.

As mentioned in [my previous post in this series](/2026/12/07/why-i-do-fp.html), since I already knew .NET and C# before becoming curious about functional programming (FP) and F# was already installed as a part of .NET, F# was the natural language with which to start learning FP. As a .NET language, it's also open-source, cross-platform, and has full access to the large .NET ecosystem.

I think it might be interesting to share samples of code I've written that I've liked and that demonstrate some of F#'s features. This won't be exhaustive, and I won't dig much into the details. (Incidentally, I'm sure all of the code can be improved. I'm still learning.)


## "monad" CE for error-handling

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
1. Cleaner syntax than C#: fewer parentheses and brackets, no semicolons, no need to label types thanks to type inference, and no need for null checks.
2. The `monad` [computation expression](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/computation-expressions) (CE) from the excellent [F#+ library](https://github.com/fsprojects/FSharpPlus/) which automatically short-circuits at the first error `Result` elegantly without requiring peppering the code with conditionals.


## "applicative" CE for validation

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
3. Reverse [function composition](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/functions/#function-composition) (`not << isValidAudioFmt`) to create a new function.
4. I named the `comma化` using a Japanese character. (I know, I know—I just did it for fun.)


## Active Patterns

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
2. The `function` keyword indicates [pattern matching function syntax](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/match-expressions), which allows elision of the explicit parameter in pattern matching.


## JSON type provider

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

## Function Composition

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

You might or might not like this style of coding—and that's fine! At the least, I hope this breakneck tour was a bit interesting.

As mentioned, some examples leverage [F#+](https://github.com/fsprojects/FSharpPlus/), which enables writing more FP-style code in F#. (You can think of it writing Haskell-style code.) However, it's completely optional (and I'm reasonably confident most people don't use it). Personally, though, I've found it very helpful for FP study and applying some of the concepts I've [learned in Haskell](/2026/06/20/haskell.html), and I find it a joy to use, so I've added it to all of of my .NET solutions.

That said, one of F#'s strengths as an FP-first language is that it's multi-paradigm and allows you to only use FP as much as you want. It's possible to write in more OOP style, as F# has [classes](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/classes), [interfaces](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/interfaces), [methods](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/members/methods), etc.

Bonus: If you're interested but Microsoft is a non-starter for you, check out [OCaml](https://ocaml.org/), the language that largely inspired F#. They are quite similar, so if you know one, you already know a lot of the other. They each have their own extras, though. (For example, while F# has CEs, OCaml has [polymorphic variants](https://ocaml.org/manual/5.5/polyvariant.html) and [GADTs](https://ocaml.org/manual/5.5/gadts-tutorial.html).)

Thanks for reading!


## Resources

1. [F# documentation](https://learn.microsoft.com/en-us/dotnet/fsharp/)
2. [F Sharp (programming language)](https://en.wikipedia.org/wiki/F_Sharp_(programming_language)) (Wikipedia)
1. [Learn F# in *y* minutes](https://learnxinyminutes.com/fsharp/)
1. [F# for Fun and Profit](https://fsharpforfunandprofit.com/)
1. [Worse is better: C# versus F#](https://blog.ploeh.dk/2026/09/08/worse-is-better-c-versus-f/) (Mark Seemann)
