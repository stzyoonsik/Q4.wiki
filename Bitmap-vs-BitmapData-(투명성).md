~~~
bitmap = loaderInfo.content as Bitmap;
var texture:Texture = Texture.fromBitmap(bitmap);
~~~

~~~
var bitmapData:BitmapData = new BitmapData(loaderInfo.width, loaderInfo.height);
bitmapData.draw(loaderInfo.loader);
var texture:Texture = Texture.fromBitmapData(bitmapData);
~~~

+ 언뜻 보면 똑같아 보이지만 후자의 경우 투명성을 상실하게된다...