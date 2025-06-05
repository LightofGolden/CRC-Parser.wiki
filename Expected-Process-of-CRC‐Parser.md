Expect input to be a .crc file like this:
```
__ This is a comment

__- 
This is
a multi-line comment
-__
songname=Test CRC
artist=?
illust=?
jacket=?
charter=its a test
difficulty=10
songbpm=120 - 180

bpm=120
{4/4}
1
[][][][]
[][][][]
[][][][]
[][][][]
2
[][][][]
[][][][]
[][][][]
[][][][]
3
[][][][]
[][][][]
[][][][]
[1][2][3][4]
4
[][][][]
[][][][]
[1][2][3][4]
[][][][]
5
[][][][]
[1][2][3][4]
[][][][]
[][][][]
6
[1][2][3][4]
[][][][]
[][][][]
[][][][]
7
[4][][][]
[3][][][]
[2][][][]
[1][][][]
8
[][4][][]
[][3][][]
[][2][][]
[][1][][]
9
[][][4][]
[][][3][]
[][][2][]
[][][1][]
10
[][][][4]
[][][][3]
[][][][2]
[][][][1]
11
[][][][]
[][][][]
[][][][]
[1HU2][][][]
12
[1HR2][][][]
[][][][]
[][][][]
[][][][]
13
[][][][1HD2]
[][][][]
[][][][]
[][][][]
14
[][][][]
[][][][]
[][][][]
[][][][1HL2]
15
[][][][]
[3HR2][][][]
[][][][]
[1HR4][][][]

{3/4}
16
[][][][]
[3][][][]
[][2][][]
[1][][][]
17
[ ][ ][ ][ ]
[ ][ ][ ][3]
[ ][ ][2][ ]
[ ][ ][ ][1]
18
[][2][][]
[][][2][]
[][1][3][]
[1][][][3]

bpm=180
{4/4}
19
[][][][]
[][][][]
[][][][]
[1][2][3][4]
20
[][][][]
[][][][]
[1][2][3][4]
[][][][]
21
[][][][]
[1][2][3][4]
[][][][]
[][][][]
22
[1][2][3][4]
[][][][]
[][][][]
[][][][]
23
[4][][][]
[3][][][]
[2][][][]
[1][][][]
24
[][4][][]
[][3][][]
[][2][][]
[][1][][]
25
[][][4][]
[][][3][]
[][][2][]
[][][1][]
26
[][][][4]
[][][][3]
[][][][2]
[][][][1]
```
Here is the goal:
Convert the .crc file to be a function list for CubeRhythm to process.

Subprocess 1:
Convert the marked squares as **only numbers** to be taps in order.

Example would be as follows:

Given a function called "Tap(square_num, num_order)", where square_num is the square number beginning from 1 from left to right, top to bottom, and num_order is the note order to be tapped.
```
3
[][][][]
[][][][]
[][][][]
[1][2][3][4]
```
is converted to:
```
beat=3
Tap(13,1)
Tap(14,2)
Tap(15,3)
Tap(16,4)
```
Subprocess 2:

Convert the marked squares as **number, hold, direction, duration (beats) (NHDD)** to be taps in order.

Example would be as follows:

Given a function called "Hold(square_num, num_order, direction)", where square_num is the square number beginning from 1 from left to right, top to bottom, num_order is the note order to be holded, direction is where the hold indication will appear.
```
14
[][][][]
[][][][]
[][][][]
[][][][1HL2]
```
to:
```
Hold(16,1,L) # L = left; R = right; U = up; D = down
```

Here's the hand-conversion of the example file on top.

File 1: chart.crinfo
```
#crc_v1
songname=Test CRC
artist=?
illust=?
jacket=?
charter=its a test
difficulty=10
songbpm=120 - 180
```
File2: chart.crparsed (stored temporarily):
```
bpm=120
ts1, ts2 = 4, 4
beat=1
beat=2
beat=3
Tap(13,1)
Tap(14,2)
Tap(15,3)
Tap(16,4)
beat=4
Tap(9,1)
Tap(10,2)
Tap(11,3)
Tap(12,4)
beat=5
Tap(5,1)
Tap(6,2)
Tap(7,3)
Tap(8,4)
beat=6
Tap(1,1)
Tap(2,2)
Tap(3,3)
Tap(4,4)
beat=7
Tap(13,1)
Tap(9,2)
Tap(5,3)
Tap(1,4)
beat=8
Tap(14,1)
Tap(10,2)
Tap(6,3)
Tap(2,4)
beat=9
Tap(15,1)
Tap(11,2)
Tap(7,3)
Tap(3,4)
beat=10
Tap(16,1)
Tap(12,2)
Tap(8,3)
Tap(4,4)
beat=11
Hold(13,1,U,2)
beat=12
Hold(1,1,R,2)
beat=13
Hold(4,1,D,2)
beat=14
Hold(16,1,L,2)
beat=15
Hold(13,1,R,4)
Hold(5,3,R,2)
ts1, ts2 = 3, 4
beat = 16
Tap(13,1)
Tap(10,2)
Tap(5,3)
beat=17
Tap(16,1)
Tap(11,2)
Tap(8,3)
beat=18
Tap(13,1)
Tap(10,1)
Tap(2,2)
Tap(7,2)
Tap(11,3)
Tap(16,3)
bpm=180
ts1, ts2 = 4, 4
beat=19
Tap(13,1)
Tap(14,2)
Tap(15,3)
Tap(16,4)
beat=20
Tap(9,1)
Tap(10,2)
Tap(11,3)
Tap(12,4)
beat=21
Tap(5,1)
Tap(6,2)
Tap(7,3)
Tap(8,4)
beat=22
Tap(1,1)
Tap(2,2)
Tap(3,3)
Tap(4,4)
beat=23
Tap(13,1)
Tap(9,2)
Tap(5,3)
Tap(1,4)
beat=24
Tap(14,1)
Tap(10,2)
Tap(6,3)
Tap(2,4)
beat=25
Tap(15,1)
Tap(11,2)
Tap(7,3)
Tap(3,4)
beat=26
Tap(16,1)
Tap(12,2)
Tap(8,3)
Tap(4,4)
```

 