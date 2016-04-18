### 원하는 시점에 원하는 객체에 이벤트를 전달할 수 있다.

~~~
private function onPlayButton(event:TouchEvent):void
{
	var touch:Touch = event.getTouch(_playButton, TouchPhase.BEGAN);
	if(touch)
	{
		
		_playButton.scale = 0.8;
	}
	else
	{
		_playButton.scale = 1;
	}
	
	touch = event.getTouch(_playButton, TouchPhase.ENDED);
	if(touch)
	{
		trace("플레이버튼");
		dispatchEvent(new Event("Play"));
	}
}
~~~
애니메이션모드 상태에서 플레이버튼을 누르면 현재 선택되어있는 스프라이트시트 안의 이미지들을 순차적으로 재생한다.  
하지만 AnimationMode 클래스는 SpriteSheet의 정보를 가지고있지 않으므로 부모클래스인 MainStage에 디스패치를 시킨다.
~~~
private function onClickPlayButton():void
{
	trace("재생");
	_animationMode.timer = new Timer(_animationMode.delay, _spriteSheet.sheetImageDicAMode[_spriteSheet.currentTextField.text].length - _animationMode.currentIndex);
			
	_animationMode.timer.addEventListener(TimerEvent.TIMER, onTimerStart);
	_animationMode.timer.addEventListener(TimerEvent.TIMER_COMPLETE, onTimerStop)
				
	_animationMode.timer.start();		
}
~~~
MainStage 클래스에서 인스턴스화 시킨 AnimationMode 클래스와 SpriteSheet클래스의 멤버변수에 접근한다.

