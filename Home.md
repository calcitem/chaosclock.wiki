# 标准用例

8,6,1,11,9,10,12,7,4,2,3,5

```
board: 8, 6, 1, 11, 9, 10, 12, 7, 4, 2, 3, 5,
player: 1
last_move: 0

roll_sum:3093466
max_depth:36
result_sum:436087

movelist:
roll->value: 3 ; player: 1 ; lastmove: 0 ; maxdeep: 36
 ; board: 8, 6, 1, 11, 9, 10, 12, 7, 4, 2, 3, 5,
this_depth: 0 ; available move:12
  0: ->value: 4 ; player: 0 ; lastmove: 1 ; maxdeep: 29
  1: ->value: 4 ; player: 0 ; lastmove: 2 ; maxdeep: 28
  2: ->value: 4 ; player: 0 ; lastmove: 3 ; maxdeep: 34
  3: ->value: 4 ; player: 0 ; lastmove: 4 ; maxdeep: 36
  4: ->value: 3 ; player: 0 ; lastmove: 5 ; maxdeep: 25
  5: ->value: 4 ; player: 0 ; lastmove: 6 ; maxdeep: 21
  6: ->value: 4 ; player: 0 ; lastmove: 7 ; maxdeep: 20
  7: ->value: 4 ; player: 0 ; lastmove: 8 ; maxdeep: 32
  8: ->value: 4 ; player: 0 ; lastmove: 9 ; maxdeep: 32
  9: ->value: 4 ; player: 0 ; lastmove: 10 ; maxdeep: 29
  10: ->value: 4 ; player: 0 ; lastmove: 11 ; maxdeep: 17
  11: ->value: 4 ; player: 0 ; lastmove: 12 ; maxdeep: 29
```

---

2,8,11,9,4,12,10,6,5,7,1,3;1;0

```
board: 2, 8, 11, 9, 4, 12, 10, 6, 5, 7, 1, 3,
player: 1
last_move: 0

roll_sum:6432834
max_depth:48
result_sum:632006

movelist:
roll->value: 3 ; player: 1 ; lastmove: 0 ; maxdeep: 48
 ; board: 2, 8, 11, 9, 4, 12, 10, 6, 5, 7, 1, 3,
this_depth: 0 ; available move:12
  0: ->value: 4 ; player: 0 ; lastmove: 1 ; maxdeep: 48
  1: ->value: 4 ; player: 0 ; lastmove: 2 ; maxdeep: 26
  2: ->value: 4 ; player: 0 ; lastmove: 3 ; maxdeep: 16
  3: ->value: 4 ; player: 0 ; lastmove: 4 ; maxdeep: 23
  4: ->value: 4 ; player: 0 ; lastmove: 5 ; maxdeep: 29
  5: ->value: 3 ; player: 0 ; lastmove: 6 ; maxdeep: 28
  6: ->value: 4 ; player: 0 ; lastmove: 7 ; maxdeep: 35
  7: ->value: 4 ; player: 0 ; lastmove: 8 ; maxdeep: 23
  8: ->value: 4 ; player: 0 ; lastmove: 9 ; maxdeep: 9
  9: ->value: 4 ; player: 0 ; lastmove: 10 ; maxdeep: 31
  10: ->value: 4 ; player: 0 ; lastmove: 11 ; maxdeep: 26
  11: ->value: 4 ; player: 0 ; lastmove: 12 ; maxdeep: 29
```

---


4,3,7,11,5,10,12,0,0,2,0,0;1;7

```
board: 4, 3, 7, 11, 5, 10, 12, 0, 0, 2, 0, 0,
player: 1
last_move: 7

roll_sum:14910
max_depth:19
result_sum:3750

movelist:
roll->value: 3 ; player: 1 ; lastmove: 7 ; maxdeep: 19
 ; board: 4, 3, 7, 11, 5, 10, 12, 0, 0, 2, 0, 0,
this_depth: 0 ; available move:6
  0: ->value: 3 ; player: 0 ; lastmove: 6 ; maxdeep: 17
  1: ->value: 4 ; player: 0 ; lastmove: 8 ; maxdeep: 19
  2: ->value: 4 ; player: 0 ; lastmove: 2 ; maxdeep: 18
  3: ->value: 3 ; player: 0 ; lastmove: 10 ; maxdeep: 11
  4: ->value: 4 ; player: 0 ; lastmove: 11 ; maxdeep: 12
  5: ->value: 3 ; player: 0 ; lastmove: 12 ; maxdeep: 10
```

---

9,10,8,1,4,7,11,6,5,3,12,2

第2步

```
board: 9, 10, 8, 1, 4, 7, 11, 6, 5, 3, 12, 2,
player: 1
last_move: 0

roll_sum:6335201
max_depth:45
result_sum:654886

movelist:
roll->value: 1 ; player: 1 ; lastmove: 0 ; maxdeep: 45
 ; board: 9, 10, 8, 1, 4, 7, 11, 6, 5, 3, 12, 2,
this_depth: 0 ; available move:12
  0: ->value: 4 ; player: 0 ; lastmove: 1 ; maxdeep: 45
  1: ->value: 4 ; player: 0 ; lastmove: 2 ; maxdeep: 24
  2: ->value: 4 ; player: 0 ; lastmove: 3 ; maxdeep: 38
  3: ->value: 4 ; player: 0 ; lastmove: 4 ; maxdeep: 36
  4: ->value: 4 ; player: 0 ; lastmove: 5 ; maxdeep: 40
  5: ->value: 4 ; player: 0 ; lastmove: 6 ; maxdeep: 40
  6: ->value: 4 ; player: 0 ; lastmove: 7 ; maxdeep: 37
  7: ->value: 4 ; player: 0 ; lastmove: 8 ; maxdeep: 36
  8: ->value: 4 ; player: 0 ; lastmove: 9 ; maxdeep: 41
  9: ->value: 4 ; player: 0 ; lastmove: 10 ; maxdeep: 27
  10: ->value: 4 ; player: 0 ; lastmove: 11 ; maxdeep: 24
  11: ->value: 4 ; player: 0 ; lastmove: 12 ; maxdeep: 36

select one option: 0
movelist: 1
roll->value: 4 ; player: 0 ; lastmove: 1 ; maxdeep: 45
 ; board: 9, 10, 8, 0, 1, 7, 11, 6, 5, 3, 12, 2,
this_depth: 1 ; available move:2
  0: ->value: 3 ; player: 1 ; lastmove: 2 ; maxdeep: 32
  1: ->value: 1 ; player: 1 ; lastmove: 3 ; maxdeep: 45

select one option:
```