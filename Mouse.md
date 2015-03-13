This class is used for the mouse control.
You can get the position (return the position on the screen, not on the process' window) :

`Point mousePos = myProcess.mouse.GetPosition();`

You can set the position (set the position on the screen, not on the process' window) :

`bool success = myProcess.mouse.SetPositon(666, 666);`

And finally you can send click :

`myProcess.mouse.SendClick(WButton.Left, new Point(666, 666), false);`