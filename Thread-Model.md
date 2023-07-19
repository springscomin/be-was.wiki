# 스레드 모델

## Many-To-One Model (Green Thread Model)

![Untitled](https://docs.oracle.com/cd/E19455-01/806-3461/images/nancb6.eps.gif)

Green Thread Model 에서는 스레드가 운영체제가 아닌 런타임 엔진(예: Java의 JVM)에 의해 스케줄링되어 동작한다. 즉, 사용자 레벨에서 스레드를 스케줄링하며, 이는 운영 체제의 스케줄링과 무관하게 수행된다.

여러 개의 사용자 스레드(User Threads)가 하나의 커널 스레드(Kernel Thread)에 매핑된다.

⇒ 모든 사용자 스레드는 하나의 커널 스레드 내에서, 하나의 CPU 코어에서 번갈아가며 실행된다.

⇒ 멀티 코어 환경에서는 그 멀티 코어 시스템의 장점을 온전히 누릴 수 없다.

## One-To-One Model

![Untitled](https://docs.oracle.com/cd/E19455-01/806-3461/images/nancb7.eps.gif)

One To One Model은 멀티스레딩의 초기 구현 모델이다.

사용자 스레드 1개는 커널 스레드 1개에 매핑된다.

사용자 스레드 한개가 별도의 커널 스레드에 매핑되므로, 여러 스레드가 여러 CPU 코어에 올라 동시에 실행될 수 있다.

하지만, 한정된 컴퓨팅 자원으로 인해 커널 스레드의 수가 제한되며, 유저 스레드 수도 제한된다.

또한, 많은 수의 커널 스레드가 생성되면, 커널 스레드 간의 전환(context switch) 비용이 증가하여 시스템의 전반적인 성능 저하를 초래할 수 있다.

## Many To Many Model (Native Thread Model)

![Untitled](https://docs.oracle.com/cd/E19455-01/806-3461/images/nancb8.eps.gif)

Native Thread Model은 Many-To-One모델과 One-To-One모델이 갖는 단점을 보완한 모델이다.

사용자 스레드 N개는 커널 스레드 M개에 매핑된다. (N ≥ M)

운영체제가 사용자 스레드와 커널 스레드를 적절히 매핑한다.

## Reference
https://docs.oracle.com/cd/E19455-01/806-3461/6jck06gqe/index.htmlhttps://docs.oracle.com/cd/E19455-01/806-3461/6jck06gqe/index.html
