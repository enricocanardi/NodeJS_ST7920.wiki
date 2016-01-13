Welcome to the NodeJS_ST7920 wiki!

### Field Summary
[__RW](#__RW) : Read/write mode

__RS : Instruction/data mode

__IBASIC : Basic instruction set

__IEXT : Extended instruction set

__OPTIONS : Instruction options

__TEXT_ROWS : Row addresses

### Constructor Summary
ST7920(config) : Creates an instance of the ST7920 driver

### Method Summary
initText() : Initialize the display in text mode

initGFX() : Initialize the display in graphic mode

clearGFX(pattern) : Clears the display in graphic mode

printText(x, y, text) : Print text

loadGIF(fileName) : Print GIF image

### Field Detail
<a name="__RW">__RW</a>
* WRITE: 0
* READ: 1
