version 1 is for ue4.18

version 2 is for ue4.23 4.26

## Prepare
1.download plugin and enable it
2.create a new level, drag AsyncBPFuncTest_BP actor into it.
3. begin play, press num1 num3 num4 num5 to see result.

## method 1, start async bp function by function name.
![metho1-1](https://github.com/npcbx/AsyncFuncCaller/blob/master/Resources/imgs/m1_1.png)
![metho1-2](https://github.com/npcbx/AsyncFuncCaller/blob/master/Resources/imgs/m1_2.png)
1. use startAsyncFuncByFuncName (in 4.18 is StartAsyncFunc ) node To exec bp function in new thread,fill in A Func Name.
2. Create The Same Name Func.

## method 2, start async bp function by option.
![metho2-1](https://github.com/npcbx/AsyncFuncCaller/blob/master/Resources/imgs/m2_1.png)

## method 3, start loop Event.
![metho3-1](https://github.com/npcbx/AsyncFuncCaller/blob/master/Resources/imgs/m3_1.png)
![metho3-2](https://github.com/npcbx/AsyncFuncCaller/blob/master/Resources/imgs/m3_2.png)
![metho3-3](https://github.com/npcbx/AsyncFuncCaller/blob/master/Resources/imgs/m3_3.png)

## method 3, start async bp function by option.