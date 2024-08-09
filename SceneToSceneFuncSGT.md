# SceneToSceneFuncSGT 

![SceneProcessor_Default](https://github.com/user-attachments/assets/1b8a6445-afc4-4d93-866a-0fc76d73cf2c)


### play ArriveShader & ExitShader ( Action _returnFunc )

> 1. 인자로 returnFunc을 받고 코루틴을 실행
> 2. 미리 설정된 meterial의 특정 shader 변수 값을 설정된 시간만큼 0 -> 1로 수정
> 3. 시간 후 할당된 returnFunc를 호출.

    > 즉, 화면 전환 후 처리할 함수 실행 ( 데이터 업로드 등등 )