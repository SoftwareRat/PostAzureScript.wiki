## [rdp_session_detected] RDP session detected, please use alternatives like AnyDesk or VNC!
When you get this error message, then you tried to run the script via RDP.

### Solution
#### With AnyDesk **(recommended for beginners)**:
1. On host, install AnyDesk as a service. Don't use it as portable application
2. Set password for unattended access
(When you don't know what to do, check out [THIS TUTORIAL](https://support.anydesk.com/Unattended_Access))
3. On client side, you can use AnyDesk how you want.

#### With VNC **(for advanced users)**:
#### Make sure you **port-forward 5900**
1. On host, install [TightVNC for Windows](https://www.tightvnc.com/download.php).
2. Set password for unattended access
3. On client side, install [RealVNC Viewer](https://www.realvnc.com/en/connect/download/viewer/).
4. On RealVNC, put the public IP from your Azure and type your password from Step 2

If you still experience problems, open an issue.