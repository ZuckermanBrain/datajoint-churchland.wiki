There are two options for remote development with Python: in a web browser or an IDE (here, we will use Visual Studio Code). For both options, we will initialize a Jupyter kernel on a persistent terminal running on the U19 server. 

### Web Browser

1. Launch the terminal and connect to the U19 server:
```console
[local]$ ssh <YOUR_UNI>@datajoint-dev.u19motor.zi.columbia.edu
```

2. Create and attach to a new screen session, which we will call 'datajoint_jupyter':
```console
[remote]$ screen -S datajoint_jupyter
```

3. Load the anaconda environment with python interpreter:
```console
[remote]$ ml anaconda/3-2018.12
```

4. Open Jupyter notebook without a browser:
```console
[remote]$ Jupyter notebook --no-browser --port=9006
```
You should see some output indicating that the notebook is running. Then, detach from the screen session (`ctrl-a-d`) and return to local.

5. Connect to the remote server port:
```console
[local]$ ssh -N -f -L localhost:9007:localhost:9006 <YOUR_UNI>@datajoint-dev.u19motor.zi.columbia.edu
```

6. Open a web browser (e.g., Chrome) and insert the address: `localhost:9007'. From there you should see your remote directory, where you can open an existing notebook or create a new one.

_Note_: you can specify any open local or remote ports or IP addresses. Just ensure that the remote IP and port in step 4 matches in step 5 and that the url in step 6 matches the local IP and port in step 5 (i.e., <local_ip>:<local_port>:<remote_ip>:<remote_port>). 

### IDE (VS Code)

1. Complete the steps in [Configuring password-less SSH login](https://github.com/ZuckermanBrain/datajoint-churchland/wiki/Configuring-password-less-SSH-login-(macOS)).

2. Ensure that VS Code is configured to use your local config file. Type F1, then "Open Configuration File", select "Settings" and ensure that the field for Remote.SSH: Config File is set to `~/.ssh/config`.

3. Open a remote window in VS Code. Type F1, then "Connect to Host". You should see the hosts from your config file (e.g., datajoint-dev.u19motor.zi.columbia.edu). Select your preferred host.

4. Launch the terminal and connect to the U19 server:
```console
[local]$ ssh <YOUR_UNI>@datajoint-dev.u19motor.zi.columbia.edu
```

5. Create and attach to a new screen session, which we will call 'datajoint_jupyter':
```console
[remote]$ screen -S datajoint_jupyter
```

6. Load the anaconda environment with python interpreter:
```console
[remote]$ ml anaconda/3-2018.12
```

7. Open Jupyter notebook without a browser:
```console
[remote]$ Jupyter notebook --no-browser --port=9006
```
You should see some output indicating that the notebook is running. _Copy the notebook url to the clipboard_, then detach from the screen session (`ctrl-a-d`) and return to local.

8. In VS Code, type F1, then "Specify local or remote Jupyter server for connections". Select "Existing" and paste the notebook url.