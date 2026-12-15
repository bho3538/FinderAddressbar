# Granting Accessibility Permission on macOS 27.3 or later

Starting with macOS 27.3, the way to grant **Accessibility Permission** has changed.  
The app must now be added to **System & App Protection Override** in **System Settings**.

If you are using macOS 27.2 or earlier, follow [Initial Setup](manual_en.md#initial-setup) instead.

# Steps

1. Click **Refresh** next to **Accessibility Status**.
<img width="1224" height="888" alt="1" src="https://github.com/user-attachments/assets/5402dfe7-af60-49eb-b565-788906ebe940" />

2. Open **System Settings** > **Privacy & Security**, scroll down and click **System & App Protection Override**.
<img width="1704" height="1474" alt="2" src="https://github.com/user-attachments/assets/5be7efbb-e8a2-4b73-be4a-e452ad895ee2" />

3. Click the **+** button below the list, then select **FinderAddrbar** from **Recently Requested**.
<img width="1492" height="1264" alt="3" src="https://github.com/user-attachments/assets/951c5cd8-7579-4cc9-ad2c-ddb183ca156c" />

4. When the **Choose Apps for "FinderAddrbar" to Control** window appears, click **Override System Protections**.\
   The blue button on the right is **Choose Apps**. Do not click it.
<img width="1492" height="1264" alt="4" src="https://github.com/user-attachments/assets/0de91071-4f7a-46ee-92f9-fb2465d8123c" />

5. A warning screen appears. Click **Allow System & App Protection Override** at the bottom left.
<img width="1494" height="1496" alt="5" src="https://github.com/user-attachments/assets/bc4d9819-8346-433a-aed3-fe1b32849e23" />

6. Enter your Mac login password and click **Modify Settings**.
<img width="1494" height="1496" alt="6" src="https://github.com/user-attachments/assets/d5e837fe-9dcc-4e93-9381-86d19d234f73" />

7. Make sure **FinderAddrbar** appears in the list as **Control your entire Mac and all apps**.
<img width="1488" height="1258" alt="7" src="https://github.com/user-attachments/assets/edc754fe-06a5-4f7d-9c51-e29a2fa7554d" />

8. Go back to FinderAddrbar and click **Refresh** again.  
   Once the permission is granted correctly, the button turns green.
<img width="1224" height="888" alt="8" src="https://github.com/user-attachments/assets/42c44c27-06c7-4217-891f-0de61a35e4c5" />

After that, continue with **Automation Permission** in [Initial Setup](manual_en.md#initial-setup).

# Turn off Live Activity (Recommended)

While FinderAddrbar is controlling Finder, macOS can show a **Live Activity** for it, which may get in your way.  
We recommend turning it off.

1. In the **System & App Protection Override** list, click the **(i)** icon on the right of **FinderAddrbar**.
2. Turn off the **Live Activity** switch and click **Done**.
<img width="1488" height="1276" alt="9" src="https://github.com/user-attachments/assets/9938b034-48bc-49eb-a2bb-65e8b653d403" />

NOTE: Even if Live Activity is turned off, the app's activity will always appear in the menu bar.
