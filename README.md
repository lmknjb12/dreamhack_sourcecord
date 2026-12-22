세상에 있을지도, 없을지도 모르는 툴은 귀찮음과 AI활용능력(?)에서 나옵니다.
pwn문제를 풀면서 항상 반복적으로 했어야 했던 일들을 느꼈습니다.
그래서 AI를 활용해서 만들었습니다. vibe coding극혐 하시는 분들은 뒤로가기를 누르세요


/usr/bin에 파일을 넣고 사용하면 유용하게 사용하실 수 있습니다.



사용설명서

1.makeshell
asm파일을 한줄의 shellcode형식으로 줍니다. 덤으로 nullbyte와 scanf escape가 존재한다면 탐지합니다.
./makeshell <셸코드.asm>

2.str2hex
문자열을 리틀엔디안 형식으로 바꿔서 8바이트 씩 나눕니다. 그리고 셸코드 작성시 편리하도록 nullbyte가 생기지 않도록 스택에 push할 수 있도록 코드를 줍니다.
./str2hex <글자>

3.symtool
strip된 바이너리를 pwndbg에서 보다 간편하게 디버깅 할 수 있는 툴입니다.
radare2, objcopy, readelf와 pip에선 r2_pipe를 사용해 strip된 바이너리에서 함수명을 뽑아 테이블로 만든뒤, pwndbg에서 info func할때 함수가 나오도록 합니다.
*물론 정확하진 않습니다. entry를 직접보고 main을 찾는걸 추천하며, 함수 여러덩이가 붙어있을 수도 있습니다.

./symtool init|list|apply-map|rename -h 로 확인하고 사용 바랍니다
