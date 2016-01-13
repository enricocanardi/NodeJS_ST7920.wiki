Welcome to the NodeJS_ST7920 wiki!

### Field Summary
[__RW](#__RW) : Read/write mode

[__RS](#__RS) : Instruction/data mode

[__IBASIC](#__IBASIC) : Basic instruction set

[__IEXT](#__IEXT) : Extended instruction set

[__OPTIONS](#__OPTIONS) : Instruction options

[__TEXT_ROWS](#__TEXT_ROWS) : Row addresses

### Constructor Summary
[ST7920(config)](#ST7920_1) : Creates an instance of the ST7920 driver

### Method Summary
[initText()](#initText) : Initialize the display in text mode

[initGFX()](#initGFX) : Initialize the display in graphic mode

[clearGFX(pattern)](#clearGFX) : Clears the display in graphic mode

[printText(x, y, text)](#printText) : Print text

[loadGIF(fileName)](#loadGIF) : Print GIF image

### Field Detail
<a name="__RW">**__RW**</a>
* **WRITE**: write mode enabled
* **READ**: read mode enabled

<a name="__RS">**__RS**</a>
* **INSTRUCTIONS**: the next code is an instruction
* **DATA**: the next code is a data

<a name="__IBASIC">****__IBASIC****</a>
* **DISPLAY_CLEAR**: Fill DDRAM with "20H" and set DDRAM address counter (AC) to "00H". 
* **RETURN_HOME**: Set DDRAM address counter (AC) to "00H", and put cursor to origin; the content of DDRAM are not changed.
* **ENTRY_MODE**: Set cursor position and display shift when doing write or read operation.
* **DISPLAY_CONTROL**: Enable/disable display, cursor and cursor blink.
* **CD_SHIFT_CONTROL**: Cursor position and display shift control; the content of DDRAM are not changed.
* **FUNCTION_SET**: Basic function, see [__OPTIONS](#__OPTIONS).
* **CGRAM_ADDRESS**: Set CGRAM address to address counter (AC).
* **DDRAM_ADDRESS**: Set DDRAM address to address counter (AC).

<a name="__IEXT">**__IEXT**</a>
* **STANDBY**: Enter standby mode, any other instruction can terminate.
* **VERT_SCROLL**: Enable vertical scroll position.
* **REVERSE**: Select 1 out of 4 line (in DDRAM) and decide whether to reverse the display by toggling this instruction.
* **SCROLL_ADDRESS**: Set the address of vertical scroll.
* **GDRAM_ADDRESS**: Set GDRAM address to address counter (AC).

<a name="__OPTIONS">**__OPTIONS**</a>
* **DIR_RIGHT**: 0x02,
* **BLINK_ON**: 0x01,
* **CURSOR_ON**: 0x02,
* **DISPLAY_ON**: 0x04,
* **MOVE_CUR_LEFT**: 0x00,
* **MOVE_CUR_RIGHT**: 0x04,
* **MOVE_DISPLAY_LEFT**: 0x08,
* **MOVE_DISPLAY_RIGHT**: 0x0C,
* **MODE_8BIT**: 0x10,
* **MODE_4BIT**: 0x00,
* **EXTENDED_INSTRUCTIONS**: 0x04,
* **BASIC_INSTRUCTIONS**: 0x00,
* **VSCROLL**: 0x01,
* **CGRAM**: 0x00,
* **REVERSE_ROW1**: 0x00,
* **REVERSE_ROW2**: 0x01,
* **REVERSE_ROW3**: 0x02,
* **REVERSE_ROW4**: 0x03,
* **GFX_ON**: 0x02,
* **GFX_OFF**: 0x00

<a name="__TEXT_ROWS">**__TEXT_ROWS**</a>
* **0x00**, // first row
* **0x10**, // second row
* **0x08**, // third row
* **0x18** // forth row

### Constructor Detail
<a name="ST7920_1">**ST7920(config)**</a>

```
var lcd = new ST7920({
  sclk: 15, // the controller sclk (clock) pin, "E" on Digole 12864ZW 
  sid: 14, // the controller sid (data) pin, "R/W" on Digole 12864ZW
  rst: 18 // the controller reset pin, "RST" on Digole 12864ZW
});
```

### Method Detail

<a name="initText">**initText()**</a>
To be called before to print test. Emits ([events](https://www.npmjs.com/package/events)) "initText" at the end of the process.

<a name="initGFX">**initGFX()**</a>
To be called before graphical operations. Emits ([events](https://www.npmjs.com/package/events)) "initGFX" at the end of the process.

<a name="clearGFX">**clearGFX(pattern)**</a>
Fills the display with _pattern_ (0x00 to 0xFF)

<a name="printText">**printText(x, y, text)**</a>
Basic print text function _x_ is the column, _y_ the row and _text_ is the text to be printed.

```
lcd.on('initText',function() {
  lcd.printText(0, 0, "First Row");
  lcd.printText(1, 1, "Second Row");
  lcd.printText(2, 2, "Third Row");
  lcd.printText(3, 3, "Fourth Row");
});
lcd.initText();
```

<a name="loadGIF">**loadGIF(fileName)**</a>
Print the _filename_ GIF to the display. Actually the origin is fixed to 0,0.