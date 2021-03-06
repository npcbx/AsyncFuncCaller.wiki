version 1 is for ue4.18

version 2 is for ue4.23 4.26

## Prepare
1.download plugin and enable it
2.create a new level, drag AsyncBPFuncTest_BP actor into it.
3. begin play, press num1 num3 num4 num5 to see result.

## method 1, start async bp function by function name.
![metho1-1](https://sourceforge.net/projects/asyncfunccaller/files/screenShots/20210306/m1_1.png/download)
![1-2](https://sourceforge.net/projects/asyncfunccaller/files/screenShots/20210306/m1_2.png/download)
1. use startAsyncFuncByFuncName (in 4.18 is StartAsyncFunc ) node To exec bp function in new thread,fill in A Func Name.
2. Create The Same Name Func.
