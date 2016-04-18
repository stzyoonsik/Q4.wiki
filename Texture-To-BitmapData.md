+ BitmapData를 Texture로 변환하는 것은 Texture.fromBitmapData()로 간단하게 할 수 있지만 Texture를 BitmapData로 변환하는 것은 조금 까다롭다.
 + stage.drawToBitmapData()를 통해 현재 스테이지 전체를 스크린샷 찍듯이 BitmapData로 가져오고, BitmapData.copyPixels로 원하는 rect를 다시 가져와야 한다.  

+ 필자의 경우, BitmapData로 불러온 시점에서 ImageData 클래스안에 Image, BitmapData, name, rect를 모두 저장해놓고, 추후에 저장 시점에서는 BitmapData만을 png로 인코딩해 출력하는 방법을 선택했다.