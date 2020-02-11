Ranges 라이브러리 관련해서 스터디중에 라이브러리 함수들이 functor로 구현되어있다는 사실을 알게 되었다.
속도적인 측면에 있어서 이점을 얻기 위해 functor를 사용한 것이라고 하더라. 관련 내용을 아래에 정리한다.

일반적으로 Functor는 함수에 비해 귀찮은 작업 (클래스 구현 후 return-type operator()(params..) 정의) 을 해야하지만<br>
상태를 가진다거나 (객체 인스턴스 생성 후 접근하는 것이므로 내부에서 접근 가능한 멤버 변수등의 상태)<br>
인라인화 할 수 있으므로 (함수의 경우 함수포인터로 받아 수행할땐 간접 참조하므로 inline화 되지 않을 수 있다. 좋은 컴파일러는 해준다던데.. 어셈을 까도 잘 모르겠다)<br>
속도 측면의 이점을 취할 수 있다.

```c++
struct SortFunctorClass
{
	template<typename T>
	bool operator()( T first, T second )
	{
		return first < second;
	}
} my_functor;

template<typename T>
inline bool bigger( T first, T second )
{
	return first < second;
}
```

std::sort의 마지막 인자로 predicate (리턴이 bool인 함수, 혹은 bool operator() 가 있는 객체) 를 넣게 되어있는데 predicate로 함수 포인터를 넣을때와 functor class 객체를 넣을 때 속도차이가 어마어마 하다. 
여담으로, functor 대신에 lambda를 사용하라는 얘기가 많이 있는데 (대충 functor보다 코드가 간결하고 명확해지면서 functor의 장점을 가진다는 얘기) 뭔가 다른게 있는것은 아니고, lambda 를 사용하면 결국 lambda 클래스 객체(functor 가 있는)를 내부에서 만들어 넘겨주는 것이므로.. 뭐 알아서 쓰면 될듯하다.