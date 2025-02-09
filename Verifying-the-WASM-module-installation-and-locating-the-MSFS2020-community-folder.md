# Verifying the WASM module installation and locating the MSFS2020 community folder

> [!WARNING]
> This guide is obsolete. See the [updated guide](https://docs.mobiflight.com/guides/wasm-module/) for step-by-step instructions.

If MobiFlight isn't showing a green checkmark for the WASM module here are some steps to take.

## Try re-installing the module

> [!IMPORTANT]
> MSFS2020 must be completely closed before installing the module.

1. Make sure MSFS2020 is completely closed. It *must* be closed before installing the WASM module.
2. Run MobiFlight and select _Extras_ > _Microsoft Flight Simulator_ > _Install WASM module_.
3. After install is complete run MSFS2020 and see if the module is detected correctly.

![image](https://github.com/user-attachments/assets/019cfd6d-9e9c-4d54-8c8a-895acf1a95ae)

## Verifying the WASM module installation

1. Run Microsoft Flight Simulator 2020
2. Select _Options_ from the main screen
3. Select _General Options_
4. Select _Developers_ and set the _Developer Mode_ setting to _On_

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/9524118/07d4ac8a-5087-4699-bf23-1294c35e8829)

5. From the _Tools_ menu select _Packages_
6. Type `mobiflight` into the search filter box

You should see one result:

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/9524118/220051ab-29aa-4804-8df5-4ce8f5b077c0)

If you do not see the `mobiflight_event_module` package then the WASM module isn't installed in MSFS2020 community folder. Try reinstalling it by closing MSFS2020, running MobiFlight, selecting _Extras_ > _MSFS2020_ > _Install WASM module_, then running MSFS2020 again.

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/9524118/654c9fa1-1ed3-41c8-baa2-92d455fb41ff)

## Locating the MSFS2020 community folder

1. Ensure _Developer Mode_ is on by following steps 1-4 in the previous section.
2. From the _Tools_ menu select _Virtual File System_
3. Expand the _Package Folders_ section
4. Click the _Open Community Folder_ button

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/9524118/4c917f0d-4d2e-4c8e-b790-dd5390536794)

This will open the community folder in File Explorer. If you were asked in Discord to provide the path to the community folder copy the path from File Explorer and paste it into the Discord thread.

## Manually installing the WASM module

If necessary, you can manually install the WASM module by copying it from the MobiFlight install location to the community folder:

1. Close Microsoft Flight Simulator 2020.
2. Open the MobiFlight install folder in Windows Explorer. It is typically located at `%localappdata%\MobiFlight\MobiFlight Connector\MSFS2020-module`.
3. Copy the `mobiflight-event-module` folder
4. Paste it into your community folder (the folder opened in the previous section)

![image](https://github.com/MobiFlight/MobiFlight-Connector/assets/9524118/dc8478f4-f427-4256-b840-8e5d30fb34e7)

## Disabling developer mode

After doing either of the above steps you can disable developer mode by following steps 1-4 from the first section, but setting _Developer Mode_ to _Off_ in step 4.