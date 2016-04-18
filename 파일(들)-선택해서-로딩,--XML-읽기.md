~~~
var file:File = File.applicationDirectory;
file.browseForOpenMultiple("Select SpriteSheet PNG Files");
file.addEventListener(FileListEvent.SELECT_MULTIPLE, onFilesSelected);
~~~
+ 위와 같이 탐색기를 열어주고, 어떤 파일(들)이 선택된다면 이벤트리스너를 호출시킨다
~~~
private function onFilesSelected(event:FileListEvent):void
{
	_numberOfXML += event.files.length;
	_numberOfPNG += event.files.length;
	
	for (var i:int = 0; i < event.files.length; ++i) 
	{
		//trace(event.files[i].nativePath);
		//PNG 로드
		var loader:Loader = new Loader();				
		loader.load(new URLRequest(event.files[i].url));				
		loader.contentLoaderInfo.addEventListener(flash.events.Event.COMPLETE, onLoaderComplete);				
		loader.contentLoaderInfo.addEventListener(IOErrorEvent.IO_ERROR, onLoaderFailed);
		
		
		//XML 로드
		var xmlURL:String = FunctionMgr.replaceExtensionPngToXml(event.files[i].url);
		var urlRequest:URLRequest = new URLRequest(xmlURL);
		var urlLoader:URLLoader = new URLLoader();				
		urlLoader.addEventListener(flash.events.Event.COMPLETE, onXMLLoaderComplete);
		urlLoader.load(urlRequest);
	}
}
~~~
+ 스프라이트 시트인 PNG파일을 로드하면서 동시에 같은 이름을 가진 XML파일도 로드한다.


~~~
for(var i:int = 0; i < _xmlDic[key].child("SubTexture").length(); ++i)
{
	var imageData:ImageData = new ImageData();
	imageData.name = _xmlDic[key].child("SubTexture")[i].attribute("name");
	imageData.rect.x = _xmlDic[key].child("SubTexture")[i].attribute("x");
	imageData.rect.y = _xmlDic[key].child("SubTexture")[i].attribute("y");
	imageData.rect.width = _xmlDic[key].child("SubTexture")[i].attribute("width");
	imageData.rect.height = _xmlDic[key].child("SubTexture")[i].attribute("height");
					
	var pieceTexture:Texture = Texture.fromTexture(_spriteSheetDic[key].texture, imageData.rect);
	var pieceImage:Image = new Image(pieceTexture);
					
	//imageData.bitmapData = pieceTexture as BitmapData; 
	pieceImage.name = imageData.name;
	imageData.image = pieceImage;
	_pieceImageVectorAMode.push(pieceImage);
					
	_pieceImageDicIMode[imageData.name] = imageData; 
}
~~~
+ 위와 같은 방법으로 XML에서 x, y, width, height를 가져와 imageData 클래스에 저장하고, 그 형태에 맞게 이미지를 추출한다.