# Font Data File Format

The font.dat (Font Data) or font_rus.dat (PC Russian version) file from Manhunt 2 defines available fonts and their corresponding characters. The file format is little-endian for all platforms except the Wii version, which uses big-endian.

```c
#include <stdint.h>

#pragma pack(push, 1)
struct FontData {
    char magic[6];          // File identifier: "<FONT>"
    uint32_t maxCharCode;   // Highest character code
    uint32_t minCharCode;   // Lowest character code (always 0)
    uint32_t fontID;        // Font identifier:
                            //   0 = t16plus (debug)
                            //   1 = font2
                            //   2 = font1
    uint32_t matrixCount;   // Number of character matrices/glyphs in the font
    uint32_t fontHeightPx;  // Font height in pixels (unused by the game)
    float fontHeight;       // Normalized font height
                            // To normalize:
                            //   fontHeight = (fontHeightPx / textureHeight) / ratio
                            // To denormalize:
                            //   fontHeightPx = fontHeight * ratio * textureHeight
                            // 
                            // Where ratio = 2 * (textureWidth / textureHeight).

    int32_t *charMap;       // Maps character codes to their corresponding position/index in the charMatrices array (size: maxCharCode + 1)
                            // Value -1 (0xFFFFFFFF as unsigned) means the character is not present in the texture

    struct CharMatrix {     // Stores texture coordinates and size for each character/glyph
        uint32_t code;      // Character code
        float width;        // Normalized width of the character
                            // To normalize:   width = (charWidthPx / 2) / textureWidth
                            // To denormalize: charWidthPx = width * 2 * textureWidth

        // Normalized character coordinates in font texture
        // (x1, y1): top-left conner
        // (x2, y2): bottom-right conner
        // To normalize:
        //   x = xPx / textureWidth
        //   y = yPx / textureHeight
        // To denormalize:
        //   xPx = x * textureWidth
        //   yPx = y * textureHeight
        float x1, y1, x2, y2;
    } *charMatrices;        // Array of character matrices (size: matrixCount)
} Font[3];                  // Array containing 3 fonts definition
#pragma pack(pop)
```

## Additional Resources

For more context and implementation details, refer to the following links:
- https://github.com/Sor3nt/manhunt-toolkit/issues/31
- [Sor3nt/manhunt-toolkit/Application/App/Service/Archive/Font.php](https://github.com/Sor3nt/manhunt-toolkit/blob/master/Application/App/Service/Archive/Font.php)
