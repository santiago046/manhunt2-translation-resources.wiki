# Font Data File Format

The font.dat (Font Data) or font_rus.dat (PC Russian version) file from Manhunt 2 defines available fonts and their corresponding characters.

```c
#include <stdint.h>

#pragma pack(push, 1)
struct FontData {
    char magic[6];          // File identifier: "<FONT>"
    uint32_t charCount;     // Total number of characters in the font (highest CharMatrix.index + 1)
    uint32_t minChar;       // Lowest character code (always 0)
    uint32_t fontID;        // Font identifier:
                            //   0 = t16plus (debug)
                            //   1 = font2
                            //   2 = font1
    uint32_t matrixCount;   // Number of character matrices
    uint32_t fontHeightPx;  // Font height in pixels (not used by the game)
    float fontHeight;       // Normalized font height
                            // To normalize:
                            //   fontHeight = fontHeight / smallestTextureDimension / 2
                            // To denormalize:
                            //   fontHeight = fontHeight * 2 * smallestTextureDimension

    int32_t *charMap;       // Maps character codes to corresponding indices (size: charCount + 1)
                            // Value -1 (0xFFFFFFFF as unsigned) means the character is not present in the texture

    struct CharMatrix {     // Stores texture coordinates and size for each character
        uint32_t index;     // Character index in the texture atlas
        float width;        // Normalized width of the character
                            // To normalize:   width = (charWidth / 2) / textureWidth
                            // To denormalize: charWidth = width * 2 * textureWidth

        // Normalized character coordinates in font texture
        // x1, y1, x2, y2: left edge, top edge, right edge, bottom edge
        // To normalize:
        //   x = x / textureWidth, y = y / textureHeight
        // To denormalize:
        //   x = x * textureWidth, y = y * textureHeight
        float x1, y1, x2, y2;
    } *charMatrices;        // Array of character matrices (size: matrixCount)
} Font[3];                  // Array of 3 font data entries for different fonts (debug, font2, font1)
#pragma pack(pop)
```

## Notes

The format is big-endian for the Wii and little-endian for other platforms (PC, PSP, PS2).

## Additional Resources

For more context and implementation details, refer to the following links:
- https://github.com/Sor3nt/manhunt-toolkit/issues/31
- [Sor3nt/manhunt-toolkit/Application/App/Service/Archive/Font.php](https://github.com/Sor3nt/manhunt-toolkit/blob/master/Application/App/Service/Archive/Font.php)
