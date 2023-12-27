# Covi HTML5 SDK 개발 가이드

- 매체사 UI/UX에 맞는 <strong>컨텐츠를 지원</strong>하기 위해 <strong>Covi Native Item API</strong>를 제공합니다.
- VAST 3.0을 지원하지 않는 HTML5 미디어 플레이어를 대상으로 지원합니다.
- Mobile Web(Android)을 지원합니다.
- 해당 SDK에는 레이아웃과 관련된 정보나 API는 제공하지 않습니다.



----



## Covi Native Item 설명

#### 1. 전체 구성 예시

- 예시는 Full Version의 Native Item 입니다.
- <strong><font color="red">각 매체사의 UI/UX에 따라 Native Item의  위치 등 구성요소가 다르게 표현될 수 있습니다.</font></strong>
- <strong><font color="red">매체사 UI에 따라 Native Item의 일부만 사용할 수 있습니다.</font></strong>
- Native Item 관련 API는 컨텐츠에 대한 값만 제공합니다.

![native_item](https://user-images.githubusercontent.com/48506450/55204790-a786db00-5213-11e9-8644-c6ed7ed7817c.png)



#### 2. Native Item 설명

| 이름           | 타입   | 설명                                                         |
| -------------- | ------ | ------------------------------------------------------------ |
| logo           | String | 광고주(브랜드) 및 IP사업자 등의 로고 URL                     |
| name           | String | 광고주 및 IP사업자 등의 명칭                                 |
| title          | String | 콘텐츠 제목                                                  |
| ad_channel     | String | 네이티브 광고 상품 지면에 포스팅 되었음을 표기하는 요소. 사용 여부 (Y, N) |
| ad_identity    | String | logo와 name이 광고임을 표기하는 요소. 사용 여부 (Y, N)       |
| sub_copy       | String | 콘텐츠 제목의 부제 또는 포스팅 내용외 추가 코멘트            |
| body_copy      | String | 콘텐츠에 대한 포스팅 내용                                    |
| thumbnail      | String | 동영상 재생 전 포스터                                        |
| end_card       | String | 동영상 재생 완료 후 보여주는 화면                                        |
| landing_button | String | 랜딩 요소 사용 여부 (Y, N)                                   |
| landing_title  | String | 랜딩 요소의 제목 내용, 빈 문자열일 경우 '더 알아보기'                                  |



----



## SDK 정보

#### 1. SDK URL

```
http://covi-plat-file.beta.covi.co.kr/sdk/js/covisdk.js
```



#### 2. 샘플 코드 URL

```
http://covi-plat-file.beta.covi.co.kr/sdk/html/sample.html
```



----



## 설정

#### 1. script 추가

- \<head>…\</head> 안에 스크립트를 추가합니다.

```html
<head>
    <script src="http://covi-plat-file.beta.covi.co.kr/sdk/js/covisdk.js"></script>    
</head>
```



#### 2. 옵션 설정

```javascript
var opts = {
    'type': 'dev',
    'pcode': '매체사 코드',
    'category' : '카테고리 코드',
    'videoElementId': 'playerId',
    'videoElementClass': 'playerClass,0',
    'videoPlayType': 'autoplay'
};
```

```
Video 엘리먼트 지정시 id 또는 class로 지정가능합니다.

Video 엘리먼트 검사 순서는
1. videoElementId로 지정한 id 값이 있는지
   (<video id="" ...></video>)
2. videoElementClass로 지정한 class name 값이 있는지
   (<video class="" ...></video)
3. 일치하는 Video 엘리먼트가 없을 경우 오류 발생 (E005)
```

| 이름              | 타입   | 설명                                                         |
| ----------------- | ------ | ------------------------------------------------------------ |
| type              | String | 2가지 타입을 지원합니다.<br><font color="blue">dev</font> - 개발버전<br><font color="blue">prod</font> - 운영버전. 개발버전 테스트 완료 후 승인 절차를 걸쳐 승인 완료 후 사용해야 합니다. |
| pcode             | String | 매체사 코드 값을 지정합니다.<br><strong>** 매체사 코드 값은 담당자에게 문의하세요. **</strong> |
| category          | String | 매체사의 카테고리 코드 값을 지정합니다.                      |
| videoElementId    | String | video 요소의 id값을 지정합니다.<br>\<video id="<font color="blue">playerId</font>" …>\</video> |
| videoElementClass | String | video 요소의 className, index값을 지정합니다<br>\<video class="<font color="blue">playerClass</font>" ...>\</video><br><br>1. 인덱스 지정<br>    'videoElementClass': 'playerClass,0'<br>2. 인덱스 생략<br>    'videoElementClass': 'playerClass'<br>    인덱스 생략시 첫번째 요소가 선택됩니다. |
| videoPlayType     | String | video 플레이 타입을 지정합니다.<br><font color="blue">autoplay</font> - 자동플레이<br><font color="blue">manualplay</font> - 수동플레이 |



#### 3. 이벤트 핸들러 설정

```javascript
var eventHandler = function(event) {
    switch (event) {
        // VAST 로딩이 완료되었을 때 호출됩니다.
        case 'SDK_VAST_LOADED':
            break;

        // 비디오 재생이 일시중지되었을 때 호출됩니다.
        case 'SDK_VIDEO_PAUSE':
            break;

        // 비디오 재생이 완료되었을 때 호출됩니다.
        case 'SDK_VIDEO_ENDED':
            break;
    }    
};
```

| 이벤트명 | 설명                                        |
| ------------------------ | ------------------------------------------- |
| SDK_VAST_LOADED          | VAST 로딩이 완료되었을 때 호출됩니다.       |
| SDK_VIDEO_PAUSE          | 비디오 재생이 일시중지되었을 때 호출됩니다. |
| SDK_VIDEO_ENDED          | 비디오 재생이 완료되었을 때 호출됩니다.     |



#### 4. SDK 실행

```javascript
// SDK 실행시 발생하는 오류 처리부분입니다.
document.addEventListener('CoviSdkException', function (e) {
    var obj = e.detail;
    console.log(obj.code + ': "' + obj.message + '"');
}, false);

// SDK 실행
var covisdk = new CoviSdk(opts, eventHandler);
covisdk.run();
```



#### 5. Native Item 적용

- VAST 로딩이 완료되었을 때 getNativeItems API를 호출해서 사용합니다.

```javascript
var eventHandler = function(event) {
    switch (event) {
        case 'SDK_VAST_LOADED':
            var nativeItems = covisdk.getNativeItems();

            for (var key in nativeItems) {
                console.log(key + ' : ' + nativeItems[key]);
            }
            break;
    }
}
```



#### 6. SDK 해제

```javascript
// SDK 사용완료 후에는 아래 함수를 호출해야 합니다.
covisdk.release();
```



----



## API

#### <font color="blue">run</font>

```javascript
function run() {
    return;
}
```

- 설명 : <strong>SDK를 실행하기 위한 최초 진입점</strong>
- 인자 : 없음
- 반환값 : 없음



#### <font color="blue">release</font>

```javascript
function release() {
    return;
}
```

- 설명 : <strong>비디오 요소에 할당된 이벤트들 제거</strong>
- 인자 : 없음
- 반환값 : 없음



#### <font color="blue">getNativeItems</font>

```javascript
function getNativeItems() {
    return {
        'logo': '',
        'name': '',
        'title': '',
        'ad_channel': '',
        'ad_identity': '',
        'body_copy': '',
        'thumbnail': '',
        'sub_copy': '',
        'landing_button': ''
    };
}
```

- 설명 : <strong>컨텐츠에 정의된 Native Item 요소 가져오기</strong>
- 인자 : 없음
- 반환값 :

| 타입   | 설명               |
| ------ | ------------------ |
| Object | Native Item 요소들 |

- Native Item 설명

| 이름           | 타입   | 설명                                                         |
| -------------- | ------ | ------------------------------------------------------------ |
| logo           | String | 광고주(브랜드) 및 IP사업자 등의 로고 URL                     |
| name           | String | 광고주 및 IP사업자 등의 명칭                                 |
| title          | String | 콘텐츠 제목                                                  |
| ad_channel     | String | 네이티브 광고 상품 지면에 포스팅 되었음을 표기하는 요소. 사용 여부 (Y, N) |
| ad_identity    | String | logo와 name이 광고임을 표기하는 요소. 사용 여부 (Y, N)       |
| body_copy      | String | 콘텐츠에 대한 포스팅 내용                                    |
| thumbnail      | String | 동영상 재생 전 포스터                                        |
| sub_copy       | String | 콘텐츠 제목의 부제 또는 포스팅 내용외 추가 코멘트            |
| landing_button | String | 랜딩 요소 사용 여부 (Y, N)                                   |



#### <font color="blue">onClickLandingButton</font>

```javascript
function onClickLandingButton(callback, videoPause) {
    ...
    callback(url);
    ...
    return;
}
```

- 설명 : Native Item 요소 중 랜딩 버튼을 사용할 경우 버튼 요소의 클릭 이벤트 발생시 호출
- 인자 :

| 이름       | 타입     | 설명                                                         |
| ---------- | -------- | ------------------------------------------------------------ |
| callback   | Function | 로그 전송 후 실행할 콜백 함수<br>콜백 함수 실행시 랜딩할 URL를 인자로 넘겨줌 |
| videoPause | Boolean  | 콜백 함수 실행전 비디오 Pause 실행 여부<br><font color="blue">true</font> : 비디오 Pause 실행<br><font color="blue">false</font> : 비디오 Pause 실행 안함 |

- 반환값 : 없음



----




## 오류 반환

```javascript
// SDK 실행시 발생하는 오류 처리부분입니다.
document.addEventListener('CoviSdkException', function (e) {
    var obj = e.detail;
    console.log(obj.code + ': "' + obj.message + '"');
}, false);
```



## 오류 코드 목록

#### E001

| message  | type 값이 정의되지 않았습니다.             |
| -------- | ------------------------------------------ |
| 원인     | 옵션 설정시 type에 대한 정보가 누락된 경우 |
| 해결방법 | 옵션 설정시 type 정보 추가                 |

```javascript
var opts = {
    ...
    'type': 'dev',
    ...
};
```



#### E002

| message  | pcode 값이 정의되지 않았습니다.             |
| -------- | ------------------------------------------- |
| 원인     | 옵션 설정시 pcode에 대한 정보가 누락된 경우 |
| 해결방법 | 옵션 설정시 pcode 정보 추가                 |

```javascript
var opts = {
    ...
    'pcode': '매체사 코드',
    ...
};
```



#### E003

| message  | 매체사 정보가 올바르지 않습니다. 담당자에게 문의해 보세요. |
| -------- | ---------------------------------------------------------- |
| 원인     | 컨텐츠 서버에 매체사 정보가 등록되지 않았을 경우           |
| 해결방법 | 담당자에게 문의해서 매체사 코드 확인 후 pcode에 적용       |



#### E004

| message  | category 값이 정의되지 않았습니다.                    |
| -------- | ----------------------------------------------------- |
| 원인     | 옵션 설정시 매체사 category에 대한 정보가 누락된 경우 |
| 해결방법 | 옵션 설정시 매체사 category 정보 추가                 |

```javascript
var opts = {
    ...
    'category': '매체사 카테고리 코드,',
    ...
};
```



#### E005

| message  | video 요소가 정의되지 않았습니다.      |
| -------- | -------------------------------------- |
| 원인     | \<video> 요소를 지정하지 않은 경우     |
| 해결방법 | 옵션 설정시 \<video> 요소의 id 값 지정 |

```javascript
var opts = {
    ...
    'videoElementId': 'player',
    ...
};
```



#### E100

| message  | 현재 진행중인 컨텐츠가 없습니다.      |
| -------- | ------------------------------------- |
| 원인     | 현재 진행중인 컨텐츠 소재가 없을 경우 |
| 해결방법 | 담당자에게 문의                       |


