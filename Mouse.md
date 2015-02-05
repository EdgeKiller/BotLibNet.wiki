* **GetPosition()**
  - Return the cursor's position
* **SetPosition(int x, int y)**
  - Set the cursor's position at the indicated position, return bool
* **Click.Left.Single(int x = Cursor.Position.X, int y = Cursor.Position.Y)**
  - Simulates a single left click *(at the optional indicated position)*, return bool
* **Click.Left.Double(int x = Cursor.Position.X, int y = Cursor.Position.Y, int millisecond = 100)**
  - Simulates a double left click *(at the optional indicated position and time in millisecond between the two clicks)*, return bool
* **Click.Left.Stay(int millisecond, int x = Cursor.Position.X, int y = Cursor.Position.Y)**
  - Simulates a left click during the indicated time in millisecond *(at the optional indicated position)*, return bool