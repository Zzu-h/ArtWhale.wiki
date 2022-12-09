# Trouble Shooting

## System Navigation Bar Color
홈 화면에서 system navigation bar 색상이 투명색으로 설정을 했으나 다크색상의 투명함을 보여주었다.    
ui 적으로도 상당히 어색해서 아래 네비게이션을 하얀색으로 만들고자 했다.

```xml
<item name="android:navigationBarColor">@color/white</item>
<item name="android:windowLightNavigationBar">true</item>
```

Theme으로 적용하니 로그인 화면에서도 하얀색으로 보여지며 어색하게 되었다.     
Login 화면에서의 색상은 코드로 변경해주었다.

```kotlin
window.navigationBarColor = getColor(R.color.black)
```

## Bottom Navigation View Selected Icon Background Color
Material3를 적용하면서 Bottom Navigation View가 바뀐 것 같다.    
백그라운드가 자동으로 적용되면서 따로 설정이 힘들었다.    
이는 style을 오버로딩하면서 icon background color를 제거했다.

```xml
<style name="Widget.Material3.BottomNavigationView.ActiveIndicator" parent=""/>
<style name="App.Custom.Indicator" parent="Widget.Material3.BottomNavigationView.ActiveIndicator"/>
```

## Search Focus Trouble

## `CLEARTEXT communication to 3.39.156.103 not permitted by network security policy`
- Android OS 9.0이상부터 Https 사용을 강제하고 있다.
- 이로인해 위와같은 오류를 만나게 된것이고, https로 바꾸면 된다.
    - 하지만, 서버에서는 이를 바꾸기 어렵다고 받았기에 다음의 방식으로 고쳤다.
    - `android:usesCleartextTraffic="true"`

## 현재 표지 화면 왼쪽 하단 clip이 되지 않음
- 원인
    - 한 쪽의 round corner를 구현하기 위해서는 drawable에 background xml을 만들어 corner속성값을 넣은 후 background 설정을 한다.
    - 하지만, 말그대로 background 이기에 view가 그려지는 ImageView에서는 이미지가 올라가게 되면 background가 보이지 않는다.
- 해결
    - 첫 번째 해결방안은, 뷰가 그려지는 것을 임의로 조정해서 left corner를 round로 그리는 방식
        - 하지만, 이는 커스텀 뷰를 만드는 오버헤드가 매우 큼
    - 두 번째 해결방안
        - CardView를 크게 만들어서 view 조정
        - CardView를 디바이스가 그릴 수 있는 수준보다 더 크게 생성한다.
        - 그 후 내부에 들어가는 ImageView를 디바이스의 width와 height를 받아서 조정한다.
    - 두 번째 해결방안으로 이를 해결함

## my or like 화면 이동 후 돌아와서 다시 이동하면 팅기는 문제가 있음
- 원인
    - 스택관리가 잘 되지 않음
    - 기존 popbackstack을 사용해서 현재 navigation node가 소실됨
    - 이로 인해 현재 노드를 잃고 다음 화면 이동을 위한 커서가 없어져서 에러가 발생함
- 해결
    - 뒤로가기와 백버튼을 직접 navigate로 전환함

## hilt viewmodel 가져오는 문제가 있음
- 예상 원인
    - navigation이 달라서 profile viewmodel 2개가 생성됨
    - 그래서 callback listener가 듣지않음
- 해결
    - jetpack navigation hilt 로 viewModel 가져오는 것 문제 해결
    - activity 단에서 viewModel 생성 후 가져온다.

## Kotlin-Serialization Converter 에러
- Kotlin-Serialization을 활용해서 만드려고 했는데... 왜 안되는지 모르겠음
    - 에러 내용
        - `Unable to create @Body converter for class에러`
- Gson으로 결국 변경하게 되었다..

## 파일 경로 받아오기
- AOS 11부터 이전에 사용해왔던 파일 경로 받아오기 (URI에서 파일을 직접 건드리는 것)가 잘 먹히지 않는다.
- [링크](https://www.semicolonworld.com/question/45962/how-to-get-the-full-file-path-from-uri)에서 보여지는 방법으로는 아직 되기에 이를 적용한다.
- 하지만, 정확한 방법은 아니니 다시한번 체크할 릴요가 있다.

## 갤러리에서 이미지 가져오기
- 파일 탐색기에서 이미지를 받아오면 경로가 제대로 만들어지지 않는다.
- 갤러리로 직접 들어가 이미지를 불러와야 되는데 이를 수정할 필요가 있다.

## 데이터 로드 시점
- 데이터를 등록하고 화면에 적용을 위해서는 생성시점에 첫 호출 후 이후에 재호출이 필요하다.
- 하지만, onResume 상태에서 데이터를 호출하면 중복호출을 막고 새 데이터로 갱신이 가능할 것이다.
- 다만, 화면 호출이 빈번할 때 불필요한 호출이 계속 될 것이다.
- 이를 막을 무언가가 필요함