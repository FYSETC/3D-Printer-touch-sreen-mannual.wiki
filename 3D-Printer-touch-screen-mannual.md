# Splash screen
1. When the machine is on power and the main board is connected to the screen well,it will enter the boot screen.

![Splash screen](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/72.bmp)

* When the main board is not normal or the connection is bad, it will not enter the boot screen, and it is always black screen.
2. After the startup screen finishes, touch the screen to enter the operation interface as shown below：

![Main interface](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/74%E4%B8%BB%E7%95%8C%E9%9D%A2.bmp)

# Tools
1. The first time you use this device, you need to check the motor, nozzle, hot bed, fan, limit switch and other components are working, click on the main interface of the tool, enter the tool interface, there are many useful tools to help check the function of the device , Tool interface as shown below：

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E5%B7%A5%E5%85%B7%E9%A1%B5.bmp)

2. First manually move the machine's nozzle to the print platform (hot bed) in the center, to prevent the movement, the nozzle hit the edge, and then click on the tool interface motor movement button to enter the mobile motor interface.

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E5%B7%A5%E5%85%B7%E9%A1%B5-%E7%94%B5%E6%9C%BA%E7%A7%BB%E5%8A%A8.bmp)

3. Right area choose the distance of each move and the speed of move, then click the move button on the left to observe whether the movement of the motor is consistent with the on-screen instructions. If the direction is opposite, you need to change the motor's line order so that the direction is correct. In addition, the user presses the limit switch to observe whether the icon of the limit switch on the screen turns red. If there is no change of color, it indicates that the limit switch has no effect. In this case, check whether the limit switch circuit and the limit switch are themselves Damage, check the limit switch is not connected correctly; if discolored, measuring the distance of each move is correct.
4. When the limit switch is normal, the movement distance is correct and the movement direction is correct, click the Back button to return to the tool page, click each reset button to reset the machine and observe whether the reset is normal.
5. Click the fan switch to see if the fan can be turned on.
6. If there is a BL_TOUCH or other controllable sensor, click the Servo icon to see if it can control its movement.
7.Click the PID adjustment icon, enter the PID adjustment interface, here provides manual adjustment PID and automatic PID function, if just started using the machine, it is recommended to use automatic PID adjustment.
* To adjust the PID, you must first set the target temperature of heating. Click on the icon just above that similar calculator, enter the target temperature, it is recommended between 200 ~ 220.
* Click the automatic PID adjustment icon, the machine will automatically adjust the status of the PID, the on-screen PID adjustment button will change, here need to wait for a certain period of time, when the interface PID adjustment animation stopped, and the PID value has been updated, it means the adjustment has been completed, click Save Parameters to make the current PID available to this machine.

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E5%B7%A5%E5%85%B7%E9%A1%B5-PID%E8%B0%83%E8%8A%82.bmp)

# Print
1. Click Back to return to the main screen, click on the SD card to print, enter the SD card file list interface.

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000SD%E5%8D%A1%E7%95%8C%E9%9D%A2.bmp)

* When the motherboard is not inserted SD card or SD card is bad, you can not enter this interface.
* When there is no print file (gcode file) in the SD card, the file list does not display anything.

2. Use the Previous Page and Next Page to flip the file to view more files, click on any one of the files on the list, will start to print this file, and enter the print interface.
* If you are currently printing a file, and click this file, this time, the device will give up the file print before, start printing the new file.
* If you are currently printing a document, you can click the print status button to enter the print interface.

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E6%89%93%E5%8D%B0%E7%95%8C%E9%9D%A2.bmp)

3. Print interface can be observed a variety of print information, including the control button on the right, you can stop printing, pause printing, continue printing.
* When inadvertently touch the stop button, it will not stop printing immediately, it will pop up a dialog box asking if you really want to stop printing. In this case, you can return to the normal printing interface.

4.There is an adjustment button above the print interface, click to enter the adjustment interface, you can adjust the status of printing, which can adjust the current print temperature, fan, print speed, etc..

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E6%89%93%E5%8D%B0%E8%B0%83%E6%95%B4.bmp)

* We have added some more distinctive features, some of which are the switch function, such as the print adjustment interface after the shutdown function, when it is turned on, the model is printed, it will shut down; behind there are energy-saving mode, when you turn on this Function, it will set the print height, when printing to this height, it will stop heating the hot bed, in order to save energy.
* The screen supports up to 5 nozzles, according to the actual situation of the machine, the nozzle can be adjusted accordingly.

# Settting
1.The screen works with Marlin firmware and can modify almost all the parameters modified by Marlin. Click on the main interface to enter the setting interface, which is divided into motor setting, temperature setting and multi-nozzle setting, as shown below：

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/90%E8%AE%BE%E7%BD%AE.bmp)

2.Temperature settings can be modified E0 PID, hot bed PID, at the same time, you can modify the preheat temperature.
* PID settings of other nozzles can be set in multiple nozzles

3.The motor settings can set the motor's step parameters, speed, reset offset and motor current and so on；

4.Leveling parameters can be modified, here is not recommended to modify, it automatically generated by the automatic leveling, if the actual special needs, we must be careful to modify.

5.Multi-nozzle settings, you can modify the nozzle offset, PID, motor coefficients.

6.If you are using the TMC 2130 driver, you can modify its current, etc.

7.Material settings can modify the material diameter, draw back length, ed rate and so on.

8.System settings, the current can modify two parameters: 
Energy-saving height, when the print model height is higher than this value, the hot bed to stop heating, in order to achieve energy-saving purposes; 
Shutdown time, when the device is not printing, the user doesn't operate the machine,the free time is going on, when the time exceeds this value, the machine will automatically shutdown, which is to make users forget to take care of the machine, in order to achieve the purpose of saving energy.

9.Restore the factory settings, when the need to restore the factory parameters, click the Restore Factory Settings button to restore the parameters, but did not save at this time, if the power or reset the device, the parameters will be restored.

10.No matter which parameter is modified, click Apply to apply to the device that is currently powered on. Once the device is powered off or reset, the parameters will be restored. Only after the Saving of the setting interface is clicked, can the parameters remain after power-off or after reset.

# Leveling
1. Click the Level button on the main interface to enter into the level selection interface, we provide two transfer method, one is automatic leveling, one is manual leveling.

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/152%E8%B0%83%E5%B9%B3%E9%80%89%E6%8B%A9.bmp)

2.When the first use of equipment, it is recommended to manually level, the device will home first to find origin point, while clearing the parameters generated by the automatic leveling, there's a total of four leveling points on manual leveling interface, respectively, corresponding to the print table four corners, plus two Z-axis control buttons, which control the Z-axis during the leveling process to facilitate the adjustment of the platform. Click one of the four manual leveling points, the nozzle will move to the point corresponding to the platform position, manually adjust the height of the platform so that the platform can be close to the position of the nozzle.
* The so-called close, refers to the nozzle material can make sticky on the platform, will not block the nozzle, usually about purple spray from about 0.5mm ~ 0.8mm better, depending on the nozzle diameter.
* Manual leveling Z-axis up and down movement is sometimes used to move the Z-axis when the platform grips the nozzle. Manual leveling does not produce any parameters and does not save any parameters. It only provides convenience for manually adjusting the platform.

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/154%E6%89%8B%E5%8A%A8%E8%B0%83%E5%B9%B3.bmp)

3.Automatic leveling, when can not be guaranteed manual leveling is the real leveling, you can use the automatic leveling, it will produce leveling parameters, these parameters will be printed according to the height of the platform to compensate, so that the uneven platform, It became flat too.
* During leveling, the user can not intervene in the leveling process. Therefore, during the leveling process, the following interface will pop up. When the leveling is completed, leveling parameters will pop up so that the user knows the adjustment result.

![Leveling](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/156%E6%AD%A3%E5%9C%A8%E8%87%AA%E5%8A%A8%E8%B0%83%E5%B9%B3.bmp)

调平结束后。。。。

![结果](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E8%87%AA%E5%8A%A8%E8%B0%83%E5%B9%B3%E7%BB%93%E6%9E%9C.bmp)

# Material
1.Click the material button on the main interface to enter the material operation interface.

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E7%89%A9%E6%96%99.bmp)

2.Preheat function, you can quickly preheat the hot bed, nozzle, here provides two kinds of material preheat PLA and ABS, when the user's material is not both, you can go to Settings - Temperature Settings where to modify the preheating temperature, Click, the nozzle and the hot bed began to heat, if you want to cool ,go to the tool - cooling there, so hot nozzle bed no longer heat.

3.Automatic feed / unload function, you need to change the material, click the corresponding automatic feed / unload button, the device will judge whether to immediately enter / unload according to the current temperature, when the temperature is not enough, it will automatically heat until the temperature reaches, then Start automatic feed / return material, it is connected to the feed / return material, if you want to stop, click stop, the equipment is no longer heating, cooling down and stop feed/return material.

# Advanced Features
1. Shutdown function
* It has emergency stop function, the device immediately shut down, the nozzle moved to origin.
* When printing, the print parameters will be saved, then the power off, need support of the shut down module.

2. Power failure detection
When printing, suddenly power off, the device will record the current printing situation.Power on again, when the machine starts, the screen will pop up the following interface, suggesting whether to continue printing from the last power down the site, if you choose to continue printing, The device will revert to the last printed status and continue printing.

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/143%E6%98%AF%E5%90%A6%E7%BB%AD%E6%89%93.bmp)

3.Idle time off
When the device is idle (not printing, the user does not operate the device) for a certain period of time (can be set), the device will shut down, 20 seconds before the shutdown, will pop up a prompt.

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E5%85%B3%E6%9C%BA%E6%8F%90%E7%A4%BA.bmp)

