Welcome to the NodeJS_ST7920 wiki!

### Field Summary
[__RW](#__RW) : Read/write mode

[__RS](#__RS) : Instruction/data mode

[__IBASIC](#__IBASIC) : Basic instruction set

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
<a name="__RS">__RS</a>
* INSTRUCTIONS: 0
* DATA: 1
<a name="__IBASIC">__IBASIC</a>
* DISPLAY_CLEAR: 0x01
* RETURN_HOME: 0x02
* ENTRY_MODE: 0x04
* DISPLAY_CONTROL: 0x08
* CD_SHIFT_CONTROL: 0x10
* FUNCTION_SET: 0x20
* CGRAM_ADDRESS: 0x40
* DDRAM_ADDRESS: 0x80
