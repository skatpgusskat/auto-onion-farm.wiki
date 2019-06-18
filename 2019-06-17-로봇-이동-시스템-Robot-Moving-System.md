로봇을 만들려고 생각했을 때, 처음엔 몸체에 바퀴를 달고 그 위에 로봇팔을 달려고 했다. 다목적 로봇은 그렇게 하는게 맞을 것 같다.

When I start to make a robot, at the first time I want to put wheels to body and a robot arm on there. It's right for multi-purpose robot.

하지만 가장 처음 만들고자 하는 로봇은 "발아" 과정에 사용될 로봇이다.

But the first robot will be used for seed "Sprout".

발아는 다음과 같은 환경에서 잘 된다고 한다.
1. 어둡고
2. 섭씨 5도에서 30도 사이(최적의 온도는 25도)

I heard below environments is good for sprout.
1. Dark
2. 5'C ~ 30'C (best is 25'C)

발아 과정은 매우 제한된 공간에서 이루어질 것이기 때문에 다목적 로봇으로는 자유롭게 이동이 불편해보였다. 무엇보다 층을 여러개 만든다고 했을 때, 다목적 로봇이 부피가 작지 않아 엘레베이터 제작의 난이도가 클 것 같았다.

Sprout will be done in very limited space so it would be uncomfortable to move for multi-purpose robot. And it seems difficult to make elevator if I make multiple floors because multi-purpose robot is not small.

발아실을 관리하는 로봇을 앞으로 "발아실로봇"이라 하자.

Let's call "Sprout Robot" which control sprout facility.

발아실로봇은 제한된 공간에 제한된 길을 따라서 이동한다.

Sprout Robot move along limit path in limit space.

![image](https://user-images.githubusercontent.com/3580430/59623091-431e4c80-916e-11e9-9e16-233953dd3223.png)

발아실로봇은 직육면체 모양의 공간에 X축을 이동할 수 있다. 다른 축에 대한 고려보다 X축에 대한 고려만 먼저 하자.

Sprout Robot can move X axis in cuboid shape space. Let's think X axis than other axes.

X축 이동은 CNC의 이동방식과 매우 비슷하다. 하지만 CNC는 양 끝의 스테핑 모터에 의해 움직인다. 발아실로봇은 본인이 스테핑 모터를 가질 것이다. 그리고 자전거를 타듯이 위를 움직일 것이다.

It is very similar between X axis moving and CNC's movement. But CNC move using stepping motor on both ends. Sprout Robot will have stepping motor in itself. And it will move like riding bike.

![image](https://user-images.githubusercontent.com/3580430/59623196-8678bb00-916e-11e9-9cb7-c2905c4388a3.png)

발아실로봇이 탈 자전거는 한쪽 테두리를 위 아래로 감싼 모양이다. 저렇게 해야 역학적으로 제대로 축에 따라 움직일 수 있다.

The bike which Sprout Robot ride wrap one side rim's top and bottom. That way, it can mechanically move along the axis properly.

더 구체적인 설계로는, 랙기어를 사용할 것이다. 랙기어는 일직선으로 기어가 놓여져 있는 모양이다.
For more specific designs, we will use rack gears. The rack gear is a gear with a straight line.

![image](https://user-images.githubusercontent.com/3580430/59623260-af994b80-916e-11e9-866f-b501183b5946.png)

한 쪽 면만 기어일 수 있고,

Only one side can be a gear,

![image](https://user-images.githubusercontent.com/3580430/59623276-bd4ed100-916e-11e9-881d-a73b2eee3c04.png)

두 쪽 다 기어일 수 있다. 중요한 것은 저 구동부가 모터를 가지고 있어야 한다는 것이다.

Or both sides can be gear. The important thing is that the driving part must have a motor.

한 쪽 면만 기어라면 아래 평평한 면에서 헛바퀴가 돌 것 같다. 그렇기 때문에 위 아래 둘 다 기어로 하려고 한다. 역학적으론 문제가 없어보인다.

If only one side is gear, it seems that the wheel idles on the flat side below. So I try to make gear both up and down. There seems to be no problem mechanically.

3D 프린터를 구매했다. 아직 스테핑 모터는 구매하지 않았다. 우선 설계를 하고 프린터를 뽑아볼 생각이다. 그리고 손으로 밀었을 때 잘 움직인다면 모터를 구해 연결하면 된다. 기대된다.

I bought a 3D printer. I have not purchased a stepping motor yet. First of all, I will design and make with printer. And if it move well when I push it by hand, I can buy the motor and connect it. I look forward to it.