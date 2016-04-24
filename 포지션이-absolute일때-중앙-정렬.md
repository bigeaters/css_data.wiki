#포지션이 absolute일때 중앙 정렬

left의 값을 50% 으로 잡기
margin-left의 값을 정렬하려는 div등의 넓이값/2 나누고 음수(-)값을 입력
ex. div width:400px면 400/2 = 200을 마진값으로 설정 margin-left:-200px

`HTML`
`<style>`
  `.centered { width: 400px; position: absolute; left: 50%; margin-left: -200px; }`
`</style>`

`<div class="centered">absolute 가운데 정렬</div>`