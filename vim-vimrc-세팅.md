### vim vimrc 세팅하여 내 마음에 쏙 들게 사용해보자

> 우선 
> `$ vi ~/.vimrc`
> 이 명령어를 치면, 최상위 루트에 vimrc가 생성된다

내가 등록한 vimrc는 다음과 같다

`set autoindent`

`set cindent`

`set nu`

`set ts=2`

`set shiftwidth=2`

`" 마지막으로 수정된 곳에 커서를 위치함`

`au BufReadPost *`

`\ if line("'\"") > 0 && line("'\"") <= line("$") |`

`\ exe "norm g`\"" |`

`\ endif`

`set laststatus=2 " 상태바 표시를 항상한다`

`set statusline=\ %<%l:%v\ [%P]%=%a\ %h%m%r\ %F\`

`set paste`

`set showmatch`



> 더 자세한 내용은 여길 참고합니다

[vim 에디터 이쁘게 사용하기](https://medium.com/sunhyoups-story/vim-%EC%97%90%EB%94%94%ED%84%B0-%EC%9D%B4%EC%81%98%EA%B2%8C-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0-5b6b8d546017#.po8s30h4z)
