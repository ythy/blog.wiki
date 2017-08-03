Flex3 Images控件  图片会自适应Images设置的宽高等比缩放， 即不能铺满画布， 以下是解决方式：   
***
* Images控件不设置宽高 获取图片实际像素    
    `<mx:Image xmlns:mx="http://www.adobe.com/2006/mxml" updateComplete="updateComplete(event)" >`     

        private function updateComplete(e:Event):void{   
           var bmp:Bitmap = e.target.content as Bitmap;   
           _width = bmp.bitmapData.width;    
           _height = bmp.bitmapData.height;    
        }

* 通过Images scaleX属性缩放图片    

        images.addEventListener(ComponentEvent.IMAGES_MEASURE_COMPLETE, .....
        images.scaleX = width / event.width;
        images.scaleY = height / event.height;

