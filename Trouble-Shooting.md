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