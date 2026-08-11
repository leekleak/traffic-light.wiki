Hopefully your issue is known and fixable. In that case, you'll find steps on how to fix it in this page. Otherwise look through open issues and if none match your description, create a new one.

## General

### Usage data access denied

Steps:

<table>
<tr>
<td width="50%">

**1.** Despite the button being greyed out, you should still press it as doing that unlocks a secret setting.

<img width="400px" src="https://github.com/user-attachments/assets/44f84aa7-f1cd-4b15-ae89-0b58c7e7f3bb">

</td>
<td width="50%">

**2.** Dismiss the warning (unless it spooked you, in which case feel free to uninstall)

<img width="400px" src="https://github.com/user-attachments/assets/2c9572ef-c53e-4098-986b-d5e1d04e1d87">

</td>
</tr>
<tr>
<td width="50%">

**3.** Press the app icon to enter settings. If this doesn't work, navigate to app settings manually.

<img width="400px" src="https://github.com/user-attachments/assets/0be37c48-fe59-4d68-b1fa-8faed7cc1c1e">

</td>
<td width="50%">

**4.** Press the 3 dots in the top right corner.

<img width="400px" src="https://github.com/user-attachments/assets/a559e5b7-78c1-4fd1-98df-a57fe1e73e2f">

</td>
</tr>
<tr>
<td width="50%">

**5.** Select "Allow restricted settings".

<img width="400px" src="https://github.com/user-attachments/assets/e922ccf7-fa04-4bfe-958d-cee62c53a3f9">

</td>
<td width="50%">

**6.** Go back and the option should work again.

<img width="400px" src="https://github.com/user-attachments/assets/823e5d7e-5a22-4465-81f0-a27f308c85e0">

</td>
</tr>
</table>

## Notifications

### Enable NowBar support (Samsung)

<table>
<tr>
<td width="50%">

**1.** If you haven't done that already, enable your phone's developer options menu.

**2.** Enter developer options.

</td>
<td width="50%">

**3.** Find and enable "Live notifications for all apps" setting.

<img width="400" alt="Screenshot_20260423_215344_Settings" src="https://github.com/user-attachments/assets/500670fc-fa0f-4118-b1d1-f72d5090c993">

</td>
</tr>
</table>

### Notification stops working after some time

Ensure that you have battery optimization disabled for Traffic Light. Otherwise check out https://dontkillmyapp.com/ for tips and tricks that may help with your specific device.

### Stop notifications from being grouped (Android 16)

Unfortunately Google has not provided a way for developers to opt out of this behavior and it is not possible to stop it from happening. Alternatively you can enable live notification for all notifications and switch between them if your system supports that.

### Notification doesn't get silenced

<table>
<tr>
<td width="50%">

**1.** Open the notifications for Traffic Light:

<img width="400" src="https://github.com/user-attachments/assets/f20a359f-19a1-4989-9443-5b439623056f">

</td>
<td width="50%">

**2.** Open notification categories.

<img width="400" src="https://github.com/user-attachments/assets/4ced3400-c2e2-4486-b447-4718bf530297">

</td>
</tr>
<tr>
<td width="50%">

**3.** Open "Persistent Notification (Silent)".

<img width="400" src="https://github.com/user-attachments/assets/07372146-f111-4421-9f2f-59c1065409da">

</td>
<td width="50%">

**4.** Set the channel to be minimized.

<img width="400" src="https://github.com/user-attachments/assets/64350ed0-fa93-4b92-b43f-f0ce1b98fb0f">

</td>
</tr>
</table>

## Network usage

### High usage from "Other users"

It is normal that seeing large amount of usage coming from an unknown source may be alarming, however usually the cause is not too difficult to find. First though, a clarification is needed on what "another user" entails.

In this case, a "user" is not another person using your device, but rather a container which has apps installed. It may very well be a literal user, however usually that's not the case. Many features such as "Work mode" and Samsung's "Secure Folder" store their apps inside another user for security purposes.

That security is what's stopping Traffic Light from knowing what apps make up that usage and if you want to further diagnose the usage, you may have to also install the app into the respective container.

Note that some privacy oriented ROMs like GrapheneOS may also sandbox the app itself, stopping it from categorizing a large part of the usage.