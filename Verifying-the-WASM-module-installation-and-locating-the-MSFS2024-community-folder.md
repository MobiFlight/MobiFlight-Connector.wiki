> [!CAUTION]
> This guide is obsolete. See the [updated guide](https://docs.mobiflight.com/guides/wasm-module/) for step-by-step instructions.

If MobiFlight isn't showing a green checkmark for the WASM module here are some steps to take.

## Try re-installing the module

> [!IMPORTANT]
> MSFS2024 must be completely closed before installing the module.

1. Make sure MSFS2024 is completely closed. It *must* be closed before installing the WASM module.
2. Run MobiFlight and select _Extras_ > _Microsoft Flight Simulator_ > _Install WASM module_.
3. After install is complete run MSFS2024 and see if the module is detected correctly.

![image](https://github.com/user-attachments/assets/019cfd6d-9e9c-4d54-8c8a-895acf1a95ae)

## Verify the WASM module installation is in the correct folder

1. Run Microsoft Flight Simulator 2024
2. Select _Marketplace_ from the main screen

![image](https://github.com/user-attachments/assets/282c9af4-85d9-4f5b-86ab-0d7871561a64)

3. On Marketplace, select _My Library_ on the top left

![image](https://github.com/user-attachments/assets/445a4fd2-8b49-4442-a704-458de1818194)

4. On the right side of Marketplace there is a Search field. Click the _small cogwheel icon next to the search field_.

![image](https://github.com/user-attachments/assets/e079b1eb-a248-425a-96df-99d8a6d29a86)

5. Click "Open" next to Community Folder

![image](https://github.com/user-attachments/assets/cf1bab62-8873-4aac-b860-558a75e25086)

The Community folder is opened in the file manager window, and within, you should see `mobiflight-event-module` folder if the WASM was installed correctly. 

![image](https://github.com/user-attachments/assets/24060be7-340a-4966-9117-1ffb13895de5)


## Verify the WASM module installation in MSFS2024

1. Run Microsoft Flight Simulator 2024
2. Select _Settings_ from the main screen (the cogwheel icon on the top right corner of the screen)
3. Select _Advanced Options_
4. Set the _Developer Mode_ setting to _On_

![image](https://github.com/user-attachments/assets/70db9611-791b-448e-aa39-56199124236b)

5. Developer mode adds a small black menubar, from the _Tools_ menu select _Packages_
6. Type `mobiflight` into the search filter box

You should see one result:

![image](https://github.com/user-attachments/assets/1dc04eae-bce8-451c-a4d5-8d02083533d1)

If you do not see the `mobiflight_event_module` package then the WASM module isn't installed in MSFS2024 community folder. Try reinstalling it by closing MSFS2024, running MobiFlight, selecting _Extras_ > _Microsoft Flight Simulator_ > _Install WASM module_, then running MSFS2024 again.

![image](https://github.com/user-attachments/assets/2e4c77fb-1ae8-4144-9327-ebe80283c9b3)

## Locating the MSFS2024 community folder

1. Ensure _Developer Mode_ is on by following steps 1-4 in the previous section.
2. From the _Tools_ menu select _Virtual File System_
3. Expand the _Package Folders_ section
4. Click the _Open Community Folder_ button

![image](https://github.com/user-attachments/assets/5682868a-469a-405e-95dc-df9d7b67175f)

This will open the community folder in File Explorer. If you were asked in Discord to provide the path to the community folder copy the path from File Explorer and paste it into the Discord thread.

## Manually installing the WASM module

If necessary, you can manually install the WASM module by copying it from the MobiFlight install location to the community folder:

1. Close Microsoft Flight Simulator 2024.
2. Open the MobiFlight install folder in Windows Explorer. It is typically located at `%localappdata%\MobiFlight\MobiFlight Connector\MSFS2020-module`.
3. Copy the `mobiflight-event-module` folder
4. Paste it into your community folder (the folder opened in the previous section)

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/9524118/dc8478f4-f427-4256-b840-8e5d30fb34e7)


## IF MSFS2024 WAS INSTALLED USING GAMEPASS ON PC
The location of the Community Folder is

C:\Users\YourUsername\AppData\Local\Packages\Microsoft.Limitless_8wekyb3d8bbwe\LocalCache\Packages\Community

## Disabling developer mode

After doing either of the above steps you can disable developer mode by [following steps 1-4 above](https://github.com/MobiFlight/MobiFlight-Connector/wiki/Verifying-the-WASM-module-installation-and-locating-the-MSFS2024-community-folder#verifying-the-wasm-module-installation-in-msfs2024-1), but setting _Developer Mode_ to _Off_ in step 4.