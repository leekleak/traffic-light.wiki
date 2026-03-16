1. Install and set up [LogFox](https://github.com/F0x1d/LogFox)
2. Install a debug build of Traffic Light.
   1. It can be found by pressing this weird text in the release page <br><img width="800" height="188" alt="image" src="https://github.com/user-attachments/assets/d41b323b-8e4c-404f-a4ef-1be3c462d4f2" />

    2. Then by pressing the checkmark <br><img width="390" height="82" alt="image" src="https://github.com/user-attachments/assets/92f90897-8d6d-450f-bc00-ced6e4201a84" />
    3. Then clicking on "Details" for Android CI <br><img width="710" height="221" alt="image" src="https://github.com/user-attachments/assets/ff6dd3e2-8ef2-4863-87df-8f342c0f5e41" />
    4. Finally, you enter "Summary" <br><img width="350" height="279" alt="image" src="https://github.com/user-attachments/assets/fd5b4827-1b42-46cd-829b-86953691ad88" />
    5. And install the package <br><img width="482" height="244" alt="image" src="https://github.com/user-attachments/assets/31a7239e-1dc7-421c-abc5-96b095a54cdb" />
3. Ensure LogFox is running.
4. Now you have to reproduce the crash. Open Traffic Light and repeat whatever steps you originally took that caused the crash.
6. Once you're done and Traffic Light has crashed, go back to LogFox and check the "Crashes" tab. Traffic Light should be there. Open the last crash and attach the long paragraph of text to your issue.

If LogFox did not capture the crash:

7. Go to LogFox and start a recording.
8. Recreate the crash again.
9. Finally, go back to LogFox, save the recording as a file and attach it to your issue.


