Welcome to the testcaret wiki!

이 Project 는 git ~(틸드) , ^(캐럿) 에 대한 이해를 돕고자 만든 git 입니다.

상세내용 : http://osk1004.blog.me/221046351131


위 URL 에서 보면, 아래 그림이 나오는데, 난 도저히 저 붉은색의 commit 을 어떻게 만드는지 이해가 안됨.

2개의 다른 branch 내의 commit 을 동시에 합쳐서 하나의 merge commit 을 만들수 있을까? git 에서 안되는거 아닌가?

![](http://postfiles15.naver.net/MjAxNzA3MDNfMTg0/MDAxNDk5MDg1NTA4NzE1.UhWWgQUE5YbmfLN_P-j8utAngi-heDCnZnWvmaVfGhUg.96zfAm9gIi7gNVsUBbqovrnENvQ-ORZJWekcV1CVf8sg.JPEG.osk1004/tree.jpeg?type=w2)


일단 위 그림으로는 대략적인 개념만 이해하고, 위 붉은색 때문에, 도저히 저 그림으로 설명을 할수가 없다.

그래서 아래와 같이 내가 그림을 하나 만들었다. master 브렌치외에 5개의 브렌치(br1 , br2 , br3 , br4 , br5) 를 생성하여,

commit 을 추가하고, merge 를 통해서 A,B,C,D,E,F,G,H,I,J 를 각각 생성하였다.

![](http://postfiles7.naver.net/MjAxNzA3MDNfMTgz/MDAxNDk5MDg1ODcyMDg1.kzI_XRjreq6yeh3yHgnCn4hpR6ScEjsRaDONF5J1EhMg.coX6o1wfK_M4itovSqKq_71wHdJvjxs0JyTEZREayccg.JPEG.osk1004/mytree.jpeg?type=w2)

자, 위 그림을 바탕으로 ~ (틸드) 와 ^ (캐럿) 을 정리해보면, 각각 아래와 같다.

1) ~ (틸드) : 몇 세대 앞의 parent 를 가리킨다. HEAD~ 는 HEAD~1 과 동일하다. HEAD~0 는 HEAD 와 동일하다. 

             (HEAD~4 는 HEAD 로 부터 4번째 parent 를 가리킨다.(508123a , 아래그림참조))

![](http://postfiles3.naver.net/MjAxNzA3MDNfMjE0/MDAxNDk5MDg2NDQwNDQy.J622G6FStb2G4Tr65JNG3-OP43B4EpI-m4yk7N04nsEg.r0_yIFwHOnNJKi7RaK3XiDqW5GfKTqPB58yqQf3bax0g.JPEG.osk1004/head-4.jpeg?type=w2)


2) ^ (캐럿) : 몇 세대 앞의 parent 를 가르킬수도 있고

             ( HEAD^^^ : 7fa249f , 아래그림참조)

![](http://postfiles8.naver.net/MjAxNzA3MDNfNDYg/MDAxNDk5MDg3MDMwODgx.dSAM8Hs1XxWffS2-BNT4ugKVyLPKhGYRtkcr7Ck5Wyog.9aXFKdMXKQDZ5-jpb4D68cUvMmoPhkcn_y3j6tYHO34g.JPEG.osk1004/head___.jpeg?type=w2)

            merge 된 브렌치가 있는 경우  ^숫자 형태로 몇번째 sibiling 을 가르키는지를 표현할수 있다.

            (HEAD^^^2 : ffb4e0b , 아래그림참조)

![](http://postfiles11.naver.net/MjAxNzA3MDNfMTE4/MDAxNDk5MDg3NDA2Nzcy.9EcX7pcdKB66r64kUEixSU-vIzVbXw9sROz8Bnr9Hpkg.UZRL9T8bB--PPFB4qL7lHTtAn25FpGROInDx3RRNp5og.JPEG.osk1004/head___2.jpeg?type=w2)

### ## # _**그리고, HEAD^ 는 HEAD^0 , HEAD~ , HEAD~1 과 동일하다.**_





