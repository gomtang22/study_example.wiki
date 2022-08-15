void : 출력값이 존재하지 않는다. 
this : 객체에 대한 전역의 의미를 가진다. 

오버라이딩(riding) : 부모클래스, 자식클래스 => 부모클래스를 상속받을 때, (extends)
                          부모클래스 메소드를 이용하여 자식클래스에서 변경하여 정의하는 것. 

오버로딩(roading) : <메소드 만들때>
              클래스의 메소드 정의시, 
              서로 다른 매개변수를 가지는 같은 이름의 메소드를 여러개 만들고 싶을때. 

오버로딩 규칙 : 오버로딩 메소드 리턴값이 다르면 오류가 발생한다.

컴파일 하면 클래스파일이 여러개 만들어짐                

abstract : 반드시 클래스를 상속해서 사용해야함. 

추상메소드 
public abstract int b();

추상메소드 자체는 로직을 가지면 안됨. 
추상클래스 안에는 일반 메소드도 들어갈 수 있음 
추상메소드는 사용하는 쪽에서 메소드 내용을 정의해서 사용해야함 .


추상메소드는 용도에 따라 다르게 정의해서 사용할 수 있음. 

final : 상속/변경을 금지하는 규제 

공통 변수 static 
변하지않는 값(상수) final 
final 변수 - 변하지 않는값 의미 (=상수)
static final double PI = 3.14


final 메소드 : 메소드 오버라이딩 안됨

final 클래스 : 클래스 상속안됨 


<인터페이스>

* 대표적인 규제 :  abstract, final, interface(상속받으면 인터페이스안의 메소드를 강제구현해야함) 

인터페이스안에는 구체적인 로직은 없음.
(인터페이스를 상속받는 쪽에서 로직을 넣는다.) 
어떤 객체가 특정 인터페이스를 사용한다면, 
그 객체는 반드시 인터페이스의 메소드들을 구현해야함. 
인터페이스에서 강제하는 메소드를 구현하지 않으면 어플리케이션이 컴파일 되지 않음 

* 인터페이스안에 있는 메소드(멤버)는 무조건 퍼블릭이여야함. 

* 하나의 클래스가 여러개의 인터페이스를 구현할 수 있다.
class A implements I1, I2{
	public void x() {}
	public void z() {}
}

* 인터페이스를 상속받으면 그 안에 있는 메소드는 무조건 구현해야함. 

* 클래스 상속은 부모클래스 하나만 받을 수 있음. (인터페이스와 클래스 상속의 차이점!) 

* 인터페이스끼리도 상속이 가능함 

interface I4 extends I3{
	public void z();
}

<다형성>
하나의 메소드나 클래스가 있을때 
이것이 다양한 방법으로 동작하는 것 

클래스를 인스턴스화 시킬때
변수의 데이터타입은 그 클래스가 될 수도 있고,
그 클래스의 부모 클래스가 될수도 있다.
-인스턴스가 부모클래스인 것처럼 동작하게
할 수도 있다.
-부모클래스 타입을 줬는데, 자식클래스의 메소드를 사용하면 오류가 난다.

- 상위클래스메소드를 오버라이딩한 경우는
   오버라이딩한 게 우선순위가 높음( 따라감 ) 

- ** 어떤 클래스가 인터페이스를 상속하고 있다면 
그 클래스의 인스턴스는 인터페이스일 수 있다.
 

interface I{}
class C implements I{}

public class PolymorphismDemo2 {
	public static void main(String[] args) {
	     ***(타입이 I일 수 있는 이유 : 클래스에서 인터페이스 상속하고있음)  I obj = new C();
	}
}

* 어떤 클래스에서 일부 인터페이스에 해당되는 기능만 쓸거라면
타입은 그 인터페이스로 하면 됨. (=클래스를 인터페이스로 구현)


interface I2{
	public String A();
}


interface I3{
	public String B();
}

class D implements I2, I3{
	public String A() {
		return "A";
	}
	public String B() {
		return "B";
	}
}


public class PolymorphismDemo3 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
         D obj = new D();  //D라는 클래스를 obj라는 변수로 인스턴스화함.(obj는 D클래스 타입임) 
         I2 objI2 = new D(); // 클래스중 인터페이스 하나를 구현
         I3 objI3 = new D();
         
         
         
         obj.A();
         obj.B();
         
         objI2.A();
        // objI2.B();
         
       //  objI3.A();
         objI3.B();
         
         
         
	}

}

<예외처리>
try { 예외의 발생이 예상되는 로직
 } 
catch( 예외클래스 인스턴스Exception e) { 
       예외시 처리로직
     ~~ e.getMessage()
}
finally {
 예외여부와 관계없이 실행되는 로직 
}

\n : 줄바꿈 

e.getMessage() : 예외의 간단한 정보 
e.toString() : 예외의 자세한 정보 
e.printStackTrace() : 


=> 디비와 관련된 처리 try 
     예외 catch 
     커넥션닫기 finally (반드시 해야하는 것을 finally 에 넣는다.) 

IllegalArgumentException
IllegalStateException
NullPointException
IndexOutOfBoundsException
ArithmatixException


throws : 예외처리를 호출한쪽에서 하도록 넘길수있음


import java.io.BufferedReader;
import java.io.FileNotFoundException;
import java.io.FileReader;
import java.io.IOException;

class B{
	void run() throws FileNotFoundException, IOException {   //예외처리를 밖에서 하도록 빼준다. 
		BufferedReader bReader = null; //변수 쓸수 있도록 밖으로 빼줘야함 
		String input = null;           //변수 쓸수 있도록 밖으로 빼줘야함 
		bReader = new BufferedReader(new FileReader("out.txt"));
		input = bReader.readLine();
		System.out.println(input);	
	}
}


class C {
	void run() throws FileNotFoundException, IOException  {
		B b = new B();
		b.run();
	
	}
}



public class ThrowExceptionDemo {

	public static void main(String[] args) {
		C c = new C();
		try {
			c.run();
		} catch (FileNotFoundException e) {
			System.out.println("out.txt 파일이 필요합니다.");
			System.out.println("out.txt 파일이 필요합니다.2");
		}
		
		catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}

}



예외 : checked / unchecked 

throwable : 클래스... 
java.lang.Throwable 

<예외의 종류 : 예외클래스>
1. Throwable
2. Error : jvm에 문제가 있을때 발생함. 
3. Exception
4. Runtime Exception - ArithmeticException 
5. IOException (부모가 Exception임) 

checked exception : 부모에 Runtime Exception 이 없는 경우 : 예 - IOException : 예외처리해야됨 
unchecked exception : 부모에 Runtime Exception 이 있는 경우 : 예 -ArithmeticException : 따로 예외처리 안 해도됨

* 부모에 Runtime Exception 이 없는 경우는 따로 예외처리를 반드시 해줘야함. (치명적인 오류라 반드시 예외처리해야함 / try  ~ catch 하거나 throws로 예외처리를 넘긴다. ) 

* 사용자가 예외를 받아서 개선할 여지가 있는 경우는 
checked exception을 사용하고 
아닌 경우는 uncheked exception 처리를 해준다.



super() : 부모클래스의 생성자를 호출하는 메소드 




<object 클래스>

모든 클래스의 조상 

모든 클래스에는 extends Object {}  가 암시적으로 들어감

toString : 객체를 문자로 표현하는 메소드

* 다형성 : 부모클래스가 자식클래스로 형변환 되는 것은 불가능함 

* 강제형변환 : 부모에서 자식으로 형변환할때.
***
student s = (student) obj 
*** 

equals , hashCode 메소드 두개 같이 많이 사용함 



* 메소드 : finalize

객체가 소멸될때 호출되기로 한 메소드 
재정의하여 사용할 일 별로 없음 

*toString 구현 권장
equals (객체비교시) >> 있는그대로 사용권장
* 원시데이터형 비교시에는 == 사용 (byte, short, int, long, float, double, boolean, char)
* string 등 비교시에는 equals 사용 

* 가비지컬렉션 : 자동으로 쓰지않는 데이터를 삭제 

* clone : 객체를 복제해주는 기능 

clone 메소드 : protected 임

clone 사용시에  
1)implements Cloneable과 
2)try-catch는 해줘야함. ((CloneNotSupportedException  예외처리를 꼭 해줘야함)
3)형변환 꼭 해줘야함. (object 클래스의 메소드임) 

public class CloneTest implements Cloneable{ //마킹필요 
	 String name="name";
	 public static void main(String[] args) {
	  CloneTest inst = new CloneTest();
	  CloneTest inst2 = null;
	  try {
	    inst2= (CloneTest) inst.clone(); // obejct => clone.test로 형변환!
	  } catch (CloneNotSupportedException e) { // 예외처리 
	   e.printStackTrace();
	  }
	  System.out.println(inst.name.equals(inst2.name)); 
	 }
	}


<접근제어자>
private
default
protected
public
private -> default -> protected -> public 순으로 보다 많은 접근을 허용한다. 

* protected가 붙은 변수, 메소드는 동일 패키지의 클래스 또는 해당 클래스를 상속받은 다른 패키지의 클래스에서만 접근이 가능하다.
* 접근 제어자를 별도로 설정하지 않는다면 접근 제어자가 없는 변수, 메소드는 default 접근 제어자가 되어 해당 패키지 내에서만 접근이 가능하다.



<상수 2> 
enum : 

java5.0부터 생김  

int x(변수) = 1(상수)


final : 상수정의
static final: 

static 전역

비교할 수 없는 상수그룹은 따로 클래스로 묶어서 상수를 선언한다. 
class Fruit{
	public static final Fruit APPLE =  new Fruit();
	public static final Fruit PEACH =  new Fruit();
	public static final Fruit BANANA =  new Fruit();
}


class Company{

	public static final Company GOOGLE =  new Company();
	public static final Company APPLE =  new Company();
	public static final Company ORACLE =  new Company();	
}



switch는 제한된 데이터타입만 사용할 수 있음. 
byte, short, char, enum, String, 



enum : 열거형 - 서로 연관된 상수들의 집합 (클래스) 

/*class Fruit{
	public static final Fruit APPLE =  new Fruit();
	public static final Fruit PEACH =  new Fruit();
	public static final Fruit BANANA =  new Fruit();
}
*/
enum Fruit{
	APPLE, PEACH, BANANA
}


package constant_demo;

/*class Fruit{
	public static final Fruit APPLE =  new Fruit();
	public static final Fruit PEACH =  new Fruit();
	public static final Fruit BANANA =  new Fruit();
}
*/
enum Fruit{
	APPLE, PEACH, BANANA
}

/*
 * class Company{
 * 
 * public static final Company GOOGLE = new Company(); 
 * public static final Company APPLE = new Company(); 
 * public static final Company ORACLE = new  Company(); }
 */

enum Company{
	GOOGLE, APPLE, ORACLE
}


public class ConstantDemo {


	public static void main(String[] args) {
		
	//	if(Fruit.APPLE == Company.APPLE) {
	//		System.out.println("과일애플과 기업애플은 같습니다");
	//	}		
		
		Fruit type = Fruit.APPLE;
        switch(type){   //switch에서 데이터 타입 - enum 사용가능함   
        	case APPLE:  //상수이름만 적으면 됨 
        		System.out.println(57);
        		break;
        	case PEACH:
        		System.out.println(34);
        		break;
        	case BANANA:
        		System.out.println(93);
        		break;
        		
        }
	}

}

* 클래스의 멤버는 배열처럼 열거할 수 없음.
* 열거형은 안에 어떤 데이터가 있는지 몰라도 정의할 수 있음 
* 열거형 안에 생성자, 필드, 메소드등을 가질 수 있음. 

values() 메소드 사용 가능 . 

		
	for(Fruit f : Fruit.values()) {
		System.out.println(f);
	}



    