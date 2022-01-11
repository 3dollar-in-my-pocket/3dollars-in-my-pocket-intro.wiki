
1. clone 받기 & development 브랜치로 이동

   ```
   git clone https://github.com/3dollar-in-my-pocket/home; cd home; git checkout development
   ```
<br />

2. src 폴더 > data.jsx 파일에서 원하는 데이터 수정 후 저장

    data.jsx 파일 예시
    ```jsx
    export const reviewsData = [
      {
        id: 1,
        emoji: "😎",
        desc: "대단해요!! 붕어빵 러버인데\n제가 매일 생각했었던 앱을 진짜\n만들어주셨네요!!!! 겨울에 애용하겠습니다~",
        //...
    ```
    > data가 정상적으로 반영되었는지 확인하려면 `npm install` 후 `npm run start` 로 실행해보기  
<br />

4. 깃허브 원격 저장소에 push

    ```
    git add .
    git commit -m "data 수정"
    git push origin development
    ```
<br />

5. 배포

    ```
    npm install
    npm run deploy
    ```
    (자동으로 main 브랜치로 배포되어 반영됨. 수정 사항 반영에는 몇 분 걸릴 수 있음)
<br />
