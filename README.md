# Karuta DS – English Remake of DS Shigureden

This patch changes the Japanese Nintendo DS game *Touch de Tanoshimu Hyakunin
Isshu: DS Shigureden* (タッチで楽しむ百人一首 DS時雨殿) into **Karuta DS**, an
English version of the game.

The game teaches the *Hyakunin Isshu*, a collection of 100 Japanese poems, and
the card game that people play with them (*karuta*). A reader says the first
part of a poem. You touch the card with the second part before your opponent
does. In the original game, you must know Japanese to play. In Karuta DS, you
can learn the poems and play in English.

## Download

Download the xdelta patch from the [Releases](../../releases/latest) page.

## What you need

- The xdelta patch from this page.
- Your own copy of the original Japanese ROM. We do not supply the ROM. Do not
  ask us for it.
- An xdelta patcher, for example [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
  (in a web browser) or Delta Patcher (Windows, macOS, Linux).

This is not an IPS patch. The IPS format does not support a file of this size.

The patch operates only with this ROM:

| Property | Value |
| --- | --- |
| Size | 67,108,864 bytes (64 MB, not trimmed) |
| Game code | `AIXJ` |
| CRC32 | `B533766C` |
| SHA-1 | `05130ea0ea3b721bdd772b6876fd7276adfccc0a` |

## Apply the patch

1. Make a copy of your ROM. Keep the original file.
2. Open the xdelta patcher.
3. Select the copy of the ROM.
4. Select the xdelta patch.
5. Apply the patch.
6. Make sure that the patched ROM has these values:

   | Property | Value |
   | --- | --- |
   | Size | 56,437,352 bytes |
   | CRC32 | `405B051C` |
   | SHA-1 | `baf46f17fc2a42feda9023d325b8801818a8a311` |

If the values are different, your ROM is not the correct version. Use a ROM
that has the values in the first table.

## What is different from the Japanese game

- **Poems:** the reader and the cards use the English translation by Peter
  MacMillan. The painted poet cards keep their Japanese text, with the reading
  in Latin letters (romaji) next to it.
- **Voices:** the reader and the announcer speak English. We made these voices
  on a computer with a text-to-speech model (Qwen3-TTS). The opponents keep
  their original Japanese voices, with English subtitles.
- **Memory Tricks:** the Japanese lessons used Japanese wordplay. They now have
  100 new picture cards. Each card connects one word of the first part of a
  poem to one word of the second part.
- **Kyoto Guide:** the guide is in English: 413 sights, 320 people, the seasonal
  events, the quiz and the maps.
- **Layout:** almost all text and buttons are horizontal.

## Play the game

1. Use a Nintendo DS emulator, or a flash cart in a console.
2. Start a new game. We did not test save files from the Japanese game.
3. If the poems are new to you, start with the lessons. They teach some poems
   at a time.

## Status

This is version 0.9.1. All game modes are in English. We did not play all of the
modes from start to end, so errors are possible.

If you find an error or a Japanese text, open an
[issue](../../issues). Add a screenshot and tell us where it occurs.

## Multiplayer (Download Play)

Only one player needs the patched game. But the other consoles must be
modified, for example with FlashMe. A console that is not modified stops on the
white Nintendo screen, because our patch changes the program that the game
sends.

We did not test a full match between two consoles. If you play one, tell us the
result.

## Known limits

- The Kyoto Guide is from 2006. Some of its information can be out of date.
- Some small texts can stay in Japanese. Tell us if you find one.

## Our tools

We made our own tools for this translation. They extract the text and the
graphics from the ROM, change the layout of the screens, and put the English
text, pictures and voices into the game. We do not publish these tools.

If you want to use our tools for a translation of your own, contact us. Open
an [issue](../../issues) on this repository.

## Credits

- English translation of the poems: Peter MacMillan, *One Hundred Poets, One
  Poem Each*
- Source of the poem texts (English and romaji): the r/chihayafuru wiki
- Memory Tricks drawings: [Soco-st](https://soco-st.com) and
  [Loose Drawing](https://loosedrawing.com)
- Lettering: Zen Old Mincho, Klee One and Yuji Boku (SIL Open Font License)
- Voices of the reader and the announcer: Qwen3-TTS

You can also see these credits in the game. Open the Kyoto Guide, select By
Name, then N, then Nintendo.

## Legal

This is a fan translation. Nintendo does not support this project, and we have
no connection with Nintendo. *DS Shigureden* is © 2006 Nintendo. The English
poems are © Peter MacMillan.

The patch is free. Do not sell it, and do not sell a patched ROM.

The patch does not contain the game. You must have your own copy of the game.
