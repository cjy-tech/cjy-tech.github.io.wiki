서버 정보  
![image](https://user-images.githubusercontent.com/33619494/167966762-6eee4700-26a7-47b4-8594-c0f42c582043.png)

`top`: 현재 서버의 시간  11시 46분 32초  
`up`:  가동 중 35일째 22시간 22분  
`users`: 4명의 사용자가 접속 중  
`load average` :  0.06 , 0.15, 0.14 > CPU 부하율. 좌측부터 1분, 5분, 15분 평균을 측정.
- load average 부하 판단
  - cpu 코어 수에 따라서 기준이 다름
  - cpu 가 1개일 때, load average 가 1 이라면 1개 코어가 100%로 일하고 있다.
  - 1 미만이라면 원할하게 처리하고 있다는 뜻. 0.6 이라면 40%정도 여유가 있음
  - cpu가 2개라면 기준이 2라고 생각하면 된다.
- CPU 코어수는 어떻게? `/proc/cpuinfo | grep name | wc -l`

프로세스 정보  
![image](https://user-images.githubusercontent.com/33619494/167966771-d91d0e5d-1caf-4699-9e94-0f02d8d1318c.png)

`Tasks`: 총 151 개 프로세스 가동 중  
`running`: 1개의 프로세스 실행 중  
`sleeping`: 150 프로세스가 대기 중  
`stopped`: 0 개의 프로세스가 멈춤  
`zombie`: 0개의 좀비상태
 
CPU 정보  
![image](https://user-images.githubusercontent.com/33619494/167966777-92aaf41a-1069-41e5-8b3e-53a817e06d59.png)

`us` > user: 사용자 공간에서 사용중인 CPU 비중
- us 란?
  - 프로세스의 우선순위 기본값보다 높은 우선순위로 사용자 공간에서 실행된 시간(ni와 반대개념), us + ni = 사용자 공간에서 실행된 시간.

`sy`: system 레벨에서 사용중인 CPU 비중  
`ni`: nice 값. 낮을수록 우선순위가 높음.
- nice 값이란?
  - 프로세스의 우선순위 기본값보다 낮은 우선순위로 사용자 공간에서 실행된 시간. (us와 반대개념)

`id`: 유휴 상태의 CPU 비중  
`wa`: wait. 시스템이 I/O (입출력) 요청을 처리하지 못한 상태에서 CPU IDLE 상태 비중
- wa란? 
  - I/O는 입/출력을 대기하며 wait상태로 들어갈 수 있는데 이 때 즉시 실행가능한 다른 프로세스가 있으면 그 프로세스를 실행하지만, 그렇지 않은 경우에는 I/O 대기작업 중 하나가 완료될 때 까지 대기해야 하는데 그 시간이 wa 이다. 
 
메모리 정보  
![image](https://user-images.githubusercontent.com/33619494/167966784-59bdcc0b-7428-4df7-b5c1-d3a689130233.png)

`Mem`
`total`: 전체적인 물리적 메모리 
`free`: 사용되지 않는 여유 메모리 
`used`: 사용중인 메모리 
`buff/cache`: 버퍼된 메모리

`Swap`
`total`: 전체 swap 메모리
`free`: 사용되지 않은 여유 swap 메모리
`used`: 사용중인 swap 메모리
`avail mem`: 새로운 애플리케이션을 시작할 수 있는 메모리 양  

이하 프로세스 상태  
![image](https://user-images.githubusercontent.com/33619494/167966794-234cda0b-6fde-4be9-a1af-4e1b8c11bcba.png)

`PID`: 프로세스 ID  
`USER`: 프로세스 실행시킨 사용자 ID  
`PR`: priority 프로세스 우선순위  
`NI`: NICE값. 일의 nice value 값. 낮을수록 우선순위가 높음.  
`VIRT`: 가상 메모리의 사용량 ( swap + RES)  
`RES`: resident size 현재 페이지가 상주하고 있는 크기  
`SHR`: 분할된 페이지, 프로세스에 의해 사용된 메모리를 나눈 메모리의 총합  
`S`: 프로세스의 상태  
- `[ S : Sleeping / R : Running / W: sWapped out process / Z: Zombies ]`

`%CPU`: 프로세스가 사용하는 CPU의 사용률  
`%MEM`: 프로세스가 사용하는 메모리의 사용률  
`COMMAND`: 실행된 명령어
