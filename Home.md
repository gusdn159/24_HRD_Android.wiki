Welcome to the 24_HRD_Android wiki!

xmlns(xml namespace) = xmlns:<name>=<'url'>
activity_main은 layout폴더에 저장
mainac..은 java>myaplication 폴더에 저장

오버로딩:다중정의
오버라이딩:재정의

Button:이벤트 발생
메세지 전송 또는 화면 전환등 어떤 동작을 구현한다 -> 리스너
Listense라는 이름의 인터페이스를 제공
Button을 생성한 후에 OnClickListener를 구현하고 각 이벤트 처리

인터페이스와 클래스의 차이
예를들어 이 둘은 대표적으로 '다중 상속' 기능 여부의 차이가 있지만, 이것이 포인트가 아니라 이에 따른 사용 목적이 다르다는 것에 포인트를 맞춰야 한다.

인터페이스 : implements 라는 키워드처럼 인터페이스에 정의된 메서드를 각 클래스의 목적에 맞게 기능을 구현하는 느낌
추상 클래스 : extends 키워드를 사용해서 자신의 기능들을 하위 클래스로 확장 시키는 느낌

함수와 메소드 둘다 특정한 무언가를 수행하기 위해 존재한다. 둘의 차이점은 독립적 vs 객체에 종속적이라는 것이다. 함수는 독립적으로 존재하고, 메소드는 class 및 객체에 종속적이다. 함수는 객체가 필요하지 않고 독립적인 반면, 방법은 객체와 연결된 함수입니다.

메서드(함수) 선언/정의/호출

보통 함수란 자신의 외부(재귀 함수의 경우 스스로) 코드가 '호출'할 수 있는 하위 프로그램입니다. … 함수에 값을 '전달'하면, 함수는 값을 '반환'할 것입니다.
이렇게 메소드를 호출할 때, '매개변수 명 = 매개변수 값' 으로 작성해도 좋다. 
명시적으로 작성하면 어느 매개변수에 어떤 값을 넘긴다라고 이해하기 쉽다.


변수/함수

()있으면 함수
없으면 변수
a();
a;

  Button button = findViewById(R.id.button);
        button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                
메인에서 버튼

scaleType = "fixXY" 가로 세로 크기를 화면에 맞춘다.
"centerCrop" 중앙에 맞추고 자른다.

new
new 연산자는 java 의 heap 영역에 저장할 공간을 마련한 후, 메모리주소를 반환하고 생성자를 실행시킨다.
새로운 객체를 생성한다는 뜻이다.


    int add(int a, int b){
        int sum = 0;
        sum = a; //sum = a = result = 8
        sum += b; //sum = 8 + 3 = 11
        return sum; 
int 가 출력이고 출력이 있으니 return이 필요

클래스 구성하는 것들?
멤버변수(필드), 멤버함수(메서드)

static 키워드(중요)
객체 생성 없이 호출가능
로그 클래스
객체 생성 없이 호출가능
Log.e/Log.w/Log.i/Log.d/

생성자 ->객체가 생성될때 호출
소멸자 ->객체가 소멸될때 호출
디폴트메서드

콜백함수?

4가지 상태 실행(active),일시정지(pause),정지(stop),불실행(inactive)
-->onCreate(),onStart(),onRestart,onResume(),onPause(),onstop(),onDestroy()

액티비티 전환
Intent 클래스
//인텐트 객체 생성
Intent intent = new Intent(FirstScreen.this, SecondScreen.class);   <--new뒤가 생성자
//새로운 화면 생성요청
startActivity(intent);

클래스 정의
자바에서 클래스(class)란 객체를 정의하는 틀 또는 설계도와 같은 의미로 사용됩니다. 자바에서는 이러한 설계도인 클래스를 가지고, 여러 객체를 생성하여 사용하게 됩니다. 클래스는 객체의 상태를 나타내는 필드(field)와 객체의 행동을 나타내는 메소드(method)로 구성됩니다.

참조는 주소를 가지고있음
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    tools:context=".MainActivity">

<TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Main Activity"
        android:textSize="28sp"
        android:gravity="center"
        android:textColor="#000000"
        />

    <Button
        android:id="@+id/button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Push"
        android:textSize="30sp"
        android:textColor="#000000"
        />


     app:layout_constraintTop_toBottomOf="parent"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"


바로가기:Intent.FLAG.ACTIVITY_CLEAR_TOP

데이터전달:putExtera("key",value);

*Application class <- 전역의 특징을 가지고 있음
 모든 Activity들은 Application에 언제든 접근 가능
공통된 데이터를 여기에 저장, 로그인,db정보,네트워크 소켓
android.app.Application Class를  상속받아서 사용한다.
MyApplication myApplication = (MyApplication) getApplicationContext();
onCreate(); onLowMemory(); onConfiguration Changed()

progressBar
불확정 모드: 정확한 수치나 범위를 계산 못하는 경우
확정 모드: 진행중인 상황을 정학히 수치로 표현하는 경우

쓰레드(thread)-또 다른 하나의 실행 단위
프로세스-실행 프로그램
프로세스 안에 쓰레드가 실행된다.
멀티 프로세스와 멀티 쓰레드의 차이는?
프로세스는 프로세스 별로 독립된 메모리 공간을 할당받는다
쓰레드는 스택영역만 다른 공간으로 할당 받고 나머지 영역은 공유한다.


공유자원에 동시에 접근하면 문제가 발생한다 .
->동기화를 통해서 해결한다.


다음주 화요일 발표

ActionBar actionBar = getSupportActionBar();
actionBar.hide();

액션바 제거