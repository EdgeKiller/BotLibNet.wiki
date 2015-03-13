First thing that you need to do is to declare a new process object like this :

`BotProcess myProcess = new BotProcess("processname");`

But before, it's recommended to check if the process exist :

`if (!BotProcess.processExist("processname"))
            {
                MessageBox.Show("Process is not open !");
            }`