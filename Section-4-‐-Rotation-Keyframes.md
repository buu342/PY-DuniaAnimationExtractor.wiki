The first 4 bytes of this section actually contain two 2-byte values. I haven't quite figured out their use yet, so I will ignore them for the time being.

After that, you have a 4-byte float value which I'll call the "magic float value".

### Offsets to the rotation data

After the first 8 bytes of this section, you have the first 4-byte offset value. This offset value will point to the start of the first rotation data. Every subsequent 4 bytes contain the offset value for the next set of rotation data.

Using the following formula:
```
((((int)(magicfloat*ANIMLENGTH)) >> 3)*4) + 8
```

You can calculate the offset (from the start of this section) to the last offset value. There is one more 4-byte value after this, which gives you the size of this entire section (not including the zero byte padding). 

To find out the size of each rotation data section, you simply subtract an offset value by its next largest. 

### The rotation data itself
This is my homework. I am still translating the code that handles this part of the file, so I'm not sure yet how the rotation data is stored.