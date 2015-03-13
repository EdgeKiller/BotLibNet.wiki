This class is used for bitmap manipulation.
You can get color of a specific pixel (the point position is from the process' window) :

`Color colorPixel = myProcess.image.GetPixelColor(new Point(666, 666));`

You can capture region (the region position is from the process' window) :

`Bitmap capturedRegion = myProcess.image.CaptureRegion(new Rectangle(666, 666, 666, 666));`

And finally you can get the full process' window : 

`Bitmap windowBitmap = myProcess.image.GetWindowImage();`