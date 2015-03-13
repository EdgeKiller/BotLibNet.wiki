This class is used for window manipulation.
You can get the position of the process' window :

`Point windowPosition = myProcess.window.GetPosition();`

You can set the postion :

`bool success = myProcess.window.SetPosition(666, 666);`

You can get the size :

`Size windowSize = myProcess.window.GetSize();`

You can set the size :

`bool success = myProcess.window.SetSize(666, 666);`