# GXT File Format

The Manhunt 2 GXT file format is almost the same as for Manhunt (2003) and Grand Theft Auto III (2001). The differences are a text display duration field addition to TKEY Entry, and a 12 bytes long TDAT Entry Name instead of 8 for PC and Wii platforms.

```c
#include <stdint.h>

#ifdef PLATFORM_PC_WII
    #define TDAT_ENTRY_NAME_LEN 12  // For PC and Wii.
#else
    #define TDAT_ENTRY_NAME_LEN 8   // For PSP and PS2.
#endif

#pragma pack(push, 1)
typedef struct {
    uint32_t tdatOffset;         // Offset to the corresponding TDAT entry (relative to the start of the string array in the TDAT block).
    char tdatEntryName[TDAT_ENTRY_NAME_LEN];  // Name of the TDAT entry (8 or 12 bytes depending on platform).
    uint32_t displayDurationMs;  // Time the text is displayed in milliseconds.
} TKEYEntry;

// The entire GXT file structure in Manhunt 2
typedef struct {
    // TKEY block: Contains metadata for accessing the text strings in TDAT
    char tkeyFourCC[4];      // Should be "TKEY" (FourCC identifier for the TKEY block).
    uint32_t tkeyBlockSize;  // Size of the TKEY block (excluding the FourCC and this field).
    TKEYEntry *tkeyEntries;  // Array of TKEY entries. Number of entries = tkeyBlockSize / sizeof(TKEYEntry).

    // TDAT block: Contains the actual text strings
    char tdatFourCC[4];      // Should be "TDAT" (FourCC identifier for the TDAT block).
    uint32_t tdatBlockSize;  // Size of the TDAT block (excluding the FourCC and this field).
    uint16_t *tdatStrings;   // Array of wide characters (16 bits). Each string is null-terminated (0x0000).
} Manhunt2GXTFile;
#pragma pack(pop)
```

## Endianness

The format is big-endian for the Wii and little-endian for other platforms (PC, PSP, PS2).

## String Encoding

Manhunt 2 uses a custom charset encoding defined in FONT.DAT file. See [font-dat.md](font-dat.md).

## GXT Tokens

Similar to [GTA's Tokens](https://gtamods.com/wiki/GXT#Tokens), you can format text using tokens by enclosing special strings within tilde (\~) characters.

### Gamepad Buttons

| Token | Button |
|-------|--------|
| \~cross\~ | ✕ |
| \~circle\~ | ○ |
| \~triangle\~ | △ |
| \~square\~ | □ |
| \~up\~ | ↑ |
| \~down\~ | ↓ |
| \~left\~ | ← |
| \~right\~ | → |

### Commercial Symbols

| Token | Symbol | Description |
|-------|--------|-------------|
| \~TM\~ | ™ | Trademark |
| \~(C)\~ | © | Copyright |
| \~(R)\~ | ® | Registered |

### Colors

To change text color, use the format: \~**color**\~TEXT\~colour\~

Available colors:

|Token | Hex Code | Token | Hex Code | Token | Hex Code | Token | Hex Code |
|---|---|---|---|---|---|---|---|
| blue | #3C4B68 | blue2 | #0000C0 | blue3 | #000080 | blue4 | #000040 |
| cyan | #00FFFF | cyan2 | #00C0C0 | cyan3 | #008080 | cyan4 | #004040 |
| green | #345E24 | green2 | #00C000 | green3 | #008000 | green4 | #004000 |
| grey | #C8C8C8 | grey2 | #969696 | grey3 | #646464 | grey4 | #323232 |
| magenta | #FF00FF | magenta2 | #C000C0 | magenta3 | #800080 | magenta4 | #400040 |
| orange | #7A451E | orange2 | #E06000 | orange3 | #C04000 | orange4 | #A02000 |
| red | #75271A | red2 | #FF0000 | red3 | #800000 | red4 | #400000 |
| yellow | #7B6D32 | yellow2 | #C0C000 | yellow3 | #808000 | yellow4 | #404000 |
| white | #800000 | black | #000000 |  |  |  |  |

### Potentially Unused Color Tokens

The following tokens are referenced in the SETTINGS.TXT file of the PSP game version but may not be in active use:

#### Pickup Color
Format: \~**pickup**\~TEXT\~colour_pickup\~

| Token | Hex Code |
| ---- | --- |
| pickup | #2A541A |

#### Location Colors
Format: \~**location**\~TEXT\~colour_location\~

| Token | Hex Code |
| ---- | --- |
| location | #32415E |
| location2 | #B650A2 |
| location3 | #00FFFF |
| location4 | #00FFE1 |

#### Person Colors
Format: \~**person**\~TEXT\~colour_person\~ (Note: The SETTINGS.TXT file refers as "colour_persion", which may be a typo)

| Token | Hex Code |
| --- | --- |
| person | #32415E |
| person2 | #B650A2 |
| person3 | #00FFE1 |
| person4 | #00FFE1 |

### Miscellaneous Tokens

| Token | Description |
|-------|-------------|
| \~LF\~ | Possible line feed character |
| \~nl\~ or \~NL\~ | Inserts a new line when used between text (e.g., "This is a\~nl\~Manhunt.") |
| \~nbsp\~ | Non-breaking space (e.g., Manhunt\~nbsp\~2) |

## Tools for Editing GXT Files

1. [Manhunt Toolkit](https://github.com/Sor3nt/manhunt-toolkit) by Sor3nt
    * Supports all versions, written in PHP
2. [Manhunt 2 GXT Tool](https://github.com/santiago046/mh2-gxttool) by santiago046 (me)
    * Supports PSP, PS2 and PC, written in Python
3. [Manhunt 2 GXT Editor](https://romhackers.org/utilitarios/jogos-especificos/manhunt-2-gxt-editor/) by Caws
    * Supports PSP, PS2 and Wii, Windows Executable
4. [Manhunt 2 GXT Tool \[PC\]](https://zenhax.com/viewtopic.php?p=36590#p36590) by Delutto
    * Supports only PC version, Windows Executable
    * [Wayback Machine link](https://web.archive.org/web/20220310001657/https://zenhax.com/viewtopic.php?p=36590)
