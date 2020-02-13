SIPL has over 130 colors preloaded for your use.
SIPL provides the user with a simple solution for color selecting.

__Usage__

 create and object of type Color_Palette .
calling one of Color_Palette objects members will return a color.
for example: setting a pixel to a red color;

pixel test;

Color_Palette Colors;


test = Colors.Red;

now test has the RGB value of the color red.

Each Color_Palette object aside of all the colors contains a static arrays of int
each color has a serial number register in the array.
for example:

Black = 0;

White  = 1;

.
.
.

You can call a color from this array as well by using the serial number as array index.
for example:

pixel test;
Color_Palette Colors;

test = Colors.Color_Serial_Number[0];

as result test now has the value's of color black.
this array is useful when choosing random color's
or running through some colors in a loop. 



